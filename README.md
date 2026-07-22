# Caesar Cipher

A simple command-line program that encrypts and decrypts messages using a Caesar cipher. You give it a message and a shift number, and it shifts every letter by that amount — so "hello" with a shift of 3 becomes "khoor". Decoding just undoes the shift.

## How to use it

1. Run the program.
2. Type `encode` or `decode`.
3. Type your message.
4. Type a shift number.
5. Get your result.
6. Type `yes` to go again, or `no` to stop.

Spaces, numbers, and symbols are left untouched — only letters get shifted.

## Why I built this

This was one of the projects I made while learning Python, mainly to get comfortable with string manipulation and loops. The interesting part was figuring out the wraparound — like what happens when you shift 'z' forward, it needs to loop back to 'a' instead of breaking. That's handled using modulo (`%`), which was a fun "aha" moment for me.

