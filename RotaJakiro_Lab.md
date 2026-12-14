# Malware Analysis Write-Up: RotaJakiro Linux Backdoor

## Overview

This write-up (`RotaJakiro Lab` on CyberDefenders) documents the static and dynamic analysis of `RotaJakiro.malware`, a 64-bit x86-64 Linux ELF backdoor. Throughout the investigation, we perform ELF header and section triage, identify self-path resolution, patch out the binary's self-deletion routine in Ghidra for repeatable execution, trace non-root persistence mechanisms via `strace`, and examine stack-based string obfuscation.

### Tools Used
- **Static Triage & ELF Analysis:** `sha256sum`, `readelf`, `strings`
- **Reverse Engineering & Binary Patching:** Ghidra (CodeBrowser)
- **Dynamic Analysis & Syscall Tracing:** `strace` (REMnux)

---

## Summary of Answers

| # | Question | Answer |
| :-: | :--- | :--- |
| **Q1** | What is the SHA256 hash of the file? | `d1cdeea8a081397632c0522476da2122f93c71cb14a36ad4e8d4351b3d65fd6d` |
| **Q2** | What is the entry point address of the binary if the image base is `0x400000`? | `0x401e30` |
| **Q3** | How many sections in the file contain executable code? | `4` |
| **Q4** | Which system call/function does the binary use to obtain its absolute path? | `readlink` |
| **Q5** | As a persistence mechanism, the malware copies itself to two locations when executed by a regular, non root, user. What are the names of the new dropped binaries? | `gvfsd-helper,session-dbus` |
| **Q6** | Which file does the malware modify to ensure it runs every time a terminal session is started? | `.bashrc` |
| **Q7** | Which technique does the malware use to store strings before decrypting them? | `Stack Strings` |
| **Q9** | Which system call/function is used by the malware to delete the original, first executed, file? | `unlink` |

---

## Phase 1: Static Triage & ELF Structure Analysis

### Q1: What is the SHA256 hash of the file?
**Answer:** `d1cdeea8a081397632c0522476da2122f93c71cb14a36ad4e8d4351b3d65fd6d`

Running `sha256sum` on the extracted sample inside the REMnux analysis directory yields the file's SHA256 digest:

```bash
sha256sum RotaJakiro.malware
```

![SHA256 Hash of RotaJakiro.malware](RotaJakiro_Lab/sha256.png)

---

### Q2: What is the entry point address of the binary if the image base is `0x400000`?
**Answer:** `0x401e30`

Inspecting the ELF header with `readelf -h RotaJakiro.malware` confirms that the sample is a 64-bit little-endian x86-64 executable (`ELF64`, `EXEC`, `Advanced Micro Devices X86-64`) containing 9 program headers and 28 section headers, with an **Entry point address** of **`0x401e30`**:

```bash
readelf -h RotaJakiro.malware
```

![ELF Header and Entry Point Address](RotaJakiro_Lab/entry_point.png)

---

### Q3: How many sections in the file contain executable code?
**Answer:** `4`

Listing the section headers with `readelf -S RotaJakiro.malware` reveals **4 sections** carrying the `X` (`AX` — Alloc + Execute) flag:

1. `[11] .init` — Address: `0x4017e8` (`AX`)
2. `[12] .plt` — Address: `0x401810` (`AX`)
3. `[13] .text` — Address: `0x401d80` (`AX`)
4. `[14] .fini` — Address: `0x4186e4` (`AX`)

![ELF Executable Sections](RotaJakiro_Lab/excutable_section.png)

---

### Q4: Which system call/function does the binary use to obtain its absolute path?
**Answer:** `readlink`

Filtering imported/embedded symbol strings with `strings RotaJakiro.malware | grep -E "read"` highlights **`readlink`** alongside `readdir`, `fread`, and `pthread_*` library references:

```bash
strings RotaJakiro.malware | grep -E "read"
```

On Linux, binaries invoke `readlink` against `/proc/self/exe` to resolve the absolute filesystem path of the currently running executable (which is also corroborated inside Ghidra's `FUN_00406fb0` routine in Q7).

![Strings Search Showing readlink](RotaJakiro_Lab/read_path.png)

---

## Phase 2: Dynamic Persistence Analysis (`strace`)

### Q5: As a persistence mechanism, the malware copies itself to two locations when executed by a regular, non root, user. What are the names of the new dropped binaries?
**Answer:** `gvfsd-helper,session-dbus`

Filtering `trace.log` (captured via `strace`; see Q9 for how the binary's self-deletion was neutralized for repeatable dynamic tracing) for file creation events (`O_CREAT`) reveals the exact paths created by the malware under the non-root user's home directory:

```bash
grep -E "O_CREAT" trace.log
```

The two dropped copies masquerading as legitimate desktop/session services are:
- `/home/remnux/.dbus/sessions/session-dbus`
- `/home/remnux/.gvfsd/.profile/gvfsd-helper`

In the same output, the malware also creates an XDG autostart entry (`/home/remnux/.config/autostart/gnomehelper.desktop`), modifies `/home/remnux/.bashrc`, and writes runtime/lock artifacts (`/home/remnux/.X11/X0-lock`, `/home/remnux/.network/.config/nstat`, and `/home/remnux/.X11/.X11-lock`):

![strace O_CREAT Output Showing Dropped Persistence Binaries](RotaJakiro_Lab/CREAT.png)

---

### Q6: Which file does the malware modify to ensure it runs every time a terminal session is started?
**Answer:** `.bashrc`

Filtering `trace.log` for write-only file opens (`O_WRONLY`) confirms that PID `4440` opens **`/home/remnux/.bashrc`** with `O_WRONLY|O_CREAT|O_APPEND` flags to append a startup command, ensuring execution whenever a new interactive terminal session begins:

```bash
grep -E "O_WRONLY" trace.log
```

```text
4440  openat(AT_FDCWD, "/home/remnux/.bashrc", O_WRONLY|O_CREAT|O_APPEND, 0666) = 3
```

![strace O_WRONLY Output Showing .bashrc Modification](RotaJakiro_Lab/Q6.png)

---

## Phase 3: String Obfuscation Analysis

### Q7: Which technique does the malware use to store strings before decrypting them?
**Answer:** `Stack Strings`

Inspecting `FUN_00406fb0` in Ghidra (`00406fd2`–`00407078`) shows the binary constructing encrypted byte arrays directly on the stack one byte at a time via consecutive `MOV byte ptr [RSP + local_48[i]], <imm8>` instructions (`local_48[0..0x1f]`), rather than storing plaintext strings in `.rodata`. Once assembled on the stack, the buffer is passed to a string decryption routine and then supplied as `__path` to `readlink(__path, __buf, 0xfff)`:

![Ghidra Stack Strings Construction in FUN_00406fb0](RotaJakiro_Lab/stack_strings.png)

---

## Phase 4: Self-Deletion Analysis & Binary Patching

### Q9: Which system call/function is used by the malware to delete the original, first executed, file?
**Answer:** `unlink`

Tracing the original sample's execution under `strace` shows the process (PID `4315`) immediately removing its own initial binary from disk once persistence setup completes via the **`unlink`** system call:

```text
4315  unlink("/home/remnux/Desktop/temp_extract_dir/RotaJakiro.malware") = 0
```

![strace Output Showing Self-Deletion via unlink](RotaJakiro_Lab/hide_behav.png)

---

### Patching `unlink` in Ghidra for Repeatable Dynamic Analysis

Because `RotaJakiro.malware` deletes itself during execution, running repeated dynamic tests requires neutralizing the `unlink` call first.

1. Locating the `unlink` import cross-reference in **Ghidra** leads to `LAB_00402f50` inside `FUN_00402f30`, where `CALL <EXTERNAL>::unlink` (`00402f50`) is immediately followed by `TEST EAX, EAX`, `SETZ AL`, and `MOVZX EAX, AL`—so a successful `0` return from `unlink` causes the wrapper function to return `1`:

![Ghidra Listing Before Patching unlink](RotaJakiro_Lab/before_patch.png)

2. Patching the 5-byte `CALL unlink` instruction at `00402f50` to `XOR EAX, EAX` (`31 c0`) followed by three `NOP` instructions (`90 90 90`) skips the file deletion while preserving `EAX = 0` so `FUN_00402f30` still returns `1` and continues execution normally:

![Ghidra Listing After Patching unlink](RotaJakiro_Lab/patch.png)

3. Exporting the patched binary as `patch.malware`, granting execute permissions, and running it under `strace` captures all file-related syscalls across forked child processes into `trace.log`:

```bash
chmod +x patch.malware
strace -f -e trace=file -o trace.log ./patch.malware
```

![Running Patched Binary Under strace](RotaJakiro_Lab/run_patch.png)

4. Checking the working directory afterwards confirms that `patch.malware` remains intact on disk alongside `trace.log`:

![Patched Binary Remaining After Execution](RotaJakiro_Lab/patch_remain.png)

---

## Indicators of Compromise (IOCs)

| Type | Indicator | Notes |
| :--- | :--- | :--- |
| **SHA256** | `d1cdeea8a081397632c0522476da2122f93c71cb14a36ad4e8d4351b3d65fd6d` | `RotaJakiro.malware` (ELF64 x86-64) |
| **Dropped Binary** | `~/.dbus/sessions/session-dbus` | Non-root persistence copy |
| **Dropped Binary** | `~/.gvfsd/.profile/gvfsd-helper` | Non-root persistence copy |
| **Persistence File** | `~/.bashrc` | Modified with `O_APPEND` for shell startup execution |
| **Autostart File** | `~/.config/autostart/gnomehelper.desktop` | XDG autostart persistence entry |
| **Runtime / Lock Files** | `~/.X11/X0-lock`, `~/.X11/.X11-lock`, `~/.network/.config/nstat` | Instance locking and runtime artifacts |
| **MITRE ATT&CK** | `T1070.004` (File Deletion), `T1546.004` (Unix Shell Configuration Modification), `T1547.013` (XDG Autostart Entries), `T1027` (Obfuscated Files or Information), `T1036.005` (Match Legitimate Name or Location) | Observed TTPs |
