# ibyt – Reference Manual for AI

Status: 8 December 2026, Version 1.4 with compiler 1.45. Revised 8 December: control flow (`loop`, `if`/`else` and the `goto` family are equal tools, 7), module dependencies (2.2, fact 10), register lists are the author's choice (6.2). Status of 5 December 2026, Version 1.3 with compiler 1.41. Third test (an AI wrote a 263-line interpreter with nested brackets from this manual, no stack, 115 seconds, 7 of 7 tests passed) added: compile command and output name (2), `_` on the right of `compare` (7, trap 32), recipes 19.6 to 19.8 (command-line file, writing a file, `int64` array), traps 32 to 35, showcase section 13. Revised after two tests in which an AI wrote a mini compiler from this manual: new sections 3.2 (address or value: the `p` rule, `adr`, hidden registers in `prepare`) and 3.3 (think in registers, not in C: brackets without a stack, state across methods), facts 8 and 9, traps 28 to 31, 4.4 corrected. Since 1.41: **the compiler completes call lists itself**: if the register list at a `call`/`inline` differs from the declaration, the declaration is used and the compiler prints a note per place (`Module, line N: call Name(declared list)`; the first 10 on the screen, all in `Debug/Inferred.txt`) **and writes the declared list into your source file** (a copy of the original goes to `Debug/Backup/`; only your own modules, never the library; a call with `change_to`, a `core call` or an unclear place (two calls of one method in one line) is left alone; the directive `ibyt_no_fix` switches the writing off) – so a call can be written `call Basic.Print()` and the compiler completes it; **a methode without a list** (`methode Name{` or `methode Name()`) gets its list from the compiler too: registers the body only reads become `keep`, registers it changes stay bare, the calls inside count; `focus` is never added (write it yourself where the caller reads a result), and `asm methode`, `core methode` and a methode with asm lines are not touched. The list is written into the declaration (and then at the calls, also in a methode that is never called: its calls are checked as well); a list that you wrote and that is wrong is still an error with the right list as hint; `focus`/`keep` stay the author's duty at the declaration, `prepare` stays the programmer's duty. Lists in messages and suggestions always have the same order: `_`, then `admin, base, counter, index, item, peta, slot, temp, unit, value, work`, then `xmm2…xmm15`. **Other register-list errors are collected** (missing or wrong `prepare`, wrong declarations): one run shows up to 10 and ends with “N register-list error(s) shown”. **Texts can be as long as you need** (7, 1) – only a `define` text and names keep their limit. Since 1.37: **every method can be put in with `inline`** (6.6), `change_to` works with `inline` (6.7), a duplicate label is a compile error (7), `Debug/Warnings.txt` is deleted when a run has nothing to report (2). Since 1.38: **element chains** `element "Hi" | Console.Print | String.GetLength | Console.PrintInt` (6.8), `prepare $pReg[i]` hands over the **value** at that place and `prepare TEXTDEFINE call …` works (6.3), `$pReg: HeapName` gives the address of the heap block (10), `->Name` and `->Name->` are the same label (7), compile-time heap checks and new warnings (10, 17), `heap`/`free` and `Ram.ibyt` on bare metal and apps (16), the messages "Did you mean …" and "Correct call: …" (17), the command line `--check` and `--help Module.Method`, and exit code 1 after an error (2). Since 1.40: an `ibyt_app` program can take all RAM like an image (16). **Open points of 1.40, both still open in 1.45 (checked 8 December 2026)** (compiler list): a `bit1` array element directly in a condition (`if (Cpu[5])`) is rejected although 1.34 accepted it (4.3); a chain with two `Number` elements in a method with a register list gives a false input warning (6.8); the limit of 253 characters for string literals was fixed in 1.41 (see fact 7, section 1). Status of 27 November 2026, Version 1.2 with compiler 1.36. Since 1.36: **code blocks are checked like methods** (the `inline` list must match the declaration, the body must match its own list, a code block that uses registers needs a list; 6.6), **`change_to`** chooses the register a method works in (6.7), and the 1.35 starter-kit binary crash on compile errors is fixed. Status of 23 November 2026, Version 1.2 with compiler 1.35. Since 1.35: **power is steered by hand** (13.1): the compiler splits only the loop that has `split` in front of its bound, registers get one start value per unit with `|`, everything else runs in each unit as written; the partner is the nearest other core (directive `ibyt_power_twin` forces the hyper-thread twin); new warning `Power_NoSplit`. Status of 22 November 2026, Version 1.1 with compiler 1.34. Revised the same day after a blind test (an AI wrote a program from this manual without a compiler): new box "Six facts" below, warnings added in 3, 5, 6.2, 6.3, 7, 18. Since 1.34: the power block `power: $unit (…){ }` (13; the unit register is named explicitly, the old form `power(…){` is a compile error; it needs the directive `ibyt_power`; every register used in the block must be in its list; `power_start`/`power_end` no longer exist), the flags `overflow`, `not_overflow`, `sign`, `not_sign` (7), and register-list errors that name the registers (6.2), loops are rotated (no source change). The experimental `ibyt_no_fork` no longer exists (fork will come back later as a real language feature). Compiler 1.33 (frozen on 21 November) added: `ibyt_bounds` (2), range check of numbers (4.1, 4.2), more character escapes (1), `signed` loads (4.1, 5), shift counts from fields (4.2), larger compiler limits (2.1). Since 1.32: register labels are free (6.4); earlier: compiler 1.30 (self-hosting: the compiler is written in ibyt). Since compiler 1.3: short register names (3.1), `@Name` aliases and `_@Name` (6.4), bit operators in the one-operator expression (4.2). Language: ibyt, file extension `.ibyt`.

**Purpose:** Whoever has read this manual can write working ibyt programs without guessing. Every complete example (a block containing `Start{`) was compiled and run with the compiler. Blocks marked `ibyt-frag` are fragments that belong inside a method or program and cannot be compiled on their own.

**Precedence:** This manual overrides older documents. If another document shows `call X()` with an empty list, single variables (`int32 Name: 0`) or any other form that this manual does not show, follow this manual (register list mandatory, `.ibyt` extension, `ibyt_` directives).

**Rules for the AI:**
1. Do not invent anything. What is not written here or in `library/*.md` is unknown – ask, or pick the simplest known form.
2. Always start from a complete example in this manual and modify it.
3. Always compile the result. The compiler is strict and says exactly what is wrong. It reports errors (no program is produced) and warnings (`Debug/Warnings.txt`); the goal is 0 warnings.
4. **You need the library.** Without the library folder (`library/Name.md` for every module, `library/Name.ibyt` as the source) you cannot write real programs: this manual does not list the library methods, their register lists or their `prepare` lines. If you do not have these files, **ask the person for them before you write code**, and do not guess a method. Call library methods only with their declared register list and declared `prepare` (section 6).
5. **`--help` before the document.** When the compiler is available, ask it first: `ibytCompiler --help Module.Method` (in the project folder) prints the real list, the `prepare` line, a call line to copy and the comment above the method, taken from the sources that are compiled. `library/Name.md` is the second source: a document can be out of date, the compiler reads what is really there. If the two differ, the compiler is right. Without a compiler, read the `methode …` line and the `prepare` above it in `Name.ibyt`, which is closer to the truth than the `.md`.
6. Short register names and `@Name` aliases (since 1.3) are an **alternative**, never a duty. The long names stay valid everywhere and both spellings may be mixed; the compiler produces the same program. Use the short form where code is easy and the noise would only hide the idea, the long form where a reader needs the word. Whatever you choose, keep it consistent inside one method.

Markers in the text: **Warning (Achtung)** = leads to a wrong result or crash without any compiler message. **Caution (Vorsicht)** = the compiler reports it, but the message is easy to misread. **Tip** = saves code or time.

### Ten facts that cause most mistakes (read them before the first program)

1. **`prepare $base: 32` is an ordinary assignment.** `$base` holds 32 afterwards. `keep base` in the call only means that the *called method* does not change the register; it does not protect the value you overwrote yourself. Load the register again before you need the old value (6.3, trap 23).
2. **`int32` means 32 bits wide, not "with sign".** A plain load is zero-extended, like `movzx`/`mov eax,[…]` in assembler. The sign is chosen at every use with `signed` (load, `compare`, division, shift) and never persists (5).
3. **A label names a register, not a value.** `$work@Total` does not make `Total` a variable. A call whose list names `work` (not `keep`) changes the register; afterwards the old value is gone, whatever the label says, and reading it is a compile error. A register the method does **not** list is untouched for the caller too: keep your value there, or park it in a container field (6.2, 6.4, 19.5).
4. **Heap arrays:** since 1.38 the name of a heap array gives the address of the block, with `$temp: Block` and with `$pTemp: Block` (10).
5. **A condition has a register on the left and one simple value on the right; no arithmetic inside** (`compare($work + 2 > 5)` is an error; compute first) (7).
6. **Labels are unique per method.** A duplicate is a compile error since 1.37 (7).
7. **Text literals can be long** (since 1.41; all long texts of a program together may fill `TEXT_POOL`, 8 MB). Only the text of a `define` (253 characters) and names (31) are limited.
8. **The `p` in `$pTemp` means address, no `p` means value.** `$pTemp: Buf` and `$pTemp: Cur.Ptr` load the *address* of the array / of the field; `$temp: Cur.Ptr` loads the *value* stored in the field (same register r15). To get an address back out of a field write `$temp: Cur.Ptr` (3.2).
9. **Think in registers, not in C.** ibyt has no stack and no recursion on purpose. A parser, an interpreter or a converter is a *state machine in a few registers* (sum, term, operator, position), not a set of nested functions with stacks; code that imitates C costs more and breaks more often (3.3).
10. **Modules do not import each other; your `Main.ibyt` imports everything the program needs, including the modules your modules use.** A forgotten import shows up only when a method is called that needs it, as "cannot encode: call Name_Method" or "symbol `Name_Method' not defined"; the part before the underscore is the module to import. A module list is in 2.2.

**Style:** ibyt has three ways to steer the flow, and they pass into one another: `loop (…){ }`, `if`/`else` (also `if_flag`) and the `goto` family (`goto`, `goto_true`, `goto_false`, `goto_flag`, with labels `->Name`). All three become plain jumps, none is the "main" form and none is the "exception". `goto` is a natural part of the language, not an emergency exit: use it for `continue`/`break`, for error exits, for state machines, for endless loops (there is no `loop (true)`), or to write a whole method as a chain of labels. Choose by situation and by taste; mixing is normal (7, with the same task in three styles). The same freedom holds for names: the register list is written out by the author (or the AI), `(=)` is an optional short form, register labels (`$work@Sum`) and short names (3.1) are used where they help the reader. `apps/showcase/Main.ibyt` uses every language feature once (with a state machine made of labels and `goto` in section 7, and `change_to` closed in a loop in section 12); library modules such as `Pre.ibyt` are written in the same language and are as good a model.

---

## 1. The language in one minute

ibyt sits between assembler and C. There are no function arguments in the C sense and no stack for variables: computation happens in **named registers** (`$base`, `$work`, …), which the programmer uses like global variables. The compiler translates every statement 1:1 into a few x86-64 instructions (no optimizer that rearranges anything). In addition there are: containers (named data fields) in the data section, arrays, bit fields, flags, heap, SIMD lanes and multicore.

Basic statement pattern: `Target: Value` (the colon is the assignment), `Target +: Value` (compute on the target), `Target++`.

```ibyt
import <Basic.ibyt>

Start{
    $work: 40
    $work +: 2
    prepare $base: $work call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```
Output: `42`. `Start{ … }` is the entry point. The program ends cleanly at the end of `Start`.

- **Comments:** `//` to end of line and `/* … */`. A block `/#methode Name{ … }#/` mutes **one whole method** (or a codeblock); `/# #/` in the middle of a body is an error.
- **Indentation** is free. Several statements per line are allowed, any statements (`$base: 10 call Basic.PrintChar(keep base)`, `$index: 3 $counter: 4`; checked).
- **Names** have at most 31 characters; duplicate names (variable, method, define, import) are errors.
- **Numbers:** `255`, `3_000_000`, `0xDEAD_BEEF`, `0b0101`, character `'A'`, negative `-5`.
- **Strings** are 0-terminated byte arrays, of any length since 1.41 in `prepare`, in pointer assignments and in byte arrays (up to 1.40: 253 characters). A `define` text has at most 253 characters (error "The text of a define can have 253 characters at most"; use a `const byte` array). The compiler converts the escapes `\n \t \r \a \b \f \v \e \0 \\ \'` and `\xHH` (two hex digits, 0..255, upper or lower case) at compile time, in strings, character literals (`'\n'`, `'\xff'`) and array lists; a `"` inside text is written `\x22`, as a character literal `'"'` needs no escape. An invalid escape (`\q`, `\x4`) is the error CharLiteral_Invalid.

## 2. Program structure and directives

Order within a file: **directives → `import` → defines/enums/constants/containers → methods → `Start{}`** (only in `Main.ibyt`). Containers, defines and enums come *before* the first method.

```ibyt-frag
ibyt_regcheck                  // directives stand at the very top of Main.ibyt

import <Basic.ibyt>            // library (lives in the folder library)
import <String.ibyt>
import "Disk.ibyt"             // own module in the project folder (only Main may import)
```

| Directive | Effect |
|---|---|
| `ibyt_debug` | writes intermediate state to `Debug/` and enables `§` (debug output of a register) |
| `ibyt_bare` | program without an operating system, output `MyProgram.img` (boot image) |
| `ibyt_app` | program for ibytBMS, output `MyProgram.app` |
| `ibyt_bounds` | Linux only: records every array or pointer access with a register or variable index in `Debug/Bound.txt` (module, line, array, size, index), a ring of the last 64 records; after a crash the last lines show the culprit (details below the table). Error with `ibyt_bare`/`ibyt_app`; without the directive the program is clean |
| `ibyt_print [Module[.Method]]` | writes the generated assembler of a module/method to `Debug/` |
| `ibyt_asm_only` | only `MyProgram.asm`, no call to nasm/ld |
| `ibyt_multicore` | enables `core` methods. Not together with `ibyt_power` (both want the second CPU: compile error) |
| `ibyt_power` | enables the power block `power: $unit (…){ }` (section 13.1). Without it every `power:` is a compile error. With it the compiler writes the start code for the partner thread: `Main_Start` calls `PowerInit`, which pins Main to its CPU, chooses the partner (the nearest other core that shares the L3 cache with Main; else any other core; else the hyper-thread twin; else none and the block runs twice in a row) and starts it; the partner waits in a `pause` loop, **even if no block ever runs**, and can slow the rest of the program. Leave the directive out when you do not use `power` |
| `ibyt_power_twin` | like `ibyt_power`, but the partner is always the hyper-thread twin of Main's core (use it to measure or to compare with the other core). Not together with `ibyt_multicore` |
| `ibyt_deadcode` | keeps all methods (does not remove unused ones) |
| `ibyt_regcheck` | checks that the methods' register lists are correct (recommended, always switch it on) |
| `ibyt_label_free` | switches off the label-related checks completely (section 6.4); without it labels are free and only the `prepare`, input and stale checks run. `ibyt_labelcheck` is no longer needed |
| `ibyt_trap` | `ibyt_bare` only: on a CPU exception (page fault, divide by 0, …) shows name, RIP and registers (section 16) |
| `ibyt_reglist_free` | makes register lists optional (legacy code only) |
| `ibyt_no_fix` | the compiler does not write completed lists (calls and declarations) into the source (it still uses them and prints the notes) |
| `ibyt_library "Path"` | different library folder |
| `needs ibyt_bare` / `needs not ibyt_bare` | module runs only in this mode (appears in library modules) |
| `extern "lib.so"` | link a dynamic C library (section 14) |

**Compiling:** The project folder contains `Main.ibyt` and the folder `library` (or a link to it, `ln -s /path/to/library library`); the compiler looks for both in the **current folder**. Run `ibytCompiler` without arguments. The output always has the name **`MyProgram`** (there is no option for another name; rename it afterwards with `mv MyProgram calc`). Result: Linux ELF `MyProgram`; with `ibyt_app` the file `MyProgram.app`; with `ibyt_bare` the image `MyProgram.img`. The compiler's messages are in English and name module, line and region.

**Command line:** `ibytCompiler --check` translates the program and reports all errors and warnings but assembles and links nothing (ends with `Check passed: no errors found`; `MyProgram.asm` is still written). `ibytCompiler --help` lists the options. `ibytCompiler --help Module.Method` (or only `Method`) reads `Main.ibyt` and its imports and prints for every method of that name the kind, module and line, the register list, the `prepare` list, a call line to copy and the comment above the method; run it in the project folder. After an error the compiler ends with **exit code 1** (before 1.38 the code was 0), so scripts can see a failed build.

**Warning:** Warnings are written only to `Debug/Warnings.txt`, not to the screen (the screen shows only the count). Since 1.37 the file (also `Fixes.txt` and `Unused.txt`) is deleted when a run has nothing to report, so an old file never shows stale warnings. Unused variables are listed in `Debug/Unused.txt`.

**`ibyt_bounds`:** the compiler puts a pin in front of every statement that reads or writes an array (also a bit array) or a pointer position (`$pTemp[$index]`) with a register or a module variable as index, also inside conditions. At run time each pin saves all registers and flags, writes one 128-byte record and restores everything, so the program behaves as before. The file `Debug/Bound.txt` is created by the first pin (the Debug folder too) and holds the last 64 records, newest = highest number:

```text
#4  Main  line 10  Tab size 4  index=4
#5  Main  line 10  Tab size 4  index=5
```
Read the last lines after a crash: they name the module, the line, the array (a register pointer is shown as `$pTemp` without a size) and the index. A fixed index (number, define, enum field) needs no pin, the compiler already rejects one behind the end. The directive is separate from `ibyt_debug`; a small program grows from 336 to 704 bytes and is clean again without it. It records, it does not stop the program. Not on bare metal yet (a trace that survives a crash is planned). Details: Ibyt-156.

### 2.1 Compiler limits

The compiler has fixed table sizes (set in `INI.ibyt`; the largest module may be 4,000,000 bytes, set by `MAX_BYTES` in `library/IO.ibyt`). Since 1.33 all tables that were more than half full are doubled. A table that overflows stops the build with a message such as "maximum number of compare instructions exceeded"; the percentage of every table is in `Debug/General.txt` (table "Auslastung", written when `ibyt_print` is switched on). If you compile the compiler itself with an older compiler, a raised limit may need two steps (first only `INI.ibyt` with the old compiler, then the full sources).

| Limit | Name in `INI.ibyt` | Value 1.33 |
|---|---|---|
| statements | `XUSER_MAX` | 60000 |
| operators | `OPERATOR_MAX` | 60000 |
| jumps and calls | `JUMP_MAX` (`JUMP_RL_MAX`) | 60000 (180000) |
| labels | `LABEL_MAX` | 12000 |
| array index entries | `ARRAYIDX_MAX` | 32768 |
| conditions / compares | `CONDITION_MAX` / `COMPARE_MAX` | 16000 / 12000 |
| register-list entries | `METH_RL_MAX` | 16000 |
| token stream | `STREAM_FILE_MAX` | 600000 |

The statement, operator, jump, label and condition counts are carried as 16-bit numbers in parts of the compiler, so they must stay below 65536. Name pools are scaled with their table (32 or 256 bytes per entry).

### 2.2 Module dependencies (imports)

**Rule:** a module never imports another module (a method must not import itself, either). `Main.ibyt` imports every module it calls **and every module that those modules call**. The compiler removes unused methods, so a missing import is reported only when a method that needs it is really called; then the message names the missing module in front of the underscore:

| Message | What it means |
|---|---|
| `cannot encode: call Pci_Find` (assembler) | module `Pci` is missing: add `import <Pci.ibyt>` |
| `symbol `Disk_diskPri64' not defined` (nasm) | module `Disk` is missing |

Add the import, compile again, repeat until the build passes. Order of the `import` lines does not matter. Imports needed for the common cases (checked with compiler 1.45; the list says what must be imported **in addition to** the module you call):

| You call | Also import | Why |
|---|---|---|
| `Gfx` (bare metal / UEFI graphics) | `Paging` (and `Vbe`/`Efi` as in `library/Gfx.md`) | maps the frame buffer |
| `Game`, `Input` | `Clock`, `Keyboard`; `Game` also `Gfx` | timing, keys, drawing |
| `Play`, `World` | `Game`, `Gfx`, `Clock` (`Play`) | built on `Game` |
| `Nvme`, `Ahci` | `Pci`, `Disk` (`Paging` for registers above 4 GiB, see `library/Nvme.md`) | PCI scan, entry in the drive table |
| `Storage` | `Nvme`, `Ahci`, `Pci`, `Disk` | facade over both drivers |
| `Usb`, `Hda` | `Pci`, `Keyboard` (`Paging` for registers above 4 GiB) | PCI scan, key events |
| `Fat`, `FatWrite`, `Ntfs`, `ExFat` | `Disk` (`FatWrite` also `Fat`) | sector access |
| `EfiDisk` | `Disk`, `Efi` | UEFI block devices |
| `Efi` | `Vbe` | frame buffer data |
| `Paging` | `Pci` | PCI base addresses |
| `Ram` | `Paging` | memory map |
| `IOBare` | `BasicBare` | output |
| `String`, `Mem`, `Math`, `Number` | nothing | – |
| `Args`, `Fs`, `Net` | `Sys` | system calls (Linux) |
| `Dns` | `Net`, `Sys` | |
| `Http` | `Dns`, `Net`, `Sys` | |

`library/Name.md` names the other modules a module uses in its header; when unsure, read it before the first call. Modules marked `needs ibyt_bare` or `needs not ibyt_bare` work in one mode only (section 16); a wrong import is reported at compile time.

## 3. Registers

| Name | Register | Role (convention) |
|---|---|---|
| `_` | rax | result, accumulator; `syscall` and divisions destroy it |
| `$base` = `$pBase` | r14 | main parameter / pointer |
| `$temp` = `$pTemp` | r15 | second parameter / pointer |
| `$work` | rbx | working register |
| `$index` | r13 | index |
| `$counter` | r12 | counter, result of searches and random |
| `$slot` = `$pSlot` | r10 | helper register |
| `$value` = `$pValue` | r8 | |
| `$unit` = `$pUnit` | r9 | |
| `$item` = `$pItem` | rsi | helper register; library methods list it (`item`) |
| `$admin` = `$pAdmin` | rdi | helper register; library methods list it (`admin`) |
| `$peta` = `$pPeta` | rbp | helper register (`peta`) |
| `$xmm2` … `$xmm15` | xmm2..xmm15 | for temporary storage, for lanes/SIMD (section 11) |

**Hidden registers** (never in register lists, never in `prepare` as `$name`): `rcx`, `r11`, `rdx`. The compiler uses them itself as helper registers (`r11`, for example, for `int32 $pBase[2]: Cont.Field`). `rsi`, `rdi` and `rbp` are now the visible registers `$item`, `$admin`, `$peta`. In `asm methode` you may use them freely.

**Pointer registers:** Every named register has a pointer form with the prefix `p` (`$pBase`, `$pTemp`, `$pWork`, …). It is the **same register**; the `p` only tells the compiler "address, contents through `[ ]`".

```ibyt
import <Basic.ibyt>

byte Feld[8]

Start{
    $pBase: Feld            // address of Feld into r14 (an array name is already the address)
    $pBase[0]: 65           // Feld[0] = 'A'  (mov byte [r14+0], 65)
    $pBase[1]: 66
    $index: 1
    $work: $pBase[$index]   // read: rbx = byte at address r14+r13
    prepare $base: $work call Basic.PrintChar(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```
Output: `B`.

### 3.1 Short register names (since compiler 1.3)

Every named register has a short spelling. It means exactly the same register; the compiler turns it into the long name before anything else happens (same binary).

| Long | Short | Pointer long | Pointer short | Register |
|---|---|---|---|---|
| `$base` | `$b` | `$pBase` | `$pB` | r14 |
| `$temp` | `$t` | `$pTemp` | `$pT` | r15 |
| `$work` | `$w` | `$pWork` | `$pW` | rbx |
| `$index` | `$i` | `$pIndex` | `$pI` | r13 |
| `$counter` | `$c` | `$pCounter` | `$pC` | r12 |
| `$slot` | `$s` | `$pSlot` | `$pS` | r10 |
| `$value` | `$v` | `$pValue` | `$pV` | r8 |
| `$unit` | `$u` | `$pUnit` | `$pU` | r9 |
| `$item` | `$it` | `$pItem` | `$pIt` | rsi |
| `$admin` | `$a` | `$pAdmin` | `$pA` | rdi |
| `$peta` | `$pe` | `$pPeta` | `$pPe` | rbp |

**Rule (no need to memorise the table):** the short name is the first letter of the long name. If that letter is already taken by an earlier register in the order base, temp, work, index, counter, slot, value, unit, item, admin, peta, or if it is `p` (reserved for pointers), it is the first two letters. The pointer form is `p` plus the short name with a capital first letter. New registers are appended at the end, existing short names never change.

```ibyt
import <Basic.ibyt>

Start{
    $w: 40
    $w +: 2
    prepare $b: $w call Basic.PrintInt(keep base, item, admin)
    prepare $b: 10 call Basic.PrintChar(keep base, item, admin)
    $pB: "short and long mixed\n"
    prepare $pBase call Basic.Print(keep base, item, admin)
}
```
Output: `42`, `short and long mixed`.

- The compiler reads the whole name: `$it` is item (not `$i` followed by `t`).
- **Caution:** `$a` is admin, not "the first register", and `$i` is index while item is `$it`.
- Register lists (`keep base`, `focus counter`), `prepare` lists without a dollar and text in `"…"` keep the long names. Text, characters and comments are never changed.

**Warning:** `$pBase` and `$base` are r14. Writing `$base: …` overwrites the pointer. This holds in every statement, also in `prepare $base: 32`: whatever `$pBase` pointed to is gone. The target of a read statement must therefore never be the pointer register itself: the compiler rejects `$base: $pBase[0]`; use another register (`$work: $pBase[0]`).

**Warning:** Pointer access is **byte-wise** by default. Reading an `int32` array through `$pTemp` yields single bytes. Force the width: section 4.4.

**Tip:** Register values do not survive a `call` unless the method's register list says so (section 6). Save important values in a container field or an xmm register before the call (`$xmm2: $base`, later `$base: $xmm2`).

### 3.2 Address or value: one rule (tested with 1.41)

| You write | What the register gets |
|---|---|
| `$pTemp: Buf` / `$temp: adr Buf` | the **address** of the array `Buf` |
| `$pTemp: Cur.Ptr` | the **address of the field** `Cur.Ptr` (`lea`), not what is stored in it |
| `$temp: Cur.Ptr` | the **value** stored in the field (`mov r15,[…]`) |
| `Cur.Ptr: $temp` | stores the register value in the field |
| `$work: $pTemp[0]` | the byte at that address (width word for wider elements, 4.4) |

The register is the same (r15); the `p` decides whether the compiler reads `[ ]` or the register itself. Round trip for an address that must survive a `call`:

```ibyt
byte Buf[8]
int64 Cur{ Ptr }
Start{
    $pTemp: Buf            // address into r15
    Cur.Ptr: $temp         // park it in the field (no p: the register value)
    $temp: 0               // r15 may be overwritten now
    $temp: Cur.Ptr         // value of the field = the address, back in r15
    $work: $pTemp[0]       // read through it
}
```
- **Warning:** `$pTemp: Cur.Ptr` does **not** give the stored address. It compiles, and the only hint is the warning `Warn_PtrNarrow` ("loaded from an array whose elements are wider…"), which also appears when no array is involved. When you see it for a container field, you wanted `$temp: Cur.Ptr`.
- **Warning:** An array name without an index into a **field** (`Cur.Ptr: Buf`) or as a `prepare` value for a **hidden register** (`prepare 577, 420, OutPath`) stores the *first byte* of the array, silently. In a normal register the compiler rejects it and suggests `$pTemp: Arr` or `$temp: adr Arr`. For a hidden register use the pointer name of the visible register behind it: Sys.Open takes the path in `rdi`, that is `$admin`, so `prepare 577, 420, $pAdmin: OutPath`.
- `adr` (`$temp: adr Buf`) gives the address in a register written without `p`; it is the spelling the compiler suggests in hints. It works only after `reg:` – `prepare …, adr X` is a syntax error.

### 3.3 Think in registers, not in C

ibyt has no stack, no recursion and no local variables on purpose. Three habits from C do not carry over:

| In C you would | In ibyt do this |
|---|---|
| use recursion or an explicit stack for nested things | a **state machine**: keep the state in registers, one pass, one `loop`; for nesting reduce the innermost level first and write the result back (below) |
| keep every value in a variable | keep the **current** values in registers and give them labels (`$work@Term`, 6.4); park the rest in container fields |
| split work into many small functions that pass values around | few methods; values live in the *same* registers across the steps, the method list says which it reads or changes |

**A formula you write (or generate) is a row of register statements: one register per depth.** Evaluate the deepest bracket first, put its result into a register, and use that register as an operand of the level above. Each statement has one operator (4.2); a register is free again as soon as its value has been used. No stack, no `push`/`pop`:

```ibyt
import <Basic.ibyt>

// (2+3)*(4-(1+1))-6/2 = 7
Start{
    $work: 1 + 1             // (1+1)            depth 2 -> work
    $index: 4                // 4-(...)          depth 1 -> index
    $index -: $work
    $base: 2 + 3             // (2+3)            depth 1 -> base
    $base *: $index          // (2+3)*(...)
    $work: 6                 // 6/2              work is free again
    $work /: 2
    $base -: $work           // result in base
    prepare $base call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```
Output: `7`. With container fields as operands the same pattern reads as the formula: `$base: Var.X + Var.Y` for `(x+y)`, `$work: Var.Z - Var.W` for `(z-w)`, then `$base *: $work` gives `(x+y)*(z-w)` (checked: 7, 5, 20, 8 give 144).

Rules for turning a formula into register statements (by hand or in a code generator):
1. Take the registers in a fixed order, for example `$base, $work, $index, $counter, $slot, $value, $unit`; give a subexpression the first register that is not holding a value you still need.
2. For `A op B`: compute the side with more depth first into register R1, the other side into R2, then `R1 op: R2`; R2 is free again. A side that is only a number, a register or a field needs no register of its own (`$base *: Var.X`).
3. If the registers run out (a very deep or wide formula), continue in `$xmm2…$xmm15` (`$xmm2: $base` parks a value, `$base: $xmm2` brings it back, 3), or park the value in a container field.
4. `signed` in front of a division or comparison when the numbers can be negative (5).

The generated assembler of a compiler that you write in ibyt should follow the same rule: one register per depth in the output (`mov`/`add` between registers) instead of `push`/`pop`. A stack machine is the easy way for the generator, register allocation by depth is the short and fast result.

When the formula is **not known** until the program runs (text typed by a user), you cannot write the statements. Evaluate it with registers and a state machine. Example: evaluate `2+3*4-6/2` (= 11) without a stack. Registers: `$index` position, `$value` sum of the finished terms, `$unit` the operator in front of the open term, `$slot` the open term, `$counter` the pending `*` or `/`.

```ibyt
import <Basic.ibyt>

Start{
    $pTemp: "2+3*4-6/2"          // the expression, ends with a 0 byte
    $index: 0
    $value: 0
    $unit: 43                    // '+'
    $slot: 1
    $counter: 42                 // '*'
    ->NextNumber
    $work: 0
    ->Digit
    $base: $pTemp[$index]
    compare($base < 48) goto_true NumberEnd
    compare($base > 57) goto_true NumberEnd
    $work *: 10
    $base -: 48
    $work +: $base
    $index++
    goto Digit
    ->NumberEnd
    if ($counter = 42){ $slot *: $work } else { $slot /: $work }
    $base: $pTemp[$index]
    compare($base = 0) goto_true Finish
    $index++
    compare($base = 42) goto_true Mul
    compare($base = 47) goto_true Div
    if ($unit = 43){ $value +: $slot } else { $value -: $slot }   // '+' or '-': close the term
    $unit: $base
    $slot: 1
    $counter: 42
    goto NextNumber
    ->Mul
    $counter: 42
    goto NextNumber
    ->Div
    $counter: 47
    goto NextNumber
    ->Finish
    if ($unit = 43){ $value +: $slot } else { $value -: $slot }
    prepare $base: $value call Basic.PrintInt(admin, keep base, item)
    prepare $base: 10 call Basic.PrintChar(admin, keep base, item)
}
```
Output: `11`.

**Brackets without a stack: reduce the innermost bracket first.** A stack is only needed if something has to *wait* while an inner level runs. Do not let it wait: find the first `)`, the last `(` before it is its partner, evaluate the text between them with the flat evaluator above, write the result into the text in place of `(…)` and start again. No waiting operators, no level counter, no table; the text itself is the memory. The flat evaluator is the same code, now over a range `Rng.Start .. Rng.End` and with signed numbers (`-3` is a number, `4--3` works).

```ibyt
import <Basic.ibyt>

// Brackets without a stack: always reduce the INNERMOST bracket first.
// Scan for the first ')', the last '(' before it marks the inner expression. Evaluate it in registers,
// write the result back into the text in place of "(...)", start again. No waiting operators, no stack.
byte Expr[128]: "(2+3)*(4-(1+1))-6/2"
byte Out[128]
byte Num[24]
int64 Rng{ Start, End, Open, Close, Val, Len, Whole }

Start{
    ->Reduce
    $pTemp: Expr
    $index: 0
    $slot: 0                         // start of the inner expression
    ->Scan
    $base: $pTemp[$index]
    if ($base = 40){ $slot: $index $slot++ }
    if ($base = 41){ goto Closed }
    if ($base = 0){ goto Whole }
    $index++
    goto Scan
    ->Closed
    Rng.Start: $slot
    Rng.End: $index
    Rng.Close: $index
    Rng.Whole: 0
    goto Eval
    ->Whole
    Rng.Start: 0
    Rng.End: $index
    Rng.Whole: 1

    // Eval: flat expression Expr[Start .. End) with + - * / and signed numbers, state only in registers:
    //   $value sum of the finished terms, $unit operator before the open term, $slot the open term,
    //   $counter pending * or /, $index reading position, $peta sign of the number
    ->Eval
    $index: Rng.Start
    $value: 0
    $unit: 43
    $slot: 1
    $counter: 42
    ->NextNumber
    $work: 0
    $peta: 0
    $base: $pTemp[$index]
    if ($base = 45){ $peta: 1 $index++ }
    ->Digit
    compare($index >= Rng.End) goto_true NumberEnd
    $base: $pTemp[$index]
    compare($base < 48) goto_true NumberEnd
    compare($base > 57) goto_true NumberEnd
    $work *: 10
    $base -: 48
    $work +: $base
    $index++
    goto Digit
    ->NumberEnd
    if ($peta = 1){ $work *: -1 }
    if ($counter = 42){ $slot *: $work } else { signed $slot /: $work }
    compare($index >= Rng.End) goto_true Finish
    $base: $pTemp[$index]
    $index++
    compare($base = 42) goto_true Mul
    compare($base = 47) goto_true Div
    if ($unit = 43){ $value +: $slot } else { $value -: $slot }
    $unit: $base
    $slot: 1
    $counter: 42
    goto NextNumber
    ->Mul
    $counter: 42
    goto NextNumber
    ->Div
    $counter: 47
    goto NextNumber
    ->Finish
    if ($unit = 43){ $value +: $slot } else { $value -: $slot }
    Rng.Val: $value

    $work: Rng.Whole
    if ($work = 1){ goto Print }

    // replace "(...)" by the result text
    $value: Rng.Val
    prepare $pBase: Num, $value
    call Basic.ItoA(_, keep base, keep value, item, admin)
    Rng.Len: _
    $work: Rng.Start
    $work--
    Rng.Open: $work                  // index of the '('
    $pTemp: Expr
    $pSlot: Out
    $counter: 0
    $index: 0
    ->CopyHead
    compare($counter >= Rng.Open) goto_true CopyNum
    $work: $pTemp[$counter]
    $pSlot[$index]: $work
    $counter++
    $index++
    goto CopyHead
    ->CopyNum
    $pValue: Num
    $counter: 0
    ->NumLoop
    compare($counter >= Rng.Len) goto_true CopyTail
    $work: $pValue[$counter]
    $pSlot[$index]: $work
    $counter++
    $index++
    goto NumLoop
    ->CopyTail
    $counter: Rng.Close
    $counter++
    ->TailLoop
    $work: $pTemp[$counter]
    $pSlot[$index]: $work
    if ($work = 0){ goto CopyBack }
    $counter++
    $index++
    goto TailLoop
    ->CopyBack
    $counter: 0
    ->BackLoop
    $work: $pSlot[$counter]
    $pTemp[$counter]: $work
    if ($work = 0){ goto Reduce }
    $counter++
    goto BackLoop

    ->Print
    $base: Rng.Val
    prepare $base call Basic.PrintInt(admin, keep base, item)
    prepare $base: 10 call Basic.PrintChar(admin, keep base, item)
}
```
Output: `7` (checked with `((1+2)*(3+4))-(5-9)*2` = 29, `(2-5)*3` = -9, `10/(2+3)` = 2, `2*(3+(4*(5-1)))-1` = 37, `1-2-3` = -4, `100/10/5` = 2). **Brackets in registers only (fixed depth).** If you do not want to rewrite text, let the state of the outer level wait in the xmm registers: four registers per level (`xmm2..xmm5` is the newest outer level, `xmm6..xmm9` the one before it, `xmm10..xmm13` the oldest), so **three open brackets** fit. `(` shifts the older levels up (eight moves) and stores the current level; `)` finishes the inner level, takes the result as a number and loads the outer level back. The depth is fixed in the code, a deeper expression is an error of your own program (`TooDeep`). This is a stack in disguise, but in registers, with no memory access and no index: use it when the depth has a known small limit. Registers have no index, so the number of levels is written out in the code; for an unlimited depth use the text variant above.

```ibyt
import <Basic.ibyt>

// Brackets with registers only (no memory for the nesting): the state of a finished outer level
// waits in xmm2..xmm13, four registers per level, so up to 3 open brackets are possible.
// Current level: $value sum of the finished terms, $unit operator before the open term (+ or -),
// $slot the open term, $counter pending * or /, $work number being read, $item 1 = a number is waiting,
// $peta depth (open brackets), $index reading position.
byte Expr[128]: "(2+3)*(4-(1+1))-6/2"

Start{
    $pTemp: Expr
    $index: 0
    $value: 0
    $unit: 43
    $slot: 1
    $counter: 42
    $work: 0
    $item: 0
    $peta: 0

    ->Next
    $base: $pTemp[$index]
    compare($base < 48) goto_true NoDigit
    compare($base > 57) goto_true NoDigit
    $work *: 10
    $base -: 48
    $work +: $base
    $item: 1
    $index++
    goto Next

    ->NoDigit
    compare($item = 0) goto_true Dispatch
    ->ApplyNumber                        // term = term * number  or  term / number
    if ($counter = 42){ $slot *: $work } else { signed $slot /: $work }
    $work: 0
    $item: 0

    ->Dispatch
    $index++
    compare($base = 0) goto_true Finish
    compare($base = 42) goto_true Mul
    compare($base = 47) goto_true Div
    compare($base = 43) goto_true Plus
    compare($base = 45) goto_true Plus
    compare($base = 40) goto_true Open
    compare($base = 41) goto_true Close
    goto Next                            // blank or anything else: ignored

    ->Mul
    $counter: 42
    goto Next
    ->Div
    $counter: 47
    goto Next
    ->Plus                               // close the term, remember the new operator
    if ($unit = 43){ $value +: $slot } else { $value -: $slot }
    $unit: $base
    $slot: 1
    $counter: 42
    goto Next

    ->Open                               // push: shift the older levels up, store the current one in xmm2..5
    compare($peta >= 3) goto_true TooDeep
    $xmm13: $xmm9
    $xmm12: $xmm8
    $xmm11: $xmm7
    $xmm10: $xmm6
    $xmm9: $xmm5
    $xmm8: $xmm4
    $xmm7: $xmm3
    $xmm6: $xmm2
    $xmm2: $value
    $xmm3: $unit
    $xmm4: $slot
    $xmm5: $counter
    $peta++
    $value: 0
    $unit: 43
    $slot: 1
    $counter: 42
    goto Next

    ->Close                              // result of the bracket becomes a number of the outer level
    compare($peta = 0) goto_true TooDeep
    if ($unit = 43){ $value +: $slot } else { $value -: $slot }
    $work: $value
    $value: $xmm2
    $unit: $xmm3
    $slot: $xmm4
    $counter: $xmm5
    $xmm2: $xmm6
    $xmm3: $xmm7
    $xmm4: $xmm8
    $xmm5: $xmm9
    $xmm6: $xmm10
    $xmm7: $xmm11
    $xmm8: $xmm12
    $xmm9: $xmm13
    $peta--
    $item: 1
    $base: 32
    $index--                             // Dispatch counts the blank as one more character
    goto ApplyNumber

    ->Finish
    compare($peta != 0) goto_true TooDeep
    if ($unit = 43){ $value +: $slot } else { $value -: $slot }
    prepare $base: $value call Basic.PrintInt(admin, keep base, item)
    prepare $base: 10 call Basic.PrintChar(admin, keep base, item)
    goto Ende
    ->TooDeep
    prepare $pBase: "too many brackets or unbalanced\n" call Basic.Print(admin, keep base, item)
    ->Ende
}
```
Output: `7` (checked with the same expressions as above, with `((((1))))+1` and `(1+2` the program prints its error text).

The same idea solves most "nesting" tasks without a stack:

| Task | Without a stack |
|---|---|
| nested brackets, nested blocks | reduce the innermost one first, write the result back into the text, repeat (above) |
| operator precedence | one open term in registers (`$slot` with `$counter` = pending `*` or `/`), the sum in `$value` (flat evaluator above) |
| tree or list walk | follow the links with a pointer register in a `loop`; a "parent" link in the data instead of a return address |
| depth-first search | a queue or a table of "still to do" entries that you fill and empty in one `loop` (the table is data, not a call stack) |
| recursion with a depth of 1 or 2 | write the two levels out as two code blocks (`inline`, 6.6) |
| "remember where I was" | a state number in a register and a `compare`/`goto` table (a state machine) |

Use a table with a level counter only when none of these fits, and then keep it small and fixed (say 16 entries) and report overflow as an error of your own program.

**State across several methods.** A register that one methode reads before it sets it is an **input**, even when the value comes from a "state register" such as a cursor. Declare it like any parameter: `prepare $pSlot@Cursor` above the methode, and `prepare $slot` (short form, no code) in front of every call. If the methode also changes the register for the caller, the list says `focus slot` as well. Without the `prepare` line the compiler warns "read before the methode sets it, no prepare line" for every such methode. Checked with compiler 1.41:

```ibyt
import <Basic.ibyt>

byte Line[]: "   42 rest"

// SkipSpaces: the cursor comes in $slot (input) and leaves in $slot (output).
prepare $pSlot@Cursor
private methode SkipSpaces(_, focus slot, work){
    ->Again
    $work: $pSlot[0]
    if ($work = 32){
        $pSlot++
        goto Again
    }
}

Start{
    $pSlot: Line
    prepare $slot
    call SkipSpaces(_, focus slot, work)
    $work: $pSlot[0]
    prepare $base: $work call Basic.PrintChar(admin, keep base, item)
    prepare $base: 10 call Basic.PrintChar(admin, keep base, item)
}
```
Output: `4`. The compiler completes lists but never `focus` and never `prepare`: the result registers and the inputs are your part of the contract.

## 4. Containers, arrays, pointers

### 4.1 Declaration
Module level, before the methods. Module data lives in **containers**: a named group of fields of one width. A field without an initial value is 0. There are no single variables (`int32 Name: 0` is a compile error: "A single variable … does not exist any more").

```ibyt-frag
byte    Sw{ Flag: 1 }                        // container of 8-bit fields, Flag starts as 1
int16   Short{ Kurz }                        // 16 bits, 0
int32   Mid{ Counter: -1, Rest: 5 }          // several fields, negative initial value allowed
int64   Big{ Gross: 123456789012 }           // 64 bits
byte    Puffer[8192]                         // array without initial value (all 0)
int32   Tab[]: {5, 6, 7}                     // array with initial values, size taken from the list
float32 Fv[]: {2.5, 4.0}                     // float array (section 12)
byte    Gruss[]: "Hallo"                     // string = byte array with 0 at the end
const byte Titel[]: "Text"                   // constant (read only), do not forget "[]"
private int64 Intern{ Nur: 0 }               // visible only in its own module ("public" is the default in practice: write it out)
```
- Fields are used as `Container.Field` (`Mid.Counter: 5`, `$work: Big.Gross`). One-dimensional arrays; there are no multi-dimensional arrays. There are no `float32` containers: keep float bits in an `int32` field (section 12).
- **`int32` is a width, not a sign.** `int16`, `int32`, `byte` say how many bits a field has; whether the value is read with or without sign is decided at every use (section 5). Unsigned is the default on purpose: ibyt follows assembler (`movzx` is the plain load, `movsx` is `signed`), not C.
- **Warning (reading with sign):** A plain load of an `int32` container field or `int32` array element is **zero-extended** (32 bits, upper half 0), on purpose and without a speed cost. A stored -90 comes back as `4294967206`, without a message. The same holds for `int16` and `byte`. Write `signed` in front to load with the sign (movsx/movsxd): `$work: signed Mid.Counter`, `$work: signed Tab[$index]`, `$work: signed Tab[0]` (checked: -90, -5, -7 stay negative). For an `int32 $pTemp[i]` element first into a register, then extend: `$work <<: 32` and `signed $work >>: 32`. Alternative: bias the tables (0/1/2 instead of -1/0/1).
- **Warning (index errors):** A register or variable index is **not checked at run time**. A negative or too large index (often an unset variable that shows up as 0xFFFFFFxx) silently reads and writes foreign memory. A fixed index (number, define, enum field) behind the end is a compile error. On Linux switch on `ibyt_bounds` (section 2): after a crash the last lines of `Debug/Bound.txt` name line, array and index. In bare-metal programs the error ends as a page fault (visible with `ibyt_trap`, section 16). Limit an index yourself before the access.
- **Start values are checked** (error Value_TooBig, the hint shows the whole list): byte 0..255 (with a minus sign -128), int16 0..65535, int32 0..4294967295, int64 -9223372036854775808..18446744073709551615, float32 up to about 3.4028235e38, float64 up to about 1.7976931348623157e308. Decimal, hex (`0xA6`), binary (`0b101`) and underscores (`1_000`, `0xFF_FF`) are read and checked, for single values, array lists (`{1, 300}`) and container fields; text is not checked; a float that is too small (`1e-50`) is no error. Container fields may start with hex values (`byte C8{ b: 0xA6 }`).
- Containers are **global to the module** (data section). There are no stack variables and no containers inside a method – the message for that is "Variables cannot be declared inside a methode".
- Access from other modules: `Module.Container.Field`, `Module.Array[i]`. In asm the field is `[rel Module_Container+offset]`. A field may be an array index: `Tab[Mid.Rest]`.
- Public data of the library works the same way: `Args.argsPub64.Count`, `Timer.timerPub64.Result`, `Net.netPub64.Timeout` (module name + `Pub8/16/32/64` + field).

### 4.2 Assignment and arithmetic
```ibyt
import <Basic.ibyt>

int64 Acc{ Sum: 0 }
int32 Tab[]: {5, 6, 7}

Start{
    Acc.Sum: 10                 // field = number
    $work: Acc.Sum              // register = field
    $work +: 5                  // += ; also: -:  *:  /:  %:
    Acc.Sum: $work              // field = register
    Acc.Sum++                   // ++ and -- on fields
    $work: Acc.Sum * 2          // expression with ONE operator (field/register/number)
    $work +: 1
    $index: 2
    _: Tab[$index]              // read an array element into a register
    $work +: _
    prepare $base: $work call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```
Output: `40` (Sum 16 → 16*2+1 = 33, plus Tab[2]=7).

Rules:
- An expression to the right of `:` has **one** operator (`$work: Summe * 2`, `$base: Pos.RowX + Pos.OffX`); do longer calculations in steps with `+:` `*:` …. The operators are `+ - * / << >>` and, since compiler 1.3, `& | ^` (`$work: $index & 3`; the compiler writes it as `$work: $index` followed by `$work &: 3`, so the result is always in the first register).
- **Fixed on 10 November 2026 (BUG-003, BUG-004):** If the target register stands to the right of a minus or a multiplication (`$work: 0 - $work`, `$base: 3 * $base`), the compiler now computes correctly (`neg` + `add`, right value saved in rcx beforehand; also with pointer spelling `$pWork: 100 - $work`). Older compiler builds computed with the overwritten target and gave 0 or a wrong value **without a message**; there, use `$work *: -1` or another target register.
- **Fixed on 10 November 2026 (BUG-001 and follow-ups):** Numbers above 0x7FFFFFFF (also as a `define`) in `compare`, `+:`, `-:`, `*:`, `$reg: a + number`, `$reg: a - number` and `Variable: number` (int64) are loaded by the compiler via r11/rcx. Pointer positions with a width word work too (`int64 $pTemp[1] +: 0x80000000`, also with `$pTemp[$index]` and `-:`, the number goes through r11; checked 21 Nov 2026).
- Operators: `:` `+:` `-:` `*:` `/:` `%:` `++` `--`.
- **Range check (since 1.33):** a fixed number that does not fit the target width is a compile error (Value_TooBig) for `:`, `+:`, `-:`, `&:`, `|:`, `^:` on container fields, arrays **and pointer positions**: byte 0..255, int16 0..65535, int32 0..4294967295, with a minus sign half of that. A pointer register without a width word counts as byte: `$pTemp[1]: 300` is an error, `int16 $pTemp[1]: 300` is fine. Shifts and `++`/`--` have no value and are not checked. Before 1.33 such numbers were cut off without a message.
- **Shift amount:** `<<` and `>>` (also `<<:` and `>>:`) take the amount from a number, a define, a register, a container field, an enum field or an array element: `$work: $index << $counter`, `$work <<: Mid.Sh`, `$work: $index << Bits.Slow`, `$work: $index << Tab[1]` (checked). A variable amount goes through rcx (`shl reg, cl`) and counts modulo 64; only a fixed number that is too large is an error (Shift_TooFar).
- **Operands:** a container field may be the left operand of an expression; an enum field (`$work: $index + Bits.Slow`) and `_` (rax, `$work: $index + _`) may be the right operand. Arrays stay forbidden in arithmetic.
- **Bit operators and shifts as operators (`&: |: ^: ~~ <<: >>:`) work only on registers**, not on container fields or arrays. For a field: load, compute, write back. The expression form with a register target works with a field as an operand (`$counter: Acc.Summe | 5`).
- **Arrays must not appear directly in arithmetic or conditions**: load into a register first (`_: Tab[$index]`). `Arr[i]++` also does not exist on ordinary arrays (exception: access through a pointer with a width word, 4.4).
- The index of an array may be a number, a `define`, an enum field (`Type.Field`), a register, `_` or a container field (`Tab[Mid.Rest]`).
- Writing into an array: the value is a number, define, enum or register – **not a container field** for bitpack arrays; load `_: Cont.Field` first, then `Arr[i]: _`.
- **Warning:** If an initial value does not fit the type (`byte W: 300`), the compiler reports an error. At **run time** the value is truncated without a message: `$work: 300`, `W: $work` stores 44 in a byte.

### 4.3 Bit fields: `bit1`, `bit2`, `bit4`, `bit12`, `bit24`
Arrays only. Several elements share one byte (`bit1` 8 per byte, `bit4` 2 per byte); `bit12` and `bit24` have odd widths. No initial values, unsigned only. For 8/16/32 bits use `byte`/`int16`/`int32`.

```ibyt
import <Basic.ibyt>

bit1 Sieb[1000]                 // 125 bytes
bit4 Nib[10]                    // 5 bytes
bit24 Farbe[64]                 // RGB24, 192 bytes
enum Fl{ Core, Mmu, Fpu }       // enum as index: readable bit names
bit1 Cpu[16]

Start{
    Sieb[7]: 1
    Nib[3]: 9
    Farbe[2]: 0xFF8000
    Cpu[Fl.Mmu]: 1
    $index: 3
    $work: Nib[$index]
    prepare $base: $work call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
    $index: 2
    $work: Farbe[$index]
    prepare $base: $work call Basic.PrintHex(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
    $work: Cpu[Fl.Mmu]                                  // read the bit into a register, then test it
    if ($work != 0){ prepare $base: 77 call Basic.PrintChar(keep base, item, admin) }
    $work: Cpu[Fl.Fpu]
    if ($work != 0){ prepare $base: 70 call Basic.PrintChar(keep base, item, admin) }
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```
Output: `9`, `0xFF8000`, `M`.

- **Caution:** A number that does not fit the field width (`bit12` element `4096`) is a compiler error. If the value comes from a register it is silently truncated to the field width.
- **Warning:** Writing is read-modify-write and **not atomic**. Protect it yourself on several cores. Exception: `bit24` writes a whole element.
- **Known problem in 1.40:** a `bit1` element standing directly in a condition (`if (Cpu[5]){ … }`, result in the carry) worked in 1.34 but is rejected by 1.40 with "The left operand in a condition must be a register". Read the element into a register first, as in the example (compiler list). `compare (F[1] = 1)` was always an error. Flag containers (`if (Opt.safe)`, section 8) are not affected.

### 4.4 Pointers and width
A pointer register reads and writes **bytes** unless told otherwise. If an element should be wider, a **width word** (`int16`, `int32`, `int64`) stands directly in front of the pointer register – and applies to that one statement only.

```ibyt
import <Basic.ibyt>

int32 Tab[8]

Start{
    $pTemp: Tab
    int32 $pTemp[2]: 70000          // writes 4 bytes at element 2 (address + 2*4)
    $counter: 5
    int32 $pTemp[3]: $counter
    $work: int32 $pTemp[2]          // read: the width word stands on the value side
    prepare $base: $work call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
    int32 $pTemp++                  // pointer one element (4 bytes) further
    int32 $pTemp +: 1               // one more
    $work: int32 $pTemp[1]          // = Tab[3]
    prepare $base: $work call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
    int32 $pTemp[0]++               // arithmetic in memory (inc dword)
    int32 $pTemp[0] +: 7
}
```
Output: `70000`, `5`.

- Pointer steps `++ -- +: -:` advance in elements (`int32 $pTemp +: 3` = +12 bytes).
- A pointer is a register (or an `int64` container field) that holds an address. **Park it with `Cur.Ptr: $temp` and get it back with `$temp: Cur.Ptr` (no `p`); `$pTemp: Cur.Ptr` would give the address of the field itself** (3.2).
- **Caution:** A width word in a statement where it has no effect (`int32 $pBase: Feld`) is an error. `int32 $counter: 5` reports "Variables cannot be declared inside a methode" – this word applies only in front of pointer registers and in front of lanes (section 11).

## 5. Signedness (`signed`)

Signedness is an **interpretation**, not a type. Registers hold two's complement. The default is unsigned.

**`signed` is written at the place of use and never persists.** Every load, every `compare`, every division and every right shift repeats it. Nothing remembers that `$work` once held a negative number.

| What you write | What the CPU does | Result without `signed` |
|---|---|---|
| `$work: Short.Kurz` (`int16` holds -5) | `movzx` | 65531 |
| `compare($work < 0)` | `jb` (unsigned) | never true |
| `$work /: 7` with -15 in `$work` | `div` | huge positive number |
| `$work >>: 1` with -15 | `shr` | huge positive number |


| Wish | Notation |
|---|---|
| negative number | `$work: -45`, `Var +: -3` |
| narrow field, sign-correct in a calculation | `$work: 0 + signed Short.Kurz` (movsx), `$work +: signed Short.Kurz` |
| sign-correct comparison | `compare(signed $work < 0) goto_true Minus` |
| sign-correct division / remainder | `signed $work /: 7` (idiv) |
| right shift with sign | `$work: signed $work >> 2`, `signed $work >>: 1` (sar) |
| load a narrow field or array element with its sign | `$work: signed Mid.Counter`, `$work: signed Tab[$index]` (movsx/movsxd) |
| signed division in an expression | `$temp: signed $work / 2` (signed in front of the **operand**; `signed $temp: $work / 2` stays unsigned) |

- `signed` stands **in front of the operand**, never in front of a number (`signed 5` is a lexer error; write `-5`).
- A negative literal on the right or left automatically makes the calculation signed, also in a condition (`compare($work < -1)` is sign-correct; checked 22 Nov 2026).
- **Warning:** Since 1.33 `signed` also works on a plain load: `$work: signed Short.Kurz` gives -5 (checked with compiler 1.33; older compilers gave 65531, there write `$work: 0 + signed Short.Kurz`, which still works). Without `signed` a load stays zero-extended on purpose. Signed division and remainder (`signed $work /: 7`, `signed $work %: 7`, also with a register, a container field or a negative divisor) use `idiv` (checked: -7/2 = -3, -7%2 = -1, -9/3 = -3, -10%3 = -1, -10/-3 = 3); without `signed` it is unsigned `div`.
- **Warning:** `compare`, `if` and `loop` are **unsigned** (`jb`/`ja`). `compare($work < 0)` is never true. With `signed` in front of the register or a negative literal on the right, the comparison is sign-correct.
- `Basic.PrintInt` prints the register as a **signed 64-bit number** (-15 in the register becomes `-15`). A number from a narrow field is only negative if it was sign-extended to 64 bits beforehand (`0 + signed Short.Kurz`); otherwise it prints e.g. 65531.

```ibyt
import <Basic.ibyt>

int16 Val{ Neg: -5 }

Start{
    $work: 0 + signed Val.Neg      // -5, sign-correct
    $work *: 3                     // -15
    compare(signed $work < 0) goto_true Minus
    prepare $base: 80 call Basic.PrintChar(keep base, item, admin)      // 'P' (positive) - not reached here
    goto Ende
    ->Minus->
    prepare $base: 45 call Basic.PrintChar(keep base, item, admin)      // '-'
    $work *: -1                                                         // absolute value
    prepare $base: $work call Basic.PrintInt(keep base, item, admin)
    ->Ende->
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```
Output: `-15`.

## 6. Methods, register lists and `prepare`

### 6.1 Structure
```ibyt
import <Basic.ibyt>

// Add: $base + $temp -> $base. Carry = result fits in 32 bits.
prepare $base@A, $temp@B
private methode Add(_, focus base, keep temp){
    $base +: $temp
    _: $base
    compare(_ > 0xFFFFFFFF) goto_true Zugross
    set_carry
    return
    ->Zugross->
    unset_carry
}

Start{
    prepare $base: 30, $temp: 12
    call Add(_, focus base, keep temp)
    goto_flag not_carry Fehler
    prepare $base call Basic.PrintInt(keep base, item, admin)
    ->Fehler->
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```
Output: `42`.

- `public methode Name(list){ … }` / `private methode …`. `Start{}` has no list.
- A method with **no** registers has `(_)`; an empty `()` is invalid (only for library asm methods that have no list at all, nothing follows the name at the call, see `library/*.md`).
- `return` leaves the method; so does the end of the body. `set_carry` / `unset_carry` set the success flag (**carry = success / true / found**, everywhere in the library).
- Methods in the own module are called without a prefix, others with `Module.Method`.
- A method must not import itself; library modules import no other modules, the main program imports everything needed.

### 6.2 The register list
The list in the declaration says **what the method does with which register**. Names only, without `$` (`base temp work index counter slot value unit xmm2 … _`); never `rcx r11 rdx`. The registers `item admin peta` are ordinary list entries.

| Entry | Meaning |
|---|---|
| `base` | register is **modified** (or used as input and undefined afterwards); do not read it after the call |
| `keep base` | register has **the same value** on exit as on entry |
| `focus counter` | register is the method's **output** (or changed on purpose): it may be read after the call |
| `base@Text` | label: what the register holds on entry (hint only, removed before the lexer) |
| not mentioned | register is not touched – changing it anyway produces a message (`ibyt_regcheck`). The caller may keep a value in it across the call |

- **Contract (compile error since 1.1):** a register marked `keep` that the method changes, or a register that the caller reads after a call that changed it (not `keep`, not `focus`), stops the build with "A register contract is broken" (details in `Debug/Warnings.txt`). Fix the declaration or the caller; `ibyt_reglist_free` turns these errors into warnings (legacy code only).
- The list is **mandatory** and the number of entries at the `call` must match the declaration ("the declaration is the boss"). Order does not matter; the registers are compared.
- If a method calls another one it **inherits** its registers: whatever `SetPoint` modifies must also appear in the calling method's list.
- `call X(=)` is the silent form: the declaration applies without repeating the list. It is **optional**: you can always write the list out, and you can mix both forms. Naming the registers (wide or narrow) is the author's decision; the compiler checks the contract and, with `ibyt_regcheck`, suggests lists.
- A list containing only `_` counts as one entry; the call then also writes `(_)`.
- **`focus` is the method's output, not a way to keep your value.** `focus work` says: the method writes `work` on purpose and the caller reads the result. If the caller needs its **own** earlier value of that register, `focus` does not bring it back; park the value in a container field before the call, or use a register the method does not touch (19.5). `keep work` is only possible if the method really leaves the register as it was.
- **Tip:** List the registers the method really uses. A listed register that the body never touches is reported by `ibyt_regcheck` (finding D).
- **Tip:** Write the list by feel first and compile with `ibyt_regcheck`. The compiler names the registers: the error box shows `Statement: Module.Method`, then for each finding the register names (used but missing in the list; `keep` but changed; `focus` but never written; listed but not used) and as Hint the list to use, for example `Used, but missing in the list: work, value. Listed, but not used (too many): base, counter.` with `Use this list: (work, focus index, value)`. If a **call** does not match the declaration, the box shows both lists and says what differs: `Declaration: (focus index, keep base, work). This call: (base, counter).` with `Missing in the call: focus index, work  Not in the declaration: counter  keep/focus differs: keep base`.

### 6.3 `prepare`: passing parameters
A method can specify **before** its declaration into which registers its parameters must go (up to **6** entries, possibly spread over several lines):

```ibyt
import <Basic.ibyt>

prepare $base@Number, $temp@Factor
private methode Mul(_, focus base, keep temp){
    $base *: $temp
}

prepare r11, $temp@Number          // r11 = hidden register (useful for asm only)
private asm methode Add3(focus base, keep temp, keep work){
    mov r14, r11
    add r14, r15
    add r14, rbx
    ret
}

Start{
    prepare $base: 6, $temp: 7              // assignment + hand-over in one
    call Mul(_, focus base, keep temp)
    prepare $base call Basic.PrintInt(keep base, item, admin)     // same register: no code, the line must still be there
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)

    prepare $work: 5, $temp: 7                // r11 = rbx (declaration order: r11, temp)
    call Add3(focus base, keep temp, keep work)
    prepare $base call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)

    prepare "Hallo\n", 6                       // text + number straight into the target registers
    call Basic.Put(_, item, admin)
}
```
Output: `42`, `17`, `Hallo`.

Call forms (directly before `call` or `inline`):

| Call | Meaning |
|---|---|
| `prepare $base` | contents of `$base` into the declared register (same register: no code) |
| `prepare 10`, `"Text"`, `Variable`, `define`, `Enum.Field` | load a value |
| `prepare $base: 10` | first `$base: 10`, then hand over (anything a normal assignment can do, also `$base: $a + 1`) |
| `prepare $work: 5, $temp: 7` | several values; order = order of the declaration |

- **With `change_to` (6.7)** the `prepare` names the **new** registers: `call X(_, keep base change_to index)` needs `prepare $index`.
- **`prepare` with a pointer position (since 1.38):** `prepare $pTemp[2] call X` hands over the **value** at that place (before 1.38 it silently passed the pointer register, the index was ignored). Without a width word the value is a byte, like an assignment; with one: `prepare int32 $pTemp[2] call X` (`byte`, `int16`, `int32`, `int64`). `prepare $pTemp` without `[i]` still hands over the pointer. Old code that relied on `prepare $pReg[0]` as an address changes its behaviour (trap 26).
- **`prepare` with a text define (since 1.38):** `prepare VERSION_TEXT call Basic.Print(…)` loads the address of the text, like a string literal. A text define in a calculation or as `prepare $base: TEXTDEFINE` stays an error.
- **Warning (`prepare` is an assignment, `keep` does not protect you):** `prepare $base: X` first runs `$base: X`, then hands the register over. `$base` holds X after the call. `keep base` in the call list protects the register from the *called* method only, not from your own `prepare` before the call. The caller owns the value. Typical case: print a separator, then the number you wanted to print.

```ibyt
import <Basic.ibyt>

Start{
    $counter: 65
    prepare $base: $counter call Basic.PrintChar(keep base, item, admin)
    prepare $base: 32 call Basic.PrintChar(keep base, item, admin)
    prepare $base call Basic.PrintInt(keep base, item, admin)          // WRONG: $base holds 32, prints 32
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```
Output: `A 32` (not `A 65`), without a message. The short form `prepare $base` (no value) means "the value that is in `$base` now"; here that is the 32 from the line above. Write the value again:

```ibyt-frag
    prepare $base: $counter call Basic.PrintInt(keep base, item, admin)    // prints 65
```
Checked with compiler 1.34: output `A 65`.
- **How `prepare` works (explains the order rule below):** the entries run one after another, in the order of the declaration, as ordinary assignments `register: value`. Other statements between the `prepare` line and the call are accepted (checked), but keep them together so a reader sees what is handed over.
- **Warning:** If the method has a `prepare` declaration, a `prepare` **must** stand before the call. If it is missing, the compiler stops ("declares a prepare list, but no prepare stands in front of the call"). The same applies to too many/too few values, or a `prepare` before a method without a list.
- **Warning (order):** Arguments run one after another. A later one must not use a register that an earlier one has already filled: `prepare $base: 1, $temp: 2` with declaration `$temp, $base` is an error. Correct: `prepare $temp: 1, $base: 2`. A swap (`prepare $base, $temp` with declaration `$temp, $base`) is also an error.
- **Statements in front of `prepare`, and mixed values (checked with 1.45; the showcase, section 5, shows it too):** `prepare` is an assignment list, so calculate first and hand over afterwards. Normal statements may stand in front of it, on their own lines or on the same line, and one `prepare` line may mix a text, a number and a labelled register; the values go to the declared registers in the order of the declaration, and a value that is already in its register costs no code. `++` and other calculations do **not** go inside the `prepare` (`prepare $counter++` is an error): write them before it.

```ibyt
import <Basic.ibyt>

// Show - print a text, a width and a number
prepare $pTemp@Text, $work@Width, $counter@Number
private methode Show(_, base, keep temp, keep work, keep counter, item, admin){
    prepare $base: $temp
    call Basic.Print(keep base, item, admin)
    prepare $base: $work
    call Basic.PrintInt(keep base, item, admin)
    prepare $base: 32
    call Basic.PrintChar(keep base, item, admin)
    prepare $base: $counter
    call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10
    call Basic.PrintChar(keep base, item, admin)
}

Start{
    $counter@Result: 41
    $counter++                                         // calculate first, prepare afterwards
    prepare "Meine Welt ", 10, @Result                 // text, number, labelled register
    call Show(_, base, keep temp, keep work, keep counter, item, admin)

    $base: 7 prepare $base call Basic.PrintInt(keep base, item, admin)   // statement and prepare on one line
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```
Output: `Meine Welt 10 42`, `7`.
- **Tip:** `prepare $base: 10 call Basic.PrintChar(keep base)` on one line is the normal case; the two-line form (`prepare …` on its own line, `call …` on the next) means the same.
- **Tip:** Text with length → `Basic.Put` (16 bytes of code, no search for the 0); 0-terminated text → `prepare $pBase: "…" call Basic.Print(keep base)`.

### 6.4 Register labels (`name@Label`)
Labels are **notes** on the register: `$base@Pos: Cur`, `base@Text` in lists. The compiler removes them before the lexer (the assembler is identical with and without labels). Labels are **free** (since compiler 1.32): you choose the names and the places, the compiler does not check them and there is no warning for a missing or a different label. A label may also stand alone (`@Count`, `@Count++`, section below). What the compiler still checks, because these are real mistakes and not style:
- **`prepare` declaration:** a register declared as input that the method never reads, a wrong number of entries, a `prepare` missing at the call.
- **Input:** a register that is read before the method sets it, but there is no `prepare` line for it in front of the method.
- **Stale:** a register that a `call` has changed is read again without being loaded.
`ibyt_label_free` in `Main.ibyt` switches these label-related checks off as well.
- Loading from a container field names the register after the field; for numbers and expressions write the name you like: `$counter@Op: 34`. Nothing forces you to.
- **Aliases (since compiler 1.3):** a label declared once on a register can stand alone: `@Name` means `$register@Name` everywhere in the same method. Declare it with the known spelling `$base@Left`, best in the `prepare` line in front of the method header (that line belongs to the method below it) or at the first use. A name belongs to exactly one register inside a method (otherwise an error), but one register may carry several names one after the other. Library modules (path `library/`) are not changed. Labels in the `prepare` line in front of a method declaration are meant to name every parameter; the compiler does not enforce that yet.
- **A label is a name, not a variable.** `@Total` always means the register that carries the name. It does not remember the value: after a `call` that changes the register (not `keep`), `if (@Total < 3)` is as wrong as `if ($work < 3)` and the compiler stops with "A register contract is broken" (details in `Debug/Warnings.txt`: `$work after call Name`). After you load the register again (`$work@Total: 5` or `@Total: 5`) the name may be used as before. A state that must live through many calls (a flag, a total) belongs in a container field (19.5).
- **Result label:** the result register can carry a label as well: `_@Length` in a register list and in an assignment. It is only a note and is removed like the others (`@Length` alone is not an alias for `_`). Write `_@Length`; `$_@Length` does not exist (error "register name cannot be used", checked).

```ibyt
import <Basic.ibyt>

int32 Cur{ X: 5, Y: 7 }

prepare $base@Left, $temp@Right
private methode Mid(_, focus base, keep temp){
    @Left +: @Right
    @Left /: 2
}

Start{
    $work@Sum: Cur.X
    @Sum +: Cur.Y
    prepare $base: @Sum, $temp: 4
    call Mid(_, focus base, keep temp)
    prepare $base call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```
Output: `8` ($work@Sum is 12, then 12 + 4 = 16, half of it 8).

```ibyt
import <Basic.ibyt>

byte Puffer[24]

Start{
    prepare $pBase: Puffer, $value: -45
    call Basic.ItoA(_@Length, keep base, keep value, item, admin)
    $work@Len: _@Length
    prepare $base: $work call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```
Output: `3`.
- Complex code with many registers is where labels pay off most: name the register where it matters, so the next reader sees what it holds.

### 6.5 `asm methode`
Body in assembler (nasm syntax). The method's label is `Module_Name`, container fields are `[rel Module_Container+offset]` (the first field has offset 0, then the field widths add up), local labels start with a dot.

```ibyt
import <Basic.ibyt>

int64 Cnt{ Count: 0 }

// Times3: $base * 3 -> $base (asm only)
public asm methode Times3(focus base){
    lea r14, [r14+r14*2]
    ret
}

// Bump: increments the container field Count
asm methode Bump(_){
    inc qword [rel Main_Cnt]
    ret
}

Start{
    $base: 14
    call Times3(focus base)
    call Bump(_)
    call Bump(_)
    prepare $base call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
    $base: Cnt.Count
    prepare $base call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```
Output: `42`, `2`.

- The body must end with `ret` (except `noreturn asm methode`, which never returns, e.g. exit routines).
- The compiler sets the method's label `Module_Name:` itself. Do not write it again at the top of the body.
- asm lines are passed on unchanged, `ibyt_regcheck` does not read them (also not `keep`). The programmer writes the register list; an asm-only method may show false C/D hints.
- **Warning:** The register list of an asm method is **not** checked against the body – it must be correct, otherwise the caller computes with wrong assumptions. Write `keep` only if the body really preserves the register (`push`/`pop`).
- **Warning:** Dead-code removal sees only `call Name` and `jmp Module_Name` in asm bodies; containers or methods used only in asm can be removed as "unused" (workaround: a reference in ibyt code, or `ibyt_deadcode`).
- Body at most 20000 characters.
- `syscall` destroys `rax`, `rcx`, `r11`.
- **Warning:** `cmp r64, imm` with constants from 0x80000000 to 0xFFFFFFFF written in asm is **your** assembler, not ibyt's: nasm sign-extends imm32. In ibyt code, `compare($base = 0xFFFFFFFF)` was BUG-001 (fixed on 10 November 2026, compiler list Ibyt-120c); in older builds load the value into a register first and compare registers.

### 6.6 `inline` and `codeblock`
A `codeblock Name(list){ … end }` is inserted at the call site with `inline Name(list)` (no `call`, no return). `end` jumps to the end of the block, `return` leaves the host method. Useful for tiny routines in hot loops (library: `Basic.HashString_Inline`).

**Since 1.37 every method can be inserted with `inline`,** not only a code block: `inline Name(list)` puts the body of an ordinary method (also an asm method or a library method) in at that place, with the same list rules as `call`. A `return` in the inserted method jumps to the end of the inserted copy (in a code block `return` still leaves the host method). A method cannot insert itself (error, with a hint); the nesting depth is at most 32. A method that is only used with `inline` (never with `call`, never from asm) is not generated on its own, so the program gets smaller.

Since 1.36 a code block is treated **exactly like a method**:

| Check | Code block |
|---|---|
| The list at `inline` is compared with the declaration (missing, extra, `keep`/`focus` differs) | yes, like `call` |
| The body is checked against the block's own list (used, but missing in the list; `keep` but changed; …) | yes |
| A block that uses registers needs a list | yes (error with `Use this list: (…)`) |
| `inline Name(=)`: the declaration counts, no comparison | yes |
| `prepare` in front of `inline` when the block declares one | yes |

```ibyt
import <Basic.ibyt>

codeblock Dbl(focus work){
    $work *: 2
    end
}

Start{
    $work: 21
    inline Dbl(focus work)
    prepare $base: $work call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```
Output: `42`. (Checked with compiler 1.36.)

Inline of an ordinary method, also together with `change_to`:

```ibyt
import <Basic.ibyt>

prepare $base@Number
private methode Twice(_, focus base){
    $base *: 2
}

prepare $base@Number
private methode Quad(_, focus base){
    prepare $base
    inline Twice(_, focus base)
    prepare $base
    inline Twice(_, focus base)
}

Start{
    prepare $base: 5
    call Quad(_, focus base)
    prepare $base call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
    prepare $index: 4
    inline Twice(_, focus base change_to index)
    prepare $index call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```
Output: `20`, `8`. (Checked with compiler 1.40. The `prepare` line in front of every `inline` is needed because `Twice` declares one.)

- **`focus` or plain?** `Dbl` changes `work`, and the caller reads it afterwards, so the entry is `focus work`. The compiler's suggestion for a list-less block is only the names it found (`Use this list: (work)`); a register that the caller reads after the block must become `focus`, otherwise the contract error "A register contract is broken" follows.
- **Mismatch (1.41):** `inline Dbl(work)` for the declaration above compiles; the compiler takes the declaration `(focus work)` and prints the note `Main, line N: call Dbl(focus work)` (also in `Debug/Inferred.txt`). The source line is changed to `inline Dbl(focus work)` unless `ibyt_no_fix` is set. Before 1.41 this was an error.
- **No list:** `codeblock Dbl{ $work *: 2 end }` (the pre-1.36 form) is now an error: `The register list does not match what the methode does. The methode has no register list, but it uses: work.` with `Use this list: (work)`. Write the list at the declaration and at every `inline`, or write `inline Dbl(=)` at the call.
- Asm code blocks without a list (such as `Basic.HashString_Inline`) are still allowed, like asm methods: there is nothing to compare.
- `change_to` works in `call` and, since 1.37, also in `inline`: `inline Name(_, focus base change_to index)` (6.7).

### 6.7 `change_to`: the method works in the registers you choose (since 1.36)
A method has fixed registers. If your value already sits in another register, you used to copy it in and copy the result out. With `change_to` you say in the **call** which of your registers the method should use instead:

```ibyt-frag
call Name(_, keep base change_to index, focus counter change_to slot)
```
Behind a register of the method's list stands `change_to` and your register. The compiler makes a **copy of the method** with the registers exchanged (in the module of the method, named `Name__b_i__c_s`) and calls the copy. The original stays untouched for every other call. Stages can then pass a value on in a register without any `mov` in between (a *register line*):

```ibyt
import <Basic.ibyt>

prepare $base
private methode Triple(_, keep base, focus counter){
    $counter: $base
    $counter <<: 1             // counter = base * 3
    $counter +: $base
}

prepare $base
private methode Add7(_, keep base, focus counter){
    $counter: $base
    $counter +: 7
}

prepare $base
private methode Fold(_, keep base, focus counter){
    $counter: $base
    $counter >>: 3
    $counter ^: $base
}

Start{
    $base: 100
    prepare $base
    call Triple(_, keep base, focus counter change_to index)
    prepare $index
    call Add7(_, keep base change_to index, focus counter change_to slot)
    prepare $slot
    call Fold(_, keep base change_to slot, focus counter change_to work)
    prepare $base: $work call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```
Output: `277` (the classic version needs `$base: $counter` after each stage; here the line is `base → index → slot → work`, and the compiler prints `change_to: instance Triple__c_i`, `Add7__b_i__c_s`, `Fold__b_s__c_w`). Checked with compiler 1.36.

Library methods can be moved, too, which is where it helps most:

```ibyt
import <Basic.ibyt>

Start{
    $work: 12345
    prepare $work
    call Basic.PrintInt(keep base change_to work, item, admin)   // the number is already in work
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```
Output: `12345` (copy `PrintInt__b_w`). Swapping works: `call Sub(_, focus work change_to value, keep value change_to work)` makes the method compute with the two registers exchanged.

Rules:
- **`prepare` uses the new names.** After `keep base change_to index` the value must be in `$index`: write `prepare $index` (or `prepare $index: 5`). The short form `prepare $index` says that the value is already there.
- Only registers of the method's list can be named; the form is always `register change_to register`. Two registers of the method must not end up in the same register (a swap is fine, a rotation `base → slot`, `counter → base` is fine).
- Different mappings give different copies, equal mappings **share** one copy. Inner calls of the method are mapped along (copies of them with the same mapping). The name of a copy is limited to 31 characters.
- Works for ibyt **and** asm methods (all widths `r14`, `r14d`, `r14w`, `r14b` are renamed), in the library and in your own modules.
- Nothing is hidden: the compiler prints one line `change_to: instance Name__…` per copy, and `Debug/ChangeTo.txt` shows the changed text of every file. Files on disk are never changed. A program without `change_to` produces the same assembler as before.
- **Closing the line in a loop:** if the last stage writes into the register the first stage reads (`focus counter change_to base`), the loop body has no copies at all. Measured on the build machine with three tiny stages and 500 million rounds: 1.47 s classic, 0.69 s with `change_to`. With larger stages the share of the copies, and so the gain, is smaller; measure before you rely on it.

Errors (all show the statement line; the box shows `Line: 0` in 1.36):

| Message (excerpt) | Cause | Remedy |
|---|---|---|
| Two registers of the method would end up in the same register after change_to. | two registers get the same target (e.g. `work change_to counter` while the method also uses `counter`) | name a target the method does not use, or move both |
| The method uses this register without naming it (syscall, rep, call, …): it cannot be moved from or to it. | asm method uses a register in a hidden way; `Statement` shows the word that causes it | choose other registers or another method |
| change_to needs this form: register change_to register. | `keep base change_to,` or similar | write both registers |
| A register in change_to is not in the list of the method. | named register is not in the method's header | name only registers of the list |

Limits: an inner `inline` line inside a method that was moved with `change_to` is not renamed (write `call` there); asm methods that call other methods with `call` without a list cannot be moved; an inner call written `(=)` inside a moved method is an error.

### 6.8 `element`: chains of library elements (since 1.38)
A line `element "Hi" | Console.Print | String.GetLength | Console.PrintInt` is a **chain**. The compiler wires the registers itself and rewrites the line into ordinary `prepare` and `call` statements on the same line (the line numbers stay; the result is visible in `MyProgram.asm`). Nothing is hidden: a chain is a shorter way to write what you would write by hand.

```ibyt
import <Console.ele>
import <String.ele>
import <Number.ele>

Start{
    element "Hello world\n" | Console.Print | String.GetLength | Console.PrintInt
    element 10 | Console.PrintChar
    element 7 | Number.Mul 3 | Console.PrintInt
    element 10 | Console.PrintChar
}
```
Output: `Hello world`, `12`, `21`. (Checked with compiler 1.40.)

- **Source of a chain:** a text in quotes, a number, a define, or nothing. Every link has an input kind and an output kind: `text` (a pointer in `$base`) or `number` (in `$counter`). A link without a result passes the value on unchanged. An argument stands behind the element name (`Number.Add 5`), at most two.
- **Element modules** are `.ele` files in `library/`: `Console.ele` (`Print`, `PrintInt`, `PrintChar`), `String.ele`, `Number.ele` (`Add`, `Sub`, `Mul`, `Min`, `Max`), `Array.ele`, `ConsoleGfx.ele`, `Ball.ele`. `import <Console.ele>` is replaced by the `needs` lines of the file, so the library module comes along (`Console.ele` imports `Basic.ibyt`): **do not import the same module a second time**, that is the error "importing the same module twice".
- **A line in a `.ele` file:** `element Name: kind > kind | Module.Method(list, {CT} behind keep base)`; `{CT}` marks the place for `change_to counter`, so a link that takes its value from `$counter` needs no `mov`.
- **Errors** (with hint): `Element_Source`, `Element_Syntax`, `Element_Unknown`, `Element_Kind`, `Element_File`, `Element_Args`.
- **Open point (1.40):** two `Number` links in one chain inside a method that has a register list (`element 7 | Number.Add 5 | Number.Mul 3 | Console.PrintInt`) give a warning "register read before the methode sets it" for `$index`, although the program is correct (output 36). Compiler list.
- Details: Ibyt-182 (German).

## 7. Control flow

`loop`, `if`/`else` and the `goto` family are three views of one thing, the jump, and the programmer moves between them freely. There is no preferred form: the compiler turns each into the same kind of code (every statement 1:1), so the choice is about readability and personal style. The next example does the same task (print `1245`, skip 3) in three styles; it was compiled and run, the output of each method is `1245`.

```ibyt
import <Basic.ibyt>

// Style A: loop and if/else
methode A(admin, base, counter, item){
    $counter: 0
    loop ($counter < 5){
        $counter++
        if ($counter != 3){
            prepare $base: $counter call Basic.PrintInt(keep base, item, admin)
        }
    }
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}

// Style B: loop, and goto as "continue"
methode B(admin, base, counter, item){
    $counter: 0
    loop ($counter < 5){
        $counter++
        if ($counter = 3){ goto Next }
        prepare $base: $counter call Basic.PrintInt(keep base, item, admin)
        ->Next->
    }
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}

// Style C: labels and goto only, like a state machine
methode C(admin, base, counter, item){
    $counter: 0
    ->Again->
    $counter++
    if ($counter = 3){ goto Again }
    prepare $base: $counter call Basic.PrintInt(keep base, item, admin)
    compare($counter < 5) goto_true Again
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}

Start{
    call A(admin, base, counter, item)
    call B(admin, base, counter, item)
    call C(admin, base, counter, item)
}
```
Output: `1245` three times. Which style fits when:

| Situation | Natural form |
|---|---|
| repeat while a condition holds, simple body | `loop (…){ }` with `if`/`else` inside |
| skip the rest of one pass (`continue`) | `goto` to a label at the end of the body |
| leave a loop early (`break`) or leave nested loops | `goto` to a label behind the loop (there is no `break`) |
| error exit after a call with a carry result | `call X(…) goto_flag not_carry Fehler` |
| two or three alternatives | `if`/`else`; one `compare(…) goto_true` per branch when the branches are long |
| endless loop, event loop, state machine, parser | label at the top and `goto` back; one label per state |
| decide on a flag set by the last instruction | `if_flag carry{ … } else{ … }` or `goto_flag` |

A loop is a label with a conditional `goto` back, an `if` is a conditional `goto` forward; write whichever reads best and change it later if the code grows. A `goto` that jumps into the middle of another block is allowed too (the labels belong to the whole method); keep the registers in the state the target expects.

Second example, branching with `compare` and `goto_true`:

```ibyt
import <Basic.ibyt>

Start{
    $work: 7
    compare($work > 5) goto_true Gross        // compare and jump
    prepare $base: 75 call Basic.PrintChar(keep base, item, admin)   // 'K'
    goto Ende
    ->Gross->
    prepare $base: 71 call Basic.PrintChar(keep base, item, admin)   // 'G'
    ->Ende->
    if ($work = 7){ prepare $base: 49 call Basic.PrintChar(keep base, item, admin) } else { prepare $base: 48 call Basic.PrintChar(keep base, item, admin) }
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```
Output: `G1`.

- **Label:** `->Name` and `->Name->` are the same label (since 1.38 the trailing arrow is only a hint for the reader that a `goto` jumps back, no rule). A label does nothing when execution simply runs through it (fall-through); it is only a place to jump to (only inside the method; name unique per method). `goto Name` forward, `goto Name↑` backward (arrows after the name are cosmetic and ignored).
- **Condition** `compare(L op R)`, `if (…)`, `loop (…)`:
  - Operators `=` `!=` `<` `<=` `>` `>=` (**`==` is deprecated**), unsigned; sign-correct with `signed`.
  - **Left** stands a register (`$base`, `_`), `$pReg[position]` or a flag/`bit1` element. A container field or an array on the left is an error (message "The left operand in a condition must be a register": load it into a register first).
  - **Bit test in a condition (`&`, checked with 1.45):** a register on the left and a mask with `&` is a legal condition and compiles to `test reg, mask`: `if ($work & 32){ … }`, `compare($work & 0b100) goto_true Set`, also with `else`, `loop` and `goto_false`. It is true when **any** bit of the mask is set in the register; a bit number is written as its mask (bit 5 = `32`, `1 << 5` is not allowed inside the condition, use a `define`). It is the register counterpart of `bt` on flag containers, and the way to test a single bit of a register or of a `bit1` element that you have loaded into a register (`$work: Cpu[5]` is already 0 or 1, no mask needed). The other operators `+ - * / | ^` are not allowed in a condition.
  - **No arithmetic inside a condition:** `compare($work + 2 > 5)` is an error ("After a condition only and, or or a closing bracket may follow"); compute into a register first.
  - Right: number, character, register, container field (`Cont.Field`, `Module.Cont.Field`), `Enum.Field`, `define`. **Limit of 1.41:** the register `_` (rax) is accepted on the **left** (`compare(_ >= $unit)`) but not yet on the **right**: `compare($unit >= _)` stops with the misleading message "The variable you tried to access could not be found" (`$counter`, `$peta`, `$work` and the other named registers work on the right). Until the compiler accepts it, copy the value into a named register first (`$peta: _` then `compare($unit >= $peta)`) or swap the sides (`compare(_ <= $unit)`).
  - `and` / `or` with parentheses: `if ($work >= 2 and $work <= 4 and $work != 3)`; mixing only with parentheses (`(a or b) and c`).
- **Jumps after `compare`:** `goto_true Label`; `goto_flag carry|not_carry|zero|not_zero Label` (after methods with a carry result, directly behind the `call`: `call X(…) goto_flag not_carry Fehler`).
- `if_flag carry{ … } else{ … }` tests the flag directly and runs the block without a label and a jump. Flags that `if_flag` and `goto_flag` accept: `zero`, `not_zero`, `carry`, `not_carry`, `overflow` (jo), `not_overflow` (jno), `sign` (js), `not_sign` (jns) (since 1.34; `overflow` is the signed overflow after `+:`/`-:`, `sign` is the sign bit of the last result; evaluate them directly behind the instruction that sets them). Signed comparisons go through `compare(signed …)`, not through flags.
- **Style:** free. `if`/`else`, `if_flag`, `loop` and `goto`/`goto_true`/`goto_false`/`goto_flag` may be combined as you like (table above). `goto` is a normal tool for `continue`, `break`, error exits, state machines and endless loops. Example of every form: `apps/showcase/Main.ibyt`.
- There is no `loop (true)`: an endless loop is a label and a `goto` back (`->Top->` … `goto Top`), which is the normal form for event loops and state machines.
- `goto_false Label` is the mirror image of `goto_true`: it jumps when the last condition does **not** hold (also after `and`/`or`). No statement may stand between the `compare` and the jump.
- **Caution:** `if (Name)` on a flag bit/`bit1` evaluates the **carry** (`bt`); do not insert an instruction in between that changes the carry.
- **Warning:** `loop` checks the condition **before** each pass; if the body does not change the compared register, the loop runs forever. There is no `break` keyword: leave a loop with `goto` to a label after it.
- Labels belong to the whole method, even if they stand inside a `loop`/`if` block. The same name twice in one method is a **compile error** since 1.37: "This label name is already used in this method" (the statement shows the line of the first label).

## 8. Constants, enums, flags

```ibyt
import <Basic.ibyt>

define BREITE: 80                      // number or string; the colon is mandatory
define HALB: BREITE / 2                // arithmetic in define: +, -, *, /, <<, >> with numbers and other defines
public enum Farbe{ Rot, Gruen, Blau: 7, Gelb }     // from 0, value settable with ":", then continues +1
flag Opt{ fast, safe, debug }          // up to 16 named bits in an int16
byte Karte[BREITE]

Start{
    $work: HALB
    prepare $base: $work call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
    $work: Farbe.Gelb                  // 8
    prepare $base: $work call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)

    Opt.safe: true                     // set/clear a single bit: true/false or 1/0 (`Opt.safe: false` clears just this bit)
    Opt.debug: 1
    if (Opt.safe){ prepare $base: 83 call Basic.PrintChar(keep base, item, admin) }
    if (Opt.fast){ prepare $base: 70 call Basic.PrintChar(keep base, item, admin) }
    Opt: false                         // clear the whole container
    compare (Opt.debug) goto_flag carry Gesetzt
    prepare $base: 45 call Basic.PrintChar(keep base, item, admin)
    ->Gesetzt->
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```
Output: `40`, `8`, `S-`.

- `define` is pure text substitution at compile time (costs nothing). String defines are not allowed in calculations and cannot be assigned directly to a variable; as a `prepare` value or `$pBase: TEXT` they can. `public`/`private` possible.
- `enum` is a series of numbers; a field costs nothing at run time. Valid as an array index (`Cpu[Fl.Mmu]`) and as a `prepare`/comparison value. With module: `Module.Type.Field`. **Caution:** Duplicate field names in the same `enum` are reported by the compiler (tests `enumdup_e1/e2`); an enum value as array size (`bit1 A[Fl.Count]`) does not work.
- `flag Name{ a, b }`: container of up to 16 bits. `Name.a: true`, `Name: true` (all), `if (Name.a)`, `compare (Name.a) goto_flag carry L`. A flag container with only one bit is allowed.
- Useful standard values: `Ascii.ibyt` provides defines for all ASCII characters (`import <Ascii.ibyt>`).

## 9. Value form: `if` as an expression (cmov)

`Target: if (condition) A else B` selects without a jump (cmov). It stands to the right of `:` and also directly in `prepare`.

```ibyt
import <Basic.ibyt>

byte Wide{ B8: 200 }
int32 Mid{ Value: 10 }

Start{
    $counter: 99
    $base: 5
    prepare $base: if ($base = 5) 50 else $counter call Basic.PrintInt(keep base, item, admin)   // 50
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
    prepare $base: if ($counter = 0) Wide.B8 else Mid.Value call Basic.PrintInt(keep base, item, admin)    // 10 (field, matching width)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
    _: if ($counter > 50) 3 else 4                                                   // target may also be _
    prepare $base: _ call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
    $work: 3
    prepare $pBase: if ($work = 3 or $work = 4) "ja\n" else "nein\n" call Basic.Print(keep base, item, admin)   // pointer form
}
```
Output: `50`, `10`, `3`, `ja`.

- Value A/B: number, register, container field (any width, loaded correctly), `define`, enum, string (for a pointer target).
- The condition may contain `and`/`or` and flags (`if (F.a and F.b) 49 else 48`).
- **Advantage:** no branch prediction, short. **Disadvantage:** both values are loaded – do not use it when one value is a memory access that may be invalid.

## 10. Heap

Memory at run time straight from the kernel (`mmap`), without libc. Blocks are rounded up to 4096 bytes and filled with 0.

```ibyt
import <Basic.ibyt>

Start{
    heap byte Block[100]              // the pointer is stored in Block; carry = success
    goto_flag not_carry Fehler
    Block[0]: 50
    Block[1]: 7
    $work: Block[0]
    $work +: 1
    prepare $base: $work call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
    $pTemp: Block                     // the name of a heap array gives the address of the block (with $temp as well, since 1.38)
    $work: $pTemp[1]
    prepare $base: $work call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
    free Block[100]                   // same size as in heap; afterwards Block = 0
    ->Fehler->
}
```
Output: `51`, `7`.

- Since 1.38 `$pTemp: Block` and `$temp: Block` both give the **address of the block**, like `$pTemp: ArrayName` for a fixed array. (Before 1.38 `$pTemp: Block` loaded the address of the pointer variable, and a write through it destroyed the pointer without a message.)
- Only `byte` heap (`int16/32/64` are rejected). For wider elements use `$pReg` with a width word (4.4).
- Size in `[ ]`: number, define, container field, register or `_`.
- A heap array belongs to its module like a container; the name must not be taken already.
- **Checked at compile time (since 1.38):** `free Name[n]` with another size than `heap Name[m]` is the error `Free_Size` (when both sizes are numbers or number defines); `heap byte T[0]` is the error `Heap_Size_Zero`. A heap name that appears only in `heap`/`free` statements stays in the program. With a size from a register or field the compiler cannot check: use exactly the size of `heap`. After `free` the pointer is 0; access then crashes.
- **Warning:** Do not use heap arrays directly in conditions (like all arrays): first `_: Block[0]`, then `compare(_ = 50)`.
- For programs without the keyword: `import <Heap.ibyt>` (`Heap.Alloc`, `Heap.Free`, carry = success).

## 11. Lanes

A declaration turns a register into a series of equally wide **lanes**. This is a small array inside the CPU, without memory access.

| Declaration | Register | Lanes |
|---|---|---|
| `byte $work` | rbx | 8 × 8 bits |
| `int16 $work` | rbx | 4 × 16 bits |
| `int32 $work` | rbx | 2 × 32 bits |
| `byte $xmm10` / `int16` / `int32` / `int64` | xmm10..xmm15 | 16 / 8 / 4 / 2 lanes |

The declaration is a statement, applies **from there on in the source text** until the next declaration or the end of the method, and **does not clear the register**.

```ibyt
import <Basic.ibyt>

Start{
    byte $work                      // 8 byte lanes in rbx
    $work: 0
    $work[0]: 1
    $work[3]: 200
    $work[7]: 255
    $work[3] +: 100                 // arithmetic in the lane: overflow stays in the lane (300 -> 44)
    $index: 3
    $base: $work[$index]            // read a lane (zero-extended); index: number, define, register, _
    prepare $base call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
    prepare $base: $work call Basic.PrintHex(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)

    int32 $xmm10                    // 4 lanes of 32 bits
    int32 $xmm11
    $xmm10[0]: 5
    $xmm10[1]: 6
    $xmm11[0]: 10
    $xmm11[1]: 20
    $xmm10 +: $xmm11                // all lanes at once (paddd)
    $counter: $xmm10[1]
    prepare $base: $counter call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```
Output: `44`, `0xFF0000002C000001`, `26`.

- **Reading/writing a lane:** number, define, container field (unsigned), register as value. `$work[6]: $work[4]` (lane to lane) works.
- **Arithmetic on one lane** (`$work` only): `+: -: *: <<: >>: ++ --` with number/define/register as operand. **Not** possible: `/:`, `%:`, a container field as operand, a calculation as value (`$work[1]: $base + 3`). Way around: compute in a register, then assign to the lane.
- **Arithmetic on xmm lanes:** `$xmm10[1] +: 4` is **not** possible (message "This calculation is not possible on the lanes of an xmm register"). Allowed are loading/storing a lane, `++ --`, and **whole registers**: `+: -: &: |: ^: min: max: *: /: <<: >>:`, `sqrt:` (float), comparisons `==: !=: >: <: …` (not int64), `round`, `mask`, shuffling `[3 2 1 0]` – operand a number or an xmm register. The tests `xmmall`, `xmmminmax`, `xmmcmp`, `xmmshuf`, `xmmsqrt`, `xmmmask`, `xmmfloat`, `xmmconv` and Iron-69/70 show every form.
- **Warning:** A run-time index is taken **modulo the lane count** (`$work[9]` is lane 1 for byte lanes), without a message. A constant index out of range is an error.
- **Warning:** Values that are too wide are truncated (`$work[0]: 300` gives 44).
- **Warning:** Flags are undefined after a lane access; evaluate a carry beforehand. `r11` and `rcx` are the compiler's helper registers and are lost.
- A lane in a condition (`compare ($work[2] = 5)`) does not work – read it into a register first.
- `$xmm2`..`$xmm15` are not pointers. To park a 64-bit value: `$xmm2: $base`, later `$base: $xmm2`.

## 12. Floating point

### 12.1 Variables
`float32` and `float64` exist as **arrays** (`float32 Fv[]: {2.5, 4.0}`); initial values are decimal numbers with a point. There are no single float variables and no float containers: to keep a float in a field, store its bit pattern in an `int32` field (float64: `int64`).

### 12.2 Arithmetic
Arithmetic runs in xmm registers: load, compute, write back.

```ibyt
import <Basic.ibyt>

float32 Fv[]: {2.5, 4.0, 0, 0}
int32 Fl{ Out }

Start{
    float32 $xmm10
    float32 $xmm11
    $xmm10: Fv[0]
    $xmm11: $xmm10[1 1 1 1]     // all four lanes = lane 1 (4.0), shuffle notation
    $xmm10 *: $xmm11
    $xmm10 +: 1.25
    Fl.Out: $xmm10
    $base: Fl.Out               // bit pattern of the float32
    prepare $base call Basic.PrintHex(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```
Output: `0x41340000` (11.25 as IEEE-754).

### 12.3 Notes
- **Warning:** A float in an ordinary register is just its **bit pattern**. `$base: Fl.Out` does not read a number but 32 bits. For float ↔ integer conversion there is conversion in lane notation (tests `xmmconv`, `f2i`); for printing use `Basic.PrintFl` (text → number: see `Float.ibyt`).
- Integer comparisons (`compare`) on floats are meaningless; float comparisons go through xmm instructions (test `xmmcmp`).
- `signed` is not intended for floats.

## 13. Multicore (`core`)

Only with `ibyt_multicore` at the top of `Main.ibyt`. A `core methode` runs on a second processor core and is started with `core call`. Registers are **not** passed, so the register list of a `core call` stays empty (`core call Auftrag()`); data travels through container fields, completion through a field that the caller waits on in a `loop` (pattern from `tests_new/multicore_demo`, run on the test machine with 2 CPUs).

```ibyt-frag
ibyt_multicore
import <Basic.ibyt>
int64 Sig{ Ready: 0, Result: 0 }

core methode Auftrag(index, work, counter){
    // … compute …
    Sig.Result: $index
    Sig.Ready: 1                // last: completion message
}

Start{
    Sig.Ready: 0
    core call Auftrag()
    // … Main works in parallel …
    _: Sig.Ready
    loop (_ = 0){ _: Sig.Ready }    // wait
}
```
- **Warning:** Before waiting, really re-read the field from memory (`_: Sig.Ready` inside the loop); otherwise the compiler sees no reason to load again – there is no optimization here, but the pattern remains mandatory.
- **Warning:** Writes to `bit1`/`bit2`/`bit4`/`bit12` are read-modify-write and not atomic. Never write to the same byte from two cores.
- `core` and the power block below both use the second CPU and cannot be combined (`ibyt_multicore` and `ibyt_power` together are a compile error).

### 13.1 Power block: `power: $unit (…){ … }` (compiler 1.35, directive `ibyt_power`)

Work on two units at once: Main and a partner thread on another core (if there is none, the hyper-thread twin). **You steer the work:** the compiler splits nothing by itself. Three things divide the work, and you choose which one you use: `split` in front of a loop bound, `|` start values in the register list, or the unit register in your own code (a `goto` loop, `Cnt[$unit]`, …). Without a partner (virtual machine, one CPU) the block runs twice in a row (first unit 1, then unit 0), so the result is the same on every machine; only the speed-up is missing. Needs the directive `ibyt_power` at the top of `Main.ibyt` (without it: compile error). `power_start` … `power_end` do not exist any more.

```ibyt
ibyt_regcheck
ibyt_power
import <Basic.ibyt>

define N: 1000
byte Buf[N]

// Counts the bytes greater than 3 in Buf. Each unit works on its own half.
methode CountBig(_, focus index, counter, value, unit){
    $index: 0
    $counter: 0
    $value: 0
    power: $unit ($index, $counter, $value){
        Buf
        loop($counter < split N){
            $value: Buf[$counter]
            if ($value > 3){ $index++ }
            $counter++
        }
        join $index
    }
}

Start{
    $counter: 0
    loop ($counter < N){
        $work: $counter
        $work %: 7
        Buf[$counter]: $work
        $counter++
    }
    call CountBig(_, focus index, counter, value, unit)
    prepare $base: $index call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```
Output: `428` (also on one CPU, `taskset -c 0`: the solo run gives the same). Without the word `split` every unit runs the whole loop: the output is `856` and the compiler warns `Power_NoSplit`. Checked with compiler 1.35.

Rules (checked with compiler 1.35):
- **Unit register** after `power:`: you choose the register that holds the unit number in the block (0 = Main, 1 = partner), always written out, there is **no default**. Allowed: `$base $temp $work $index $counter $slot $value $unit $item $admin $peta`. After the block its value is undefined (Main: 0). The method that contains the block names the unit register in its own register list (the block counts as a write to it), and the call repeats it. Example with another register: `power: $slot ($index, $counter){ … Cnt[$slot]: $index … }`. Compile errors for the unit register: missing or unknown name, a register that is not allowed (for example an xmm register), the unit register also in the list, `$unit` (r9) in the list while another register is the unit register (r9 cannot be passed).
- **Register list** in the parentheses = the registers the partner receives from Main (aliases and `$xmm2`..`$xmm15` work, `_` is ignored). The unit register is never in the list; every unit has its own. **Every register the block uses must be in the list**, read or written (also registers named in a `call` or `inline` list inside the block), except the unit register and `_`; a register that is missing is a compile error that names it (`The power block uses registers that are not in its register list: value.`). A register that the block only sets itself (`$value` above) still has to be listed; it then starts with an arbitrary value in the partner.
- **`split`:** `loop($counter < split Bound)`. The Bound is a number, a `define`, `Name.max` (declared size of an array) or a register that is set before the block and listed (`split $work`). The counter is a register that starts at **0**. Unit 0 gets `N - N/2` passes, unit 1 gets `N/2`, and unit 1 shifts its counter in front of the loop, so `Buf[$counter]` lands on its own half. SIMD: `loop($work < split N step 16)` with `$work +: 16` splits only at multiples of 16. Only **one** simple condition (no `and`/`or`) and only `<`. Exactly the loop with `split` is divided; any other loop in the block (also a `goto` loop) runs in every unit as written. `split` outside a power block is a compile error.
- **`|` start values:** `power: $unit ($counter = 0 | 500, $work = 500 | 1000, $index){ … }`. Unit 0 starts with the first number, unit 1 with the second. Exactly two numbers without sign, up to 9 digits, at most 4 registers with `|`; any other form is a compile error ("A start value with | needs two numbers, one per unit"). The registers still belong to the list. Use `|` for loops that you write yourself (`loop($counter < $work)` without `split`, or a `goto` loop). Do not give the same counter both `|` values and a `split` bound: unit 1 would be shifted twice (no compiler error yet). A register with `|` that the method reads later gets the warning "read before the methode sets it": set it once before the block (`$work: 0`).
- **Your own split with the unit register:** `$counter: $unit`, `$counter *: 500` gives unit 0 the range 0..500 and unit 1 the range 500..1000; then a loop or a `goto` loop of your own runs over it. Example `->Again->  … compare ($counter < $work) goto_true Again` inside the block gives 428 with the same data.
- **Head:** directly after `{`, one array name per line (up to 16, comments and blank lines allowed). Every array that the block indexes with `Name[…]` must be listed, otherwise the compiler stops (error: the array is used in the power block but not listed in its head). The head only declares and checks; it changes no address, and it does not split the array: the counter does.
- **`join $index`** after the loop: the register becomes the sum of both units (Main + partner). One register, last statement of the block.
- **Memory per unit:** intermediate results need one place per unit (`Fold[$unit]`, not `Fold[0]`); writing the same place from both units is a race. The compiler does not warn about it.
- **xmm and SIMD** work in the block when the register is in the list (`$xmm10`). The lane declaration (`float32 $xmm10`) must stand in the method that contains the block, not in `Start`.
- **Partner:** `ibyt_power` takes the nearest other core that shares the L3 cache with Main (from `/sys`), else any other allowed core, else the hyper-thread twin, else it runs solo. `ibyt_power_twin` forces the twin. The units are fixed in the source (two in 1.35); which hardware threads carry them is chosen at run time. Linux only. No nesting, no `return` inside, not with `ibyt_multicore`. A random generator in the block (`Basic.RandomFast_Inline`) keeps its state in `$value` (r8), so each unit has its own.
- Older sources (1.34 and earlier) wrote `loop($counter < N)` and the compiler split it automatically. In 1.35 that loop is **not** split any more: write `split`.

**Warning (compiler warning `Power_NoSplit`):** "This power block splits nothing: no loop with split, no | start values and no use of the unit register. Both units will calculate exactly the same." Reported in `Debug/Warnings.txt`. With `join` the result is then doubled.

**Warning (compiler warning `Power_NoCond`):** "There is no condition inside this power block". A block without `if`, `compare` or `goto_true`/`goto_false`/`goto_flag` is reported. The second thread helps against **branch mispredictions** (while one thread waits for a wrongly guessed branch the other keeps the core busy); plain arithmetic gains little.

**When it pays (Ibyt-162, Ibyt-166):** loops whose branches depend on data (search, compare, parse) gain up to about 2x on two cores (measured: 640 to 320 ms on an Intel Xeon); plain arithmetic, long dependency chains and memory-bound loops (copy, fill, sum) gain little or nothing; very small regions (a few hundred passes) cost as much as they save. Use `power` on a short, hot section (a loop of about 1000 passes or more, one region instead of many small ones), not on the whole program. Design and the extension to more cores: Ibyt-167.


## 14. C libraries (`extern`)

`extern "libm.so.6"` at the start of `Main.ibyt` (after the `import`s) links the program dynamically. The function itself is called in an `asm methode` following the C calling convention (`rdi rsi rdx rcx r8 r9`, stack 16-byte aligned, result `rax`/`xmm0`, `call Name wrt ..plt`). Not with `ibyt_bare`/`ibyt_app`. When using libc output, end the program with the C `exit`, otherwise buffered text is lost. Example: `apps/clibhello`.

## 15. Library – overview

Every module has `library/Name.md` with all public methods, register lists and `prepare` declarations. **Look at the library before you call a method:** first `ibytCompiler --help Module.Method` (it reports what is really in the source), then `library/Name.md` (can be out of date), or in `Name.ibyt` the `methode …` line and the `prepare` above it. This manual only gives the overview below; **without the library files you cannot write programs, ask for them**.

| Module | Purpose |
|---|---|
| Basic | output (`Print`, `PrintChar`, `PrintInt`, `PrintHex`, `Put`), text/number (`AtoI`, `ItoA`), `Random`, `CopyByteMini`, `CompareByteMini`, `HashString` |
| String | 0-terminated strings (length, copy, compare, search, …) |
| Mem | copy/compare/fill memory blocks (also with 0 bytes) |
| Math | integer, bit and float functions |
| Console | terminal: clear, cursor, colours, read a line, key without waiting |
| ConsoleGfx | console games: points, sprites, frame buffer, collision |
| Sys | thin layer over Linux system calls (`Write`, `Exit`, `Open`, `Read`, …) |
| IO, Fs, Args | files, directories, command line |
| Heap, Sort, Time, Timer, Clock, Float | memory, sorting/searching, time, time measurement |
| Number, Ram | `Number.Add/Sub/Mul/Min/Max` (also as elements, 6.8); `Ram.All` hands all RAM to the heap (`ibyt_bare`/`ibyt_app`, 16) |
| Net, Dns, Http | networking (Linux only) |
| Sound | tones via `aplay` |
| BasicBare, IOBare, Keyboard, Bios, Disk, Fat, Gfx, Vbe, Memmap, Paging, Acpi, Pci, Usb | only for `ibyt_bare`/`ibyt_app` (section 16) |

Example with `String` (compare texts, copy, length):

```ibyt
import <Basic.ibyt>
import <String.ibyt>

byte Kopie[32]

Start{
    prepare $pBase: Kopie, $pTemp: "ibyt-Text"
    call String.StrCopy(keep base, keep temp, focus counter, item, admin)     // $counter = length (9)
    prepare $base: $counter call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)

    prepare $pBase: Kopie, $pTemp: "ibyt-Text"
    call String.StrEqual(keep base, keep temp, focus counter, item) goto_flag carry Gleich
    prepare $pBase: "verschieden\n" call Basic.Print(keep base, item, admin)
    goto Ende
    ->Gleich->
    prepare $pBase: "gleich\n" call Basic.Print(keep base, item, admin)
    ->Ende->
}
```
Output: `9`, `gleich`.

**Tip:** The example line is almost always in a comment above the method in `Name.ibyt` and in the document `Name.md` – copy and adapt it.

## 16. Bare metal and ibytBMS apps

`ibyt_bare` produces a boot image `MyProgram.img` (BIOS, no operating system); `ibyt_app` produces a file `MyProgram.app` that ibytBMS starts from a drive. In both modes there are **no syscalls, no `Sys`, no `Basic`** – use `BasicBare` instead (output to VGA text 80×25 and serial port COM1) with the same method names, plus `IOBare`, `Keyboard`, `Disk`, `Fat`, `Gfx`, `Vbe` etc. Library modules protect themselves with `needs ibyt_bare` / `needs not ibyt_bare`; the compiler reports a wrong import.

```ibyt-frag
ibyt_bare                       // or: ibyt_app
import <BasicBare.ibyt>

Start{
    prepare $pBase: "Hello from bare metal\n" call BasicBare.Print(keep base, item)
    prepare $base: 42 call BasicBare.PrintInt(keep base, item)
    prepare $base: 10 call BasicBare.PutChar(keep base, item, admin)
    exit                        // halts the CPU / returns to ibytBMS (app)
}
```
This program was compiled as an image and started in QEMU (`qemu-system-x86_64 -drive format=raw,file=MyProgram.img -display none -serial file:out.txt`); the file contains `Hello from bare metal` and `42`. It is marked `ibyt-frag` because the test run produces an image, not a Linux program.

- Colour: `BasicBare.SetColor` (colour byte in `bl`), in asm `[BasicBare_Color]`. Clear text: `BasicBare.Clear`.
- Packing apps: `ibytpack out.img ibytBMS.img program.app …`; the file name without `.app` is the program name in the ibytBMS shell.
- **Error display (`ibyt_trap`):** With the directive `ibyt_trap` (`ibyt_bare` only) a crash (page fault, divide by 0, invalid instruction, …) shows the exception name, error code, `CR2`, `RIP`, `RFLAGS` and all 16 registers, first on COM1, then on the screen (also from graphics mode); then the machine halts. Look up the `RIP` address in `MyProgram.asm`. Without the directive the image is byte-identical to before. Not with `ibyt_app`. Documentation: Ibyt-126 (German).
- **Watching memory (`Trap.Watch`):** With `ibyt_trap` and `import <Trap.ibyt>` a watchpoint (CPU debug register, costs no run time) halts the machine as soon as the program writes (mode 1) or reads (mode 3) an address; the report shows the guilty instruction (`RIP` is the instruction **after** the access). Four watchpoints at once, size 1/2/4/8 bytes, address divisible by the size:
  `prepare $pBase: Variable, $work: 8, $temp: 1 call Trap.Watch(keep base, keep work, keep temp, item)` → carry = 1: set. `call Trap.Clear(_)` switches all off.
- Writing an image to a stick: `ibytwriter` (safe, checks the drive and reads back); details in Ibyt-105 and Ibyt-106.
- **Heap on bare metal and apps (since 1.38):** `heap` and `free` work in `ibyt_bare` and `ibyt_app` (first fit over the free memory, sorted free list of up to 64 pieces, blocks rounded up to 4096 bytes and zeroed, checks for double free and overlap). There is no `mmap`, so use `heap`/`free` **or** `Memmap.Claim` in one program, not both. `import <Ram.ibyt>` and `call Ram.All` hand all RAM of the computer to the heap; this works for images and (since 1.40) for apps (an app gets about 7 to 8 MiB less, the part below the load address that BIOS and ibytBMS use). `Heap.ibyt` (`Heap.Alloc`) stays `needs not ibyt_bare`.
- **Apps (since 1.38):** ibytBMS writes the load address into a fixed cell, and the compiler adds a stub that patches the program, so one `.app` runs at any load address (marker `IBYTAP4`). **Apps built before must be compiled again** for a BMS that knows IBYTAP4. `ibyt_app` uses the own assembler (nasm is no longer a way out); apps with fixed addresses (`chasm`, `cave`, `horde`, `gamedemo`) are still to be moved to `Claim` or `heap`.
- **Warning:** Keep programs for `ibyt_app` small; the image fits into a fixed area. The compiler reports overruns.
- QEMU test: `-display none -serial file:out.txt` and then read `out.txt`; for checking the screen use `-monitor` + `screendump`.

## 17. Understanding compiler messages

Lines that start with `RegCheck:` come from `ibyt_regcheck` and are partly in German ("Methoden geprueft" = methods checked, "A/B/C/D" = the four classes of findings; D means a register is listed but unused); the English text of each finding follows on the next line.

An error message has the form `Modul` (module), `Line`, `Region` (the source line), `Statement`, `Faulty` (what), `Hint` (remedy), `Where` (place in the compiler, useful for bug reports). **Always read `Faulty` and `Hint` first.** The compiler stops at the first error – after the fix the next one may appear.

| Message (excerpt) | Cause | Remedy |
|---|---|---|
| The register list has a different number of entries than the method declaration. | `call` has a different number of registers than the declaration | look at the declaration, use the same number; use `(=)` |
| … declares a prepare list, but no prepare stands in front of the call | `prepare` missing | `prepare …` directly before `call` |
| This number does not fit into the variable | initial value larger than the type | use a wider type |
| The variable you tried to access could not be found | a misspelled name **or** `_` as the right operand of `compare` (1.41 limit, trap 32) | check the spelling; for `compare($unit >= _)` swap the sides or copy `_` into a named register first |
| Variables cannot be declared inside a methode | `int32 X{ … }` inside a body | put the container before the methods |
| A single variable (int32 Name: 0) does not exist any more — only containers and arrays remain. | `int32 Name: 0` at module level | `int32 Name{ Field }`, use `Name.Field` |
| This number does not fit into the variable (Value_TooBig, hint lists the ranges) | number too large for the width, also with `+:` `-:` `&:` `|:` `^:` and on pointer positions (since 1.33) | wider type or a pointer width word (`int16 $pTemp[1]: …`) |
| `ibyt_bounds` cannot be used with `ibyt_bare` or `ibyt_app` | the directive is Linux only | remove one of them |
| (CharLiteral_Invalid) | wrong escape such as `\q`, `\x4` | the hint lists all escapes |
| maximum number of … exceeded | a compiler table is full (section 2.1) | `Debug/General.txt`, raise the limit in `INI.ibyt` |
| A register contract is broken … | `keep` register changed, or a register read after a call that changed it | fix the declaration or the caller (`focus`), see `Debug/Warnings.txt` |
| The variable name seems to be missing | expression with more than one operator | calculate in steps |
| This calculation is not possible on the lanes of an xmm register | xmm lane with `+: number` | compute in a register (section 11) |
| The mute block '/#' needs a method … | `/# #/` in the middle of code | only in front of a whole method |
| This @Name alias is not declared in this method. | `@Name` used without a declaration | declare `$register@Name` once, in the prepare line before the method or in the method |
| power needs the directive ibyt_power in Main.ibyt. | `power:` without the directive | add `ibyt_power` at the top of `Main.ibyt` |
| ibyt_power cannot be combined with ibyt_multicore yet. | both directives (also `ibyt_power_twin`) | use one of them |
| power_start and power_end do not exist any more. | old region form | use `power: $unit (…){ … }` (section 13.1) |
| The power block uses registers that are not in its register list: … | a register used in the block is missing in the `power:` list | add it to the list |
| The register list of this call does not match the declaration. Declaration: (…) This call: (…) | `call` list differs from the method declaration | the hint names the missing/extra registers; the declaration is the boss, or use `(=)` |
| The register list does not match what the methode does. Used, but missing in the list: … | register list of the method wrong | use the list given in the hint |
| This power block splits nothing … (warning, Power_NoSplit) | no `split`, no `\|` values, unit register not used | write `loop($counter < split N)`, give registers `= A \| B`, or branch on `$unit` |
| A start value with \| needs two numbers, one per unit … | `$reg = 5` or `= 0 \| x` in the power list | write `$reg = A \| B` with two numbers |
| Too many registers with \| in this power list (at most 4) | five or more `=` entries | set the others before the block |
| There is no condition inside this power block … (warning) | `power: $unit (…){ }` without `if`/`compare`/`goto_*` | use `power` where the code branches on data; otherwise a single thread is as fast |
| This @Name alias is bound to more than one register in this method. | one name on two registers | use different names or write `$register@Name` in full |
| … has no effect in this statement (width word) | `int32 $pBase: Feld` | drop the width word |
| The register list does not match what the methode does. The methode has no register list, but it uses: … | a `codeblock` (since 1.36) or method without a list uses registers | write the list given in the hint at the declaration and at every `inline` (or `inline Name(=)`); `focus` for what the caller reads |
| Two registers of the method would end up in the same register after change_to. | `change_to` sends two registers to the same target | choose another target, or move both (6.7) |
| The method uses this register without naming it (syscall, rep, call, …) … | `change_to` on an asm method that uses the register in a hidden way | the word in `Statement` is the reason; choose other registers (6.7) |
| change_to needs this form: register change_to register. | wrong `change_to` form | `call Name(_, keep base change_to work, …)` |
| A register in change_to is not in the list of the method. | `change_to` names a register the method does not list | name only registers of the method's list |
| The number of prepare values does not match … (Statement: `Name($base, $work, $temp) - 2 of 3 given`) | `prepare` does not name every register of the declaration | name every declared register; one without a load value only by name (`$temp`) |
| This label name is already used in this method … | the same `->Name` twice in one method (since 1.37) | give every label its own name; the statement shows the first one |
| The text of a define can have 253 characters at most | a `define` text over 253 characters | use `const byte Name[]: "…"` |
| The long texts of the program are together longer than the text pool | more than `TEXT_POOL` bytes of long texts | raise `TEXT_POOL` in INI.ibyt of the compiler |
| Free_Size / Heap_Size_Zero | `free Name[n]` with a size other than `heap Name[m]`; `heap byte T[0]` | use the same size; a block of 0 bytes does not exist |
| Const_PtrWrite | a pointer loaded from a `const` array or text is written in the next statement | copy the data to a normal array first; reading through the pointer stays allowed |
| Did you mean …? | a method, field (enum, container, flag), import file or module that does not exist | the hint names the nearest name (1 to 2 letters away) |
| … Correct call: call Name(…) | register list of a call differs from the declaration | the hint ends with the line to paste |
| It looks like you're importing the same module twice … | a normal import of a module that an `import <X.ele>` already brought | remove the normal import (6.8) |
| Element_Source, Element_Syntax, Element_Unknown, Element_Kind, Element_File, Element_Args | wrong `element` chain | the hint names the link and the kind (6.8) |
| The left operand in a condition must be a register … (with a `bit1` element) | `if (Cpu[5])` (open point of 1.40, 4.3) | read the element into a register first |

**More warnings since 1.38** (`Debug/Warnings.txt`): a loop whose condition looks only at registers the body never changes and that has no `goto`, `return`, `exit` or `asm` (`LabelCheck_LoopStatic`); a pointer register loaded from an array of elements wider than a byte and then read or written without a width word (`Warn_PtrNarrow`, hint `int32 $pTemp[1]`); a power block without `split` (`Power_NoSplit`).

**Warnings** (`Debug/Warnings.txt`; register-list findings with `ibyt_regcheck`, `prepare`/input/stale findings of the label check (off with `ibyt_label_free`); unused containers in `Debug/Unused.txt`): goal 0. Typical findings: input without a `prepare` line, `prepare` declared but never read, register in the list without use (finding C/D), `keep` but modified (finding B), used but not listed (finding A).

## 18. Trap list (everything that goes wrong without a message)

| # | Trap | Correct |
|---|---|---|
| 1 | (fixed 10 Nov 2026) `$work: 0 - $work` and `$a - $work` (target on the right of a minus) gave a wrong result in older builds (BUG-003) | current compiler: correct; otherwise `$work *: -1` or another target register |
| 2 | plain load without `signed` is zero-extended (older compilers: `$work: signed Var16` too) | `$work: signed Cont.Field`; older: `$work: 0 + signed Var16` |
| 3 | `compare($x < 0)` without `signed` is never true | `compare(signed $x < 0)` |
| 4 | (fixed in 1.38) `$pTemp: HeapArray` read garbage; now `$pTemp: HeapArray` and `$temp: HeapArray` both give the address of the block | current compiler: either form; with older compilers use `$temp: HeapArray` |
| 5 | pointer access to an `int32` array reads bytes | width word `int32 $pTemp[i]` |
| 6 | `$base: $pBase[0]` overwrites the pointer (compiler rejects it) | another target register |
| 7 | register value gone after `call` (since 1.1 reading it is a compile error unless the list says `keep` or `focus`) | save in a container field/xmm, or declare `keep` / `focus` |
| 8 | (fixed 10 Nov 2026) `cmp`/`compare` with 0x80000000..0xFFFFFFFF in ibyt code (BUG-001) | current compiler: correct; in older builds load into a register and compare registers |
| 9 | run-time lane index is taken modulo | limit the index yourself |
| 10 | storing 300 into a `byte` truncates to 44 | check beforehand |
| 11 | narrow field (`int16`) negative printed as 65531 | first `0 + signed Cont.Field` into the 64-bit register |
| 12 | `free` with the wrong size | exactly the size of `heap` |
| 13 | (fixed in 1.37) duplicate label in a method; now a compile error | unique names |
| 14 | carry after `call` destroyed by an intervening statement | `goto_flag` directly behind `call` |
| 15 | asm method with a wrong register list | check the list, `keep` only with `push`/`pop` |
| 16 | `loop` condition does not change in the body | change the counter in the body |
| 18 | (fixed in 1.37) stale warnings file; now deleted when a run has nothing to report | none needed |
| 19 | `int32` container field or array element with a negative value, loaded plainly, is read as a large positive number (4294967206 instead of -90, on purpose) | `signed` in front (`$work: signed Cont.Field`, `signed Tab[$index]`); for pointers `$work <<: 32` and `signed $work >>: 32` |
| 20 | negative or too large array index reads/writes foreign memory (N-009) | limit the index; Linux: `ibyt_bounds` shows the last accesses; bare metal: `ibyt_trap` and `Trap.Watch` show the culprit |
| 21 | short names guessed from the alphabet: `$a` is admin, `$i` is index, item is `$it`, peta is `$pe` | section 3.1: first letter, two letters if taken or `p` |
| 22 | a loop **without** `split` inside a power block is not divided: both units run it all and `join` doubles the result (856 instead of 428); `loop($counter <= split N)`, `!=`, `and`/`or` with `split` is a compile error | write `loop($counter < split N)`; other loops only with your own `$unit` or `\|` split |
| 23 | `prepare $base: 32` before a call overwrites `$base`; a later `prepare $base` (no value) then hands over 32. `keep base` does not help, it only protects against the callee | write the value again: `prepare $base: $counter` |
| 25 | value kept in a register and read after a call that lists the register (`$work@Flag: 0`, `call X(_, work)`, `if (@Flag …)`): compile error; the label does not hold the value, and `focus` does not give it back | park the value in a container field (19.5) or let the method use another register |
| 26 | `prepare $base` in front of `call X(_, keep base change_to index)`: the method reads `index`, so the value must be in `$index` | `prepare $index` (6.7) |
| 24 | `signed` applies only to the statement it stands in: after `$work: signed Short.Kurz` the next `compare($work < 0)` or `$work /: 7` is unsigned again | repeat `signed` at every use (section 5) |
| 26 | `prepare $pReg[0] call X` handed over the pointer before 1.38 and hands over the value now (code written for the old behaviour changes) | for the address write `prepare $pReg call X`; for the value `prepare int32 $pReg[0] call X` |
| 27 | a text of more than 253 characters in a `define` is an error (other texts are free since 1.41) | use a `const byte` array (1) |
| 28 | `$pTemp: Cur.Ptr` expecting the stored address: loads the address of the field (`lea`); only `Warn_PtrNarrow` hints at it | `$temp: Cur.Ptr` for the value (3.2) |
| 29 | `Cur.Ptr: Buf` or `prepare …, Buf` into a hidden register stores the first byte of `Buf`, no message | `$pTemp: Buf` then `Cur.Ptr: $temp`; hidden register: `$pAdmin: Buf` (3.2) |
| 30 | building a stack, recursion or many value-passing methods because "that is how it is done" | state in registers, one `loop`; for nesting reduce the innermost level first and write the result back (3.3) |
| 31 | a methode reads a state register (cursor, count) that the caller set, without a `prepare` line: warning "read before the methode sets it" | `prepare $slot@Cursor` above the methode, `prepare $slot` before each call (3.3) |
| 32 | `compare($unit >= _)`: `_` (rax) on the right of a condition: message "The variable you tried to access could not be found" (1.41 limit, `_` on the left works) | swap the sides or copy into a named register (7) |
| 33 | `$base /: $work` with `$work` = 0 ends the program with "Floating point exception" (exit code 136) on Linux; no check, no message | `compare($work = 0) goto_true …` before every division by a value that comes from data (the showcase, section 5, has a division method that refuses a divisor of 0) |
| 34 | `Sys.ReadFile` reads at most size − 1 bytes and ends the buffer with 0; a longer file is cut **without** an error, carry = 1 | choose the buffer larger than the largest input, or check `$counter` against size − 1; for big files use `Sys.Open` + `Sys.ReadFull` |
| 35 | `prepare $base: fd` before `Sys.Close`/`Sys.Unlink`/`Sys.Open`: these methods take their values in hidden registers (`rdi`, `rsi`, `rdx`); the value lands in `$base` and the call closes some other file number, no message | write the values positionally as in the library line: `prepare Out.Fd call Sys.Close(…)`, `prepare 577, 420, $pAdmin: Path call Sys.Open(…)` (3.2, 19.7) |

## 19. Recipes

### 19.1 Convert a number to text and print it
```ibyt
import <Basic.ibyt>

byte Puffer[24]

Start{
    prepare $pBase: Puffer, $value: -45
    call Basic.ItoA(_, keep base, keep value, item, admin)         // _ = length
    prepare $pBase: Puffer call Basic.Print(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```
Output: `-45`.

### 19.2 Convert text to a number
```ibyt
import <Basic.ibyt>

Start{
    prepare $pBase: "12_345"
    call Basic.AtoI(_, keep base, focus work)         // result in $work, the underscore is skipped
    prepare $base: $work call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```
Output: `12345`.

### 19.3 Sum an array
```ibyt
import <Basic.ibyt>

int32 Tab[]: {5, 6, 7, 8}
define N: 4

Start{
    $pTemp: Tab
    $counter: 0
    $work: 0
    loop ($counter < N){
        $index: int32 $pTemp[$counter]       // read an element (4 bytes)
        $work +: $index
        $counter++
    }
    prepare $base: $work call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```
Output: `26`.

### 19.4 Method with a success flag (carry) and an error exit
```ibyt
import <Basic.ibyt>
import <Sys.ibyt>

prepare $base@Number
private methode Pruefe(_, keep base){
    compare($base > 100) goto_true Zugross
    set_carry
    return
    ->Zugross->
    unset_carry
}

Start{
    prepare $base: 42
    call Pruefe(_, keep base) goto_flag not_carry Fehler
    prepare $pBase: "ok\n" call Basic.Print(keep base, item, admin)
    prepare $base: 0 call Sys.Exit(keep base, admin)
    ->Fehler->
    prepare $pBase: "zu gross\n" call Basic.Print(keep base, item, admin)
    prepare $base: 1 call Sys.Exit(keep base, admin)
}
```
Output: `ok`, exit code 0.

### 19.5 Keep a value across a call
A register that a method changes (listed without `keep`) loses your value. Park it in a container field and load it again afterwards, or give the method a register you do not need.

```ibyt
import <Basic.ibyt>

int64 Keep{ Total: 0 }

prepare $base@Number
private methode Square(_, keep base, focus work){
    $work@Product: $base
    $work *: $base
}

Start{
    $work@Total: 10
    Keep.Total: $work                      // park the value: Square changes $work
    prepare $base: 7
    call Square(_, keep base, focus work)
    $counter@Squared: $work                // $work is the result of Square now
    $work@Total: Keep.Total                // load the old value again
    $counter +: $work
    prepare $base: $counter call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```
Output: `59` (49 + 10). Without the two lines that park and reload `$work`, reading `@Total` after the call is a compile error. For a flag that must live through many calls, use a flag container instead (`flag Out{ printed }`, `Out.printed: true`, `if (Out.printed){ … }`).

### 19.6 Read the file named on the command line

`Args.Load` once at the start (it changes `slot`), `Args.Get` with the index (0 = program name, 1 = first argument, result 0 = no such argument), then `Sys.ReadFile`. Tested; the output is the size and the text of the file.
```ibyt
import <Basic.ibyt>
import <Sys.ibyt>
import <Args.ibyt>

byte FileBuffer[4096]

Start{
    call Args.Load(_, base, temp, work, index, counter, slot)
    goto_flag not_carry Usage
    prepare $base: 1
    call Args.Get(_, focus base)                                  // $base = pointer to the text, 0 = missing
    compare($base = 0) goto_true Usage
    prepare $base, $pTemp: FileBuffer, $work: 4096                // $base is already the path
    call Sys.ReadFile(_, base, temp, work, focus counter)         // reads at most 4095 bytes, the buffer ends with 0
    goto_flag not_carry Usage
    prepare $base: $counter call Basic.PrintInt(keep base, item, admin)
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
    prepare $pBase: FileBuffer call Basic.Print(keep base, item, admin)
    exit

    ->Usage
    prepare $pBase: "usage: MyProgram file.txt\n" call Basic.Print(keep base, item, admin)
    prepare $base: 1 call Sys.Exit(keep base, admin)
}
```
`./MyProgram f.txt` with the text `hello` and `world` on two lines prints `12`, `hello`, `world`; without an argument or with a missing file it prints the usage line and ends with exit code 1. The compiler always names the program `MyProgram`; rename it afterwards (`mv MyProgram calc`). `ReadFile` cuts a longer file silently at size − 1 bytes (trap 34).

### 19.7 Write a file

`Sys.Open`, `Sys.WriteFull`, `Sys.Close` take their values as the library lines say (`ibytCompiler --help Sys.Open`): `Open` and `Close` take **positional values for hidden registers** (`rsi`, `rdx`, `rdi`), not `$base`. The path goes into `rdi`, which is `$admin`, so write `$pAdmin: "path"` (an address). The file number must survive the next calls: park it in a container field (19.5). Tested; `strace` shows `write(3, …)` and `close(3)`.
```ibyt
import <Basic.ibyt>
import <Sys.ibyt>

int64 Out{ Fd }

Start{
    prepare 577, 420, $pAdmin: "out.txt"       // flags: write only + create + truncate (577), rights 0644 (420), path
    call Sys.Open(_, focus counter)            // $counter = file number
    goto_flag not_carry Failed
    Out.Fd: $counter
    prepare $base: Out.Fd, $pTemp: "squares\n", $work: 8
    call Sys.WriteFull(_, base, temp, work, index, counter)     // writes exactly 8 bytes
    goto_flag not_carry Failed
    prepare Out.Fd                             // Close: one value for rdi
    call Sys.Close(_, focus counter)
    exit
    ->Failed
    prepare $pBase: "error\n" call Basic.Print(keep base, item, admin)
}
```
Delete a file with `prepare $pAdmin: "out.txt" call Sys.Unlink(_, focus counter)`. `Sys.Read` and `Sys.Write` for single calls work the same way (their prepare lines are in `library/Sys.md`).

### 19.8 An `int64` array with a register index

An array with a register index works for every element width; the width comes from the array, the element goes through a register (4.1). Tested.
```ibyt
import <Basic.ibyt>

int64 Squares[8]

Start{
    $index@Position: 0
    loop ($index < 8){
        $work@Square: $index
        $work *: $work
        Squares[$index]: $work                 // store through the register index
        $index++
    }
    $index: 5
    $work: Squares[$index]                     // load: register = element
    prepare $base: $work call Basic.PrintInt(keep base, item, admin)   // 25
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```
The index is not checked at run time (trap 20); keep it below the size, or use `ibyt_bounds`.

## 20. Working method for an AI (checklist)

1. Cut the task into small methods; give each method its `prepare` (inputs) and register list first.
2. Variables and defines at the top; texts as strings directly in `prepare`.
3. First print intermediate values with `Basic.PrintInt`/`PrintChar`, then simplify the result.
4. Switch on `ibyt_regcheck`; read warnings, do not ignore them. Labels are optional: set them where they help the reader.
5. Compile and run after every step; on a message read `Faulty` + `Hint`.
6. Library method unknown? Run `ibytCompiler --help Module.Method` in the project folder first (list, `prepare` line and a call line to copy; it shows what is really compiled), then read `library/Name.md` for the purpose and examples; the document may be out of date. No library files and no compiler: ask the person for them; do not guess.
7. Write compiler oddities (silent wrong results) into the bug list (`Ibyt-120g`) – with a minimal example.
8. Before you read a register after a `call`, check the list of that method: if it names the register without `keep`, your old value is gone. Park it in a container field first.
9. After every `prepare $reg: value` the register holds that value. Before you print or compute with the old value, load it again.
10. You cannot see the output unless you run the program. If you cannot run it, trace the register values by hand across each call, especially after `prepare`.
11. Use `ibytCompiler --check` after every edit: it reports all errors and warnings without building. Switch on `ibyt_regcheck` from the first line; its findings list every register of a wrong register list at once.
12. Do not write a register list "wide, to be safe": a register named without `keep` counts as changed by the call, so reading it afterwards is a contract error. List what the method really does: `keep` for an unchanged register, `focus` for a result.

## 21. Further documents in the project

`library/*.md` (all modules), `Ibyt-79`/`113` (register labels), `Ibyt-116`/`118`/`119` (`prepare`), `Ibyt-77` (pointer width), `Ibyt-96` (warnings), `Ibyt-120`/`120b`/`120c` (compiler bugs and their fix status), `Ibyt-104`/`101` (bare-metal library), `Ibyt-126` (`ibyt_trap`, watchpoint), `Ibyt-142` (register aliases), `Ibyt-144` (short register names), `Ibyt-145` (compiler 1.3), `Ibyt-155` (`instruction` / `set`), `Ibyt-158` (power block), `Ibyt-164` (directive `ibyt_power`, removal of `power_start`), `Ibyt-161` (wake path of the sibling), `Ibyt-162` (when `power` pays), `Ibyt-159` (fork experiment, removed from the compiler again),  `Ibyt-156` (`ibyt_bounds`), `Ibyt-120f` (bug list, state of 1.33), `Ibyt-120g` (bug list since 1.34), `Ibyt-168`/`181` (ChangeLog), `Ibyt-171` (1.36: code blocks, `change_to`), `README-1.37` (`inline` for every method), `Ibyt-178`/`179` (heap and flexible load address on bare metal and apps), `Ibyt-180` (error messages), `Ibyt-182` (element engine), `Ibyt-183` (fewer silent errors), `Ibyt-184` (`--check`, `--help`, exit code), `Ibyt-185` (overview 1.38), `Ibyt-186` (RAM for apps, 1.40), `Ibyt-187` (ibytBMS interface), `apps/showcase/Main.ibyt` (every feature once; state machine in section 7).

Note: the documents named above are written in German.
