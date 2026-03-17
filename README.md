# xv6-mmap — Memory-Mapped Files in xv6 (RISC-V)

> **CSC3150 Operating Systems — Assignment 4**
> CUHK-Shenzhen · Fall 2025

Implementation of the `mmap` and `munmap` system calls in the [xv6-riscv](https://github.com/mit-pdos/xv6-riscv) teaching operating system, featuring lazy allocation, demand paging via page-fault handling, and fork-inherited VMA support (extra credit).

---

## Features

| Feature | Status |
|---|---|
| `sys_mmap()` — lazy address space reservation | ✅ |
| Page-fault handler — demand paging from file | ✅ |
| `sys_munmap()` — unmap + MAP_SHARED writeback | ✅ |
| `fork()` — VMA inheritance with `filedup()` | ✅ Extra credit |
| All `mmaptest` cases | ✅ |

### Test results
```
$ mmaptest
mmap_test starting
test mmap f: OK
test mmap private: OK
test mmap read-only: OK
test mmap read/write: OK
test mmap dirty: OK
test not-mapped unmap: OK
test mmap two files: OK
test mmap offset: OK
test mmap half page: OK
mmap_test: ALL OK
fork_test starting
fork_test OK
mmaptest: all tests succeeded
```

---

## Design

### VMA Struct (`kernel/proc.h`)

Each process holds an array of 16 VMA (Virtual Memory Area) slots:

```c
struct vma {
    uint64 addr;       // starting virtual address (page-aligned)
    uint64 length;     // length in bytes (page-aligned)
    int    prot;       // PROT_READ | PROT_WRITE | PROT_EXEC
    int    flags;      // MAP_PRIVATE or MAP_SHARED
    struct file *file; // backing file
    uint   offset;     // offset into file
    int    valid;      // 1 = in use, 0 = free
};
```

### `sys_mmap()` — Lazy Allocation (`kernel/sysfile.c`)

1. Fetch and validate all 6 arguments (`addr`, `length`, `prot`, `flags`, `fd`, `offset`)
2. Reject invalid combinations (e.g. `MAP_SHARED | PROT_WRITE` on a read-only file)
3. Find a free VMA slot in `p->vma[]`
4. Reserve address space by bumping `p->sz` — **no physical pages allocated yet**
5. Call `filedup(f)` to increment the file reference count
6. Return the reserved virtual address

### Page Fault Handler — Demand Paging (`kernel/trap.c`)

Triggered when the process first accesses an mmap'd address (`scause == 13` load fault or `scause == 15` store/AMO fault):

1. `r_stval()` gives the faulting virtual address; round down to page boundary
2. Walk the VMA array to find the matching region
3. `kalloc()` a physical page; if OOM, `setkilled(p)` and error out
4. `readi()` reads exactly one page from the file at the correct offset (zero-pads if EOF reached mid-page)
5. `mappages()` wires the page into the user page table with correct `PTE_U | PTE_R/W/X` flags

### `sys_munmap()` (`kernel/sysfile.c`)

1. Locate the VMA covering `[addr, addr+length)`
2. For `MAP_SHARED` mappings: walk each mapped page, and if present (`PTE_V`), write it back to the file via `writei()`
3. `uvmunmap()` to unmap and free physical pages
4. If the entire VMA is removed: `fileclose()` to decrement the file reference count, mark VMA slot free

### Fork VMA Inheritance (`kernel/proc.c`)

In `fork()`, after copying user memory:
- Iterate parent's `vma[]` array; copy each valid entry to the child
- Call `filedup()` on the backing file to keep the reference count correct
- Child page faults allocate independent physical pages (no copy-on-write sharing)

---

## Modified Files

| File | What changed |
|---|---|
| `kernel/proc.h` | Added `struct vma` definition; added `vma[VMASIZE]` field to `struct proc` |
| `kernel/proc.c` | Added VMA copy + `filedup()` loop in `fork()` |
| `kernel/sysfile.c` | Implemented `sys_mmap()` and `sys_munmap()` |
| `kernel/trap.c` | Added page-fault handler branch in `usertrap()` |

---

## Running

This repo contains only the **modified kernel files**. To run:

1. Clone xv6-riscv and replace the corresponding files:
```bash
git clone https://github.com/mit-pdos/xv6-riscv.git
cp kernel/proc.h   xv6-riscv/kernel/proc.h
cp kernel/proc.c   xv6-riscv/kernel/proc.c
cp kernel/sysfile.c xv6-riscv/kernel/sysfile.c
cp kernel/trap.c   xv6-riscv/kernel/trap.c
```

2. Build and run:
```bash
cd xv6-riscv
make qemu
```

3. Inside xv6:
```
$ mmaptest
```

> **Requirements:** QEMU ≥ 7.2.0, RISC-V cross-compiler toolchain (`riscv64-unknown-elf-gcc`)

---

## Key Concepts

- **Lazy allocation** — address space is reserved at `mmap()` time but physical pages are only allocated on first access, reducing memory pressure for large mappings
- **Demand paging** — the page fault handler is the core mechanism; each fault brings in exactly one 4096-byte page from the file
- **VMA tracking** — the kernel must remember what each virtual address range maps to so the fault handler can find the right file and offset
- **Reference counting** — `filedup()` on mmap, `fileclose()` on munmap/exit ensures files are not closed while still mapped
- **MAP_SHARED writeback** — dirty pages must be flushed to the file on `munmap` to ensure modifications are visible to other processes
