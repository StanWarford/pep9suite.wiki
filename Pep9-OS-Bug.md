Pep/9 currently has a bug in the operating system that is resolved by modifying the RTL specification of the trap implementation. The simulator clears the index register, where the original specification does not.

This behavior is demonstrated by the following two programs.

The below program terminates without producing any output, which is in error.

```
ldwx   0xffff, i  
ldwa   0x0063, i
stwa   num, d
hexo   num, d
stop
num:   .block 2 
.end
```

The below program produces an output of 0063, which is the correct behavior.

```
ldwx   0x0000, i  
ldwa   0x0063, i
stwa   num, d
hexo   num, d
stop
num:   .block 2 
.end
```

This is caused by an error at 0xFC52. The ldbx instruction does not clear the high order byte of the index register, so a value from before the trap may be preserved. When a non-unary instruction is decoded and the high order byte of the index register is non-zero, the indexed call at 0xFC6E erroneously jumps to an incorrect address.

This does not affect the unary path, as instruction at 0xFC5B clears the high order byte of the index register.

<img alt="screen shot 2019-02-11 at 19 59 57" width="578" src="https://user-images.githubusercontent.com/35609985/52610834-a7837500-2e37-11e9-803e-4f8f5e34a340.png">

In Pep/8, this was remedied by performing a load word accumulator 0, followed by loading the byte of interest.

Since Pep9Micro must already ship a custom operating system to accommodate byte aligned I/O, @StanWarford and I have decided to adhere to the original RTL specification of the trap instruction, and modify Pep9Micro's OS to have the correct behavior.

As Pep/9 is migrated to the new codebase, it will retain its additional behavior of clearing the index register on traps, in order to maintain consistency with the book.

This issue is being raised to inform the future maintenance programmer of this strange edge case in the operating system.