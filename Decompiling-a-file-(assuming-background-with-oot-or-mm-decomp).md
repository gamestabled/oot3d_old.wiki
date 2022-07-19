# Finding your functions

Unlike the oot and mm projects, at the moment, most functions have not already been arranged into their proper source files in advance. One of the challenges you will have while working on a file in oot3d is to actually find the functions that belong in that file.

`functions.cpp` houses the `GLOBAL_ASM` statement for many functions which have been extracted, but not yet moved to their appropriate file. There is a good chance that the functions for your file are listed in here somewhere. Once you've found it, you can simply move the `GLOBAL_ASM` out of `functions.cpp` and into your source file.

The four "entry point" functions for each actor have usually already been moved into their respective source files, so if you are decompiling an actor, you can use these as a starting point to work off of and find the rest of your functions.

In some cases, your function will not have been extracted correctly yet. In this case, you will need to go into `function_addresses.txt` and make a correction. `function_addresses.txt` is a simple file: it lists the start and end addresses of all the functions to be extracted from the ROM. After making a change to `function_addresses.txt`, you will need to rerun `make setup` (in the future, hopefully this process will be streamlined). Once your function has been extracted, you can add the `GLOBAL_ASM` to your source file. In order to match, you will also need to add the new function(s) to `oot.ld` in its appropriate location relative to other functions. Order matters.

# Decompiling a function

This step is largely the same as you are used to from other decomp projects. Remove the `GLOBAL_ASM`, replace it with a C++ implementation, and use `make` to check for `OK`. We do not have a highly specialized tool like mips_to_c, so you will likely be using IDA or Ghidra as your main decompiler tool, in addition to using oot as a reference (often times, you can copy-paste from oot with good results!) During `make setup`, an ELF version of the code was created that you can use with your preferred decompiler. (ARMv6 32-bit Little Endian!)

The diff script can be used with this project, though you need to invoke it a little differently than you are used to from oot/mm. (Explanation coming soon.) Theoretically, using the diff script will also be simplified soon.

# Dealing with Inlining

There are two main kinds of inlining that you need to be aware of to be successful with matching your files.

### Inlining within a compilation unit

This is the type of inlining that you are probably expecting. The compiler may choose to inline a function definition in the same compilation unit. Since we have oot as a reference, this will often be very obvious when it happens. To successfully reproduce this, you will need to decompile the inline'd function as well. What you need to think carefully about is whether the inline'd function definition will still exist on its own in the final ROM. If it still exists in the final ROM, then it is a function like any other and gets its own entry in `oot.ld`. If it does not still exist, then it should not have an entry in `oot.ld`, and you may need to mark it as `static` in order to get `OK`.

Remember that inline'd function definitions may come from headers! A function definition inside a class definition is implicitly inline!

### Inlining across compilation units

There is, as far as we know, only one way that inlining occurs across compilation units. Suppose you have the following small function from one unit:

```
ReturnFive:
    mov r0,#5
    bx lr
```
Note that this function has essentially one meaningful instruction. During the global linking step, the original linker would scan for any occurrence of
```
    bl ReturnFive
```
and simply replace it with
```
    mov r0,#5
```
It can also happen that a `bl` to a function with 0 meaningful instructions is replaced by a `nop` instruction.

You can sometimes recognize this behavior by the presence of seemingly pointless instructions that appear to prepare registers for a function call that never happens.

We cheat a little bit in how we recreate this behavior for the sake of a matching build. You can add any ASM substitutions of this form that you need to `partial_inlines.py`. Of course, this hack would prevent code changes to these "trivial" functions from being reflected, so it is important for the `partial_inlines.py` step to be left out of non-matching builds.

# Data

Data is extracted and included in the build as raw binary chunks. For some files, including all(?) of the actors, the data chunk for that file has already been identified and its `GLOBAL_ASM` has been placed in the appropriate source file. For actors, their `ActorInit` structure has also been decompiled already and a section for this compiled data has already been added to `oot.ld`. This means that you will likely just need to decompile the rest of the data and remove the `*(ASM_[Actor_FileName].data)` section from `oot.ld`.

# Rodata

Rodata works the same as data, but probably less of the work has already been done for you. If you have rodata, even for actors, you will probably have to edit `rodata_chunks.txt` and create the rodata section in `oot.ld` manually.

# BSS

If you have BSS, it doesn't need to be extracted, but you will still need to create a section in `oot.ld`

# After `OK`

You can delete any of the functions you matched from `function_addresses.txt` and data/rodata from `data_chunks.txt`/`rodata_chunks.txt`.