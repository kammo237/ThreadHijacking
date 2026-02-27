# ThreadHijacking

A Windows **Thread Hijacking** proof-of-concept written in C++, created for educational purposes in the field of offensive security research.

> ⚠️ **Legal Disclaimer:** This project is intended **strictly for educational and authorized penetration testing purposes only**. Using this tool against systems you do not own or have explicit written permission to test is **illegal** and unethical. The author assumes no liability for misuse.

---

## What It Does

This PoC demonstrates the **thread hijacking** code injection technique on Windows:

1. Enumerates running processes to find a target (default: `notepad.exe`)
2. Finds a thread belonging to that process
3. Allocates executable memory in the remote process
4. Writes a payload into that memory
5. Suspends the thread, redirects `RIP`/`EIP` to the payload, then resumes it

This technique is commonly studied in malware analysis and EDR evasion research.

---

## Prerequisites

- Windows 10/11 (x64)
- Visual Studio 2022 (with Desktop development with C++ workload)
- Administrator privileges (required for `OpenProcess`/`OpenThread`)

---

## Build Instructions

1. Open `ThreadHijacking.slnx` in Visual Studio
2. Select **Release | x64** configuration
3. Build → **Build Solution** (`Ctrl+Shift+B`)
4. Output: `x64\Release\ThreadHijacking.exe`

Or via Developer Command Prompt:
```
msbuild ThreadHijacking.slnx /p:Configuration=Release /p:Platform=x64
```

---

## Usage

1. Launch `notepad.exe` (or change the target in `main.cpp`)
2. Run the executable **as Administrator**
3. The tool will find the process, locate a thread, and inject the payload

> **Note:** The shellcode in this repo is a NOP sled placeholder. Replace it with your own payload for testing in an authorized lab environment.

---

## How Thread Hijacking Works

```
Attacker Process
    │
    ├─ OpenProcess()          → Get handle to target process
    ├─ VirtualAllocEx()       → Allocate RWX memory in target
    ├─ WriteProcessMemory()   → Write shellcode into target
    ├─ OpenThread()           → Get handle to target thread
    ├─ SuspendThread()        → Pause thread execution
    ├─ GetThreadContext()     → Read CPU registers (RIP/EIP)
    ├─ SetThreadContext()     → Redirect RIP → shellcode
    └─ ResumeThread()         → Resume → shellcode executes
```

---

## References

- [Microsoft Docs: Thread Hijacking](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/)
- [VX-Underground Malware Research](https://vx-underground.org)
- Sektor7 Malware Development Intermediate Course

---

## License

MIT License — see [LICENSE](LICENSE) for details.
