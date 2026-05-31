# BabyRev — Reverse Engineering Writeup

## Challenge Description

We are given a binary named `babyrev` and need to recover the hidden flag.

This is a beginner-friendly reverse engineering challenge that uses XOR-based obfuscation.

---

# Step 1 — Identify the Binary

First, determine the file type.

```bash
file babyrev
```

Output:

```text
babyrev: ELF 64-bit LSB pie executable
```

This confirms that the challenge is a 64-bit Linux executable.

---

# Step 2 — Inspect Readable Strings

Next, check for readable strings inside the binary.

```bash
strings babyrev
```

Interesting output:

```text
Enter flag:
Wrong!
Correct!
```

No flag appears directly, meaning the flag is likely encoded or encrypted.

---

# Step 3 — Open the Binary in GDB

We can inspect the assembly using GDB.

```bash
gdb babyrev
```

Disassemble the `main` function:

```gdb
disas main
```

Inside the assembly, we notice the following instructions:

```asm
movb   $0x4a,-0x9(%rbp)
xor    -0x9(%rbp),%al
```

This reveals that:

- The program stores the XOR key `0x4a`
- Each character of the user input is XORed with this key
- The result is compared against encrypted bytes stored in memory

---

# Step 4 — Understand the Program Logic

The binary logic can be simplified into pseudocode:

```c
for(i = 0; i < len; i++) {
    if((input[i] ^ 0x4a) != encrypted[i]) {
        printf("Wrong!");
        return;
    }
}

printf("Correct!");
```

Since XOR is reversible:

```text
plaintext = encrypted ^ key
```

We can recover the original flag by XORing the encrypted bytes with `0x4a`.

---

# Step 5 — Extract the Encrypted Bytes

From the disassembly, the encrypted byte array is:

```python
enc = [
0x05,0x1c,0x18,0x0e,0x31,0x32,0x7a,0x38,
0x15,0x7b,0x39,0x15,0x24,0x7a,0x3e,0x15,
0x39,0x7a,0x15,0x22,0x7b,0x2e,0x2e,0x79,
0x24,0x37
]
```

---

# Step 6 — Decode the Flag

Write a short Python script to reverse the XOR operation.

```python
enc = [
0x05,0x1c,0x18,0x0e,0x31,0x32,0x7a,0x38,
0x15,0x7b,0x39,0x15,0x24,0x7a,0x3e,0x15,
0x39,0x7a,0x15,0x22,0x7b,0x2e,0x2e,0x79,
0x24,0x37
]

key = 0x4a

flag = ''.join(chr(x ^ key) for x in enc)

print(flag)
```

Output:

```text
OVRD{x0r_1s_n0t_s0_h1dd3n}
```

---

# Final Flag

```text
OVRD{x0r_1s_n0t_s0_h1dd3n}
```

---

# Conclusion

This challenge demonstrates a common beginner reverse engineering technique:

- Inspecting binaries with `strings`
- Disassembling functions with GDB
- Identifying XOR-based obfuscation
- Recovering hidden data using scripting

Although XOR obfuscation hides the flag from direct inspection, once the key and comparison logic are identified, recovering the original flag becomes straightforward.
