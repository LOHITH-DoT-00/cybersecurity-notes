# cybersecurity-notes 
# Phase-1-Fundamentals
01-Computer-Architecture.md

Phase 1 — Module 1: Computer Architecture
1. Core Hardware Components
A computer processes data using four main subsystems connected via pathways called buses (Data Bus, Address Bus, Control Bus).

CPU (Central Processing Unit): The brain that executes program instructions.

ALU (Arithmetic Logic Unit): Performs math (+, -) and logic (AND, OR, XOR).

Control Unit (CU): Fetches instructions from memory, decodes them, and directs execution.

Registers: Tiny, ultra-fast storage inside the CPU holding current instructions and memory addresses (e.g., RIP/EIP Instruction Pointer, RSP/ESP Stack Pointer).

CPU Architectures:

x86_64 (AMD64): Complex Instruction Set (CISC), 64-bit, used in most Windows/Linux laptops and servers.

ARM64 (AArch64): Reduced Instruction Set (RISC), power-efficient, used in smartphones (iPhone/Android) and modern Macs.

Why it matters in hacking: Compiled exploits and payloads (shellcode) are architecture-specific. An x86_64 payload will crash on an ARM64 target.

Memory Hierarchy (Fastest/Smallest → Slowest/Largest):

CPU Registers (nanoseconds, volatile)

CPU Cache (L1, L2, L3) (SRAM, volatile)

RAM (Random Access Memory) (DRAM, volatile—wiped on reboot; holds running programs and active credentials)

Storage (NVMe SSD / SATA SSD / HDD) (non-volatile—retains files after power loss)
