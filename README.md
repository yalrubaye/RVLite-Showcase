# RVLite - RISC-V RV32I Emulator

> **Live Demo: [https://rvlite.onrender.com](https://rvlite.onrender.com)**

A software implementation of the RISC-V RV32I base integer instruction set.
Includes a full toolchain: assembler, disassembler, CLI debugger, REST API,
and a Next.js visual debugger frontend.

> Source code is private. Available on request.

---

# Purpose

When you write software, the actual mechanics of how a CPU reads instructions, jumps between memory addresses, and manipulates registers is hidden from you.

The purpose of RVLite is to create a fully transparent, isolated sandbox to simulate these computing concepts without needing expensive physical hardware. It takes RISC-V assembly language, assembles it into binary machine code (1s and 0s), and executes it step-by-step just like a real microchip would.

# Benefits

1. **Risk-Free Hardware Learning**
Learning assembly language on a real physical machine can be dangerous — a bad memory pointer could crash your entire operating system. RVLite creates a safe virtual sandbox. If your code gets stuck in an infinite loop or tries to access restricted memory, it only crashes the software emulator, not your actual computer.

2. **High Visual Clarity (The Next.js Frontend)**
Reading raw assembly code can be incredibly abstract. The biggest benefit of this project's visual debugger is that it gives you a real-time window into the CPU:
   - Watch the Program Counter move line-by-line
   - Visually see hex values change inside the Registers as math operations occur
   - Track how data is being written into the RAM and ROM memory maps

3. **Accessible via the Web (The Node.js/Express API)**
Because this project features a REST API, the emulator isn't trapped inside a desktop command line. It turns the CPU emulator into a "cloud service." This allows other developers to build tools on top of it, submit code remotely, or integrate it into online computer science classrooms.

4. **Lightweight and Readable (TypeScript/RV32I)**
The RV32I instruction set is famously elegant — only 47 base instructions. By writing this emulator in TypeScript rather than C++, the codebase itself serves as a highly readable reference for how a CPU decoder and ALU work under the hood.

# Who is this for

- **Compiler Engineers** who want a lightweight virtual environment to test out RISC-V code generation
- **Professors** looking for a visual tool to demonstrate how instructions flow through a processor
- **Students** looking to master computer architecture and assembly language without pulling their hair out

---

## Tech Stack

| Layer | Technology |
|---|---|
| Core engine | TypeScript (no dependencies) |
| REST API | Node.js, Express, PostgreSQL |
| Frontend | Next.js 14, React 18, Tailwind CSS |
| CLI | Node.js, ts-node |
| Containerization | Docker (multi-stage build) |
| Deployment | Render |
| Testing | Jest, Supertest, React Testing Library |
| Monorepo | npm workspaces |

---

## Architecture

RVLite implements the **RV32I** base integer ISA — 47 instructions across six encoding formats (R, I, S, B, U, J).

```
rvlite/
├── core/      TypeScript RV32I engine (CPU, assembler, disassembler, VM)
├── api/       Node.js REST API (Express + PostgreSQL)
├── frontend/  Next.js visual debugger
└── programs/  Example RV32I assembly programs
```

### Registers

| ABI Name | Register | Description          |
|----------|----------|----------------------|
| zero     | x0       | Hardwired zero       |
| ra       | x1       | Return address       |
| sp       | x2       | Stack pointer        |
| gp       | x3       | Global pointer       |
| tp       | x4       | Thread pointer       |
| t0–t2    | x5–x7    | Temporaries          |
| s0/fp    | x8       | Saved / frame pointer|
| s1       | x9       | Saved                |
| a0–a1    | x10–x11  | Args / return values |
| a2–a7    | x12–x17  | Args                 |
| s2–s11   | x18–x27  | Saved                |
| t3–t6    | x28–x31  | Temporaries          |

### Memory Map

| Range                 | Region                          |
|-----------------------|---------------------------------|
| 0x00000000–0x000FFFFF | RAM (1 MB)                      |
| 0x00100000–0x001FFFFF | ROM (programs)                  |
| 0x00200000–0x002000FF | MMIO (display, keyboard, timer) |
| 0x00200100            | ECALL output port               |

### Instruction Encoding

RV32I uses six formats, all 4 bytes wide:

```
R-type: [funct7][rs2][rs1][funct3][rd][opcode]
I-type: [imm12][rs1][funct3][rd][opcode]
S-type: [imm[11:5]][rs2][rs1][funct3][imm[4:0]][opcode]
B-type: [imm[12|10:5]][rs2][rs1][funct3][imm[4:1|11]][opcode]
U-type: [imm[31:12]][rd][opcode]
J-type: [imm[20|10:1|11|19:12]][rd][opcode]
```

---

## Example Program

Try this in the live demo — counts from 0 to 10 using real RV32I instructions:

```asm
    .text
    .global _start

_start:
    addi a0, zero, 0
    addi a1, zero, 1
    addi t0, zero, 10

loop:
    beq  t0, zero, done
    add  t2, a0, a1
    addi a0, a1, 0
    addi a1, t2, 0
    addi t0, t0, -1
    jal  zero, loop

done:
    ebreak
```
