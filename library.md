# ibyt library — complete reference (generated from the library folder)
Call a methode as Module.Name(list). Import with: import <Module.ibyt>
A 'prepare' line stands directly in front of a call and loads the declared registers.



==================== Acpi ====================
Acpi

# Acpi

**Find and read the ACPI tables of the BIOS: number of processor cores (only with ibyt_bare and ibyt_app).**

## Include

```
import <Acpi.ibyt>
```

Call: `call Acpi.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Purpose:    The BIOS puts description tables into memory (ACPI). The MADT ("APIC") lists all processor cores.
            CPUID only knows the core it is running on; the MADT knows all of them.
Method:     Find looks for the root pointer (RSDP, text "RSD PTR ") in the BIOS data area (EBDA) and in 0xE0000-0xFFFFF.
            Table walks through the XSDT (from ACPI 2.0) or the RSDT and returns the table with the wanted signature.
            CpuCount reads the MADT and counts the enabled cores (Local APIC and x2APIC).
            The tables are often in the upper RAM, for example at 3.9 GiB. ibytBMS maps only the first GiB, so call
            Paging.MapAll first. Acpi checks every pointer against the upper limit at 0x4C18 (default 1 GiB,
            Paging.MapAll raises it) and reads nothing that is not mapped. Then 0 is returned.
Usage:      call Acpi.CpuCount(keep base, focus counter, item, admin)                      → $counter = number of cores (0: not found or not reachable)
            call Acpi.Find(focus counter, item)                          → $counter = address of the RSDP (0: not found)
            prepare $base: signature   call Acpi.Table(keep base, keep value, keep unit, focus counter, item, admin)
                                              → $counter = address of the table (0: not there); signature as a number,
                                                        for example 0x43495041 for "APIC" (MADT)
Notes:      Read only. It only checks that the table lies in mapped memory and that its sum is 0 (for the
            MADT). Not tested on real hardware yet.
```

## Methods

### `Acpi.Find(focus counter, item)`

*asm method*

```text
Find: looks for the RSDP → $counter (r12) = address, 0 if none was found. Changes: rax, rcx, rdx, rsi, r11, r12.
```

### `Acpi.Table(keep base, keep value, keep unit, focus counter, item, admin)`

*asm method*

```text
Table: $base = signature (4 characters as a number) → $counter (r12) = address of the table, 0 if it does not exist or is not
mapped. $base is kept. Changes: rax, rcx, rdx, rsi, rdi, r11, r12.
```

### `Acpi.CpuCount(keep base, focus counter, item, admin)`

*asm method*

```text
CpuCount: number of enabled processor cores according to the MADT → $counter (r12). 0 if there is no MADT, it is not reachable
or its sum is wrong. Changes: rax, rcx, rdx, rsi, rdi, r11, r12.
```

## Example

```
ibyt_bare
import <BasicBare.ibyt>
import <Paging.ibyt>
import <Acpi.ibyt>

Start{
    // The ACPI tables are often above 1 GiB: map all memory first
    $base@Space: 0x800000
    prepare $base@Space
    call Paging.MapAll(keep base, focus counter, item, admin)

    call Acpi.CpuCount(keep base, focus counter, item, admin)
    $base@Number: $counter@Cores
    prepare $base@Number
    call BasicBare.PrintInt(keep base, item)          // number of processor cores (0 = not found)
}
```



==================== Ahci ====================
Ahci

# Ahci

**SATA hard disks and SSDs through the AHCI controller, without firmware or operating system: drives 0xD8 to 0xDF in Disk (ibyt_bare, ibyt_app and ibyt_efi, also after Efi.Boot).**

## Include

```
import <Pci.ibyt>
import <Paging.ibyt>
import <Disk.ibyt>
import <Ahci.ibyt>
import <Fat.ibyt>
```

Call: `call Ahci.Method(...)`. `Paging.MapAll` comes first, and for registers above the mapped memory `Paging.Pool` and `Paging.MapPci`.

## Overview

```text
Purpose:    Many computers have their internal drive on SATA. Ahci finds the AHCI controller on the PCI bus, takes it over from the firmware, finds the drives at its ports
            and puts them into Disk as drives 0xD8 to 0xDF. Then Disk, Fat, FatWrite, ExFat and Ntfs work with them as with every other drive.
Method:     Registers of the controller (PCI BAR5, memory mapped). Per port one command list, one answer area and one command table, commands one at a time (slot 0)
            with polling (no interrupt). Data goes through a bounce buffer of 64 KiB (up to 128 sectors per command) with READ DMA EXT and WRITE DMA EXT (48-bit sector numbers).
Room:       A 4096-aligned address in mapped memory with Need() bytes free (0x18000); reserved for the driver afterwards. If the controller cannot do 64-bit addresses (rare),
            the room must lie below 4 GiB.
Errors:     1 no AHCI controller   2 registers not mapped (Paging.MapPci)   3 a port does not stop   5 BAR5 unusable
            6 room not 4096-aligned (or above 4 GiB and the controller cannot reach it)   9 no SATA disk found (48-bit LBA, 512-byte sectors).
            Read and Write errors: Carry = 0, $counter = 0x04 (behind the end of the drive) or 0xAA (the drive does not answer).
Limits:     Only the first working controller, at most 8 disks. CD/DVD drives (ATAPI) are skipped. Computers whose BIOS is set to RAID mode (Intel RST) hide the disks
            from AHCI: set "SATA mode" to AHCI there.
Tested:     QEMU (-device ahci with ide-hd): FAT partition read, sector written, 130 sectors written and read back without difference. Not yet on real hardware.
WARNING:    Write overwrites data without asking.
```

## Methods

### `Ahci.Need(focus counter)`

*asm method*

```text
Need: $counter (r12) = bytes of the room. 8 ports of 4 KiB (command list, answer area, command table), bounce buffer 64 KiB.
```

### `Ahci.Init(base, work, temp, value, unit, index, focus counter, item, admin)`

*asm method*  ·  prepare `$base@Room`

```text
Init: finds the controller, takes it over from the firmware (BIOS handoff), starts the ports with a disk and enters the disks into Disk (0xD8 ...). $base = the room.
Carry = 1: $counter = number of disks (the first is 0xD8). Carry = 0: $counter = error code (see Errors).
```

## Example

```
ibyt_efi
import <Efi.ibyt>
import <Paging.ibyt>
import <Gfx.ibyt>
import <Memmap.ibyt>
import <Pci.ibyt>
import <Disk.ibyt>
import <Fat.ibyt>
import <Ahci.ibyt>
import <Keyboard.ibyt>
import <Bios.ibyt>

// UEFI program with its own SATA driver: leaves the firmware, starts Ahci and reads /HELLO.TXT from the first SATA disk (0xD8).
byte Buf[64]

// Show - writes the text in $pTemp at the left edge of the screen in line $work
prepare $pTemp@Text, $work@Line
private methode Show(base, work, keep counter, temp, keep unit, keep value){
    prepare $base@Rgb: 0xFFFFFF
    call Gfx.Color(keep counter)
    prepare $base@X: 20, $work@Y, $pTemp@Text
    call Gfx.Text(keep base, keep work, keep temp, keep value, keep unit)
}

Start{
    call Efi.Init(keep base, item, admin)
    call Efi.Gop(base, item, admin)                      // take over the screen of the firmware BEFORE Boot
    goto_flag not_carry Halt
    call Efi.Boot(base, work, temp, value, unit, counter, item, admin)    // from here on the firmware is gone
    goto_flag not_carry Halt

    call Memmap.Claim(focus base, focus counter)         // free memory for the drivers
    $temp: $base
    $temp +: 4095
    $temp &: -4096
    $peta: $temp                                         // the room waits in peta (no driver here lists it)
    prepare $base: $temp
    call Paging.MapAll(keep base, focus counter, item, admin)
    $base: $peta
    $base +: 0x100000
    prepare $base, $work: 0x10000
    call Paging.Pool(keep base, keep work)               // room for page tables above 1 GiB
    call Paging.MapPci(base, work, temp, value, unit, counter, item, admin)
    prepare $base: 0
    call Gfx.Init(keep base, keep counter)
    goto_flag not_carry Halt

    $base: $peta
    $base +: 0x120000                                    // room for the drivers (Ahci.Need bytes, 4096-aligned)
    prepare $base
    call Ahci.Init(base, work, temp, value, unit, index, focus counter, item, admin)   // Carry = 1: $counter = number of disks, the first is 0xD8
    goto_flag not_carry NoDrive

    prepare $base: 0xD8, $work: 0
    call Fat.Mount(keep base, keep work, keep temp, focus value, focus counter)
    goto_flag not_carry NoDrive
    prepare $pBase: "/HELLO.TXT"
    call Fat.Open(keep base, keep work, keep temp, focus counter, item)
    goto_flag not_carry NoDrive
    prepare $pTemp: Buf, $work: 40
    call Fat.Read(keep base, keep work, keep temp, keep value, keep unit, focus counter, item, admin)
    $index: $counter
    $pBase: Buf
    $value: 0
    $pBase[$index]: $value
    prepare $pTemp: Buf, $work: 40
    call Show(base, keep counter, temp, keep unit, keep value, work)
    exit

    ->NoDrive
    prepare $pTemp: "no SATA disk or no HELLO.TXT", $work: 40
    call Show(base, keep counter, temp, keep unit, keep value, work)

    ->Halt
    exit
}
```

Tested in QEMU with OVMF and `-device ahci` with an `ide-hd`: the text `Hello from the second drive` appears from `/HELLO.TXT` on the SATA disk.

## Use in a program (read your own files from the SATA disk)

The same order as for Nvme: `Memmap.Claim`, `Paging.MapAll`, `Paging.Pool`, `Paging.MapPci`, then `Ahci.Init` with the room and `Fat.Mount 0xD8`. A program that should work on every computer uses `Storage.Init`, which starts Nvme and Ahci together.

## Pitfall

On many Intel computers the SATA mode in the BIOS is "RAID (RST)": then Ahci finds no controller (error 1) although a disk is built in; set the mode to AHCI. The room must be 4096-aligned, otherwise error 6.
`Disk.Write` on 0xD8 overwrites the real disk: test with an image in QEMU first.



==================== Ai ====================
Ai

# Ai

**A small self-learning decision maker (tabular Q-learning) for games and other programs.**

## Include

```
import <Ai.ibyt>
```

Call: `call Ai.Method(...)` (register lists and effects are given at the methods below). Needs no heap, no operating system and no floating point: the module also runs on BareMetal. To save and load the brain as a file on Linux add `import <AiFile.ibyt>` (see AiFile.md).

## Overview

```text
Idea:     The program describes its situation as a state number (0 .. states-1) and asks Ai for an action number (0 .. actions-1).
          With events the program tells Ai what was good or bad. From that Ai learns by itself which action pays off in which state.
Brain:    Everything Ai knows lives in ONE int64 array that belongs to the programmer: int64 Brain[80 + states * actions] (Ai.Bytes gives the size).
          Settings, reward table and learned values are all inside, so one file or one block of memory is the whole AI.
Rewards:  A table in the brain (32 rules): event number -> reward (signed number). The program defines the events and numbers itself.
Round:    Every decision:  Event ... Choose.   End of a round (game over, goal reached, caught):  Event ... End.
          Choose credits the step before (the events since then are its reward, the new state is where it arrived) and then picks the next action.
Learning: Q-values are kept times 256 (whole numbers). After every step  Q = Q + alpha * (reward + gamma * best Q of the new state - Q).
          alpha = how fast it learns, gamma = how far it looks ahead, explore = share of random actions while learning (all in percent).
Switches: AI_LEARN = 0   use what is known and do not change it any more (no learning, no random exploring).
          AI_SKILL = n   n percent of the decisions are made by the AI, with the rest Choose says carry = 0 ("not decided"): the program
                         then uses its own classic rule. Use it as a difficulty level (100 = always the AI, 0 = never).
Carry:    1 = success, 0 = refused / not decided.
All methods leave the register values unchanged except the listed ones (and the scratch registers).
```

## Settings (`Ai.Set`)

| Setting | Meaning | Default |
|---|---|---|
| `AI_ALPHA` | learning rate in percent | 25 |
| `AI_GAMMA` | look-ahead in percent (0 = only the next reward counts) | 90 |
| `AI_EXPLORE` | share of random actions while learning, in percent | 10 |
| `AI_LEARN` | 1 = learn, 0 = only use the brain | 1 |
| `AI_SKILL` | share of the decisions that the AI makes, in percent | 100 |
| `AI_SEED` | start value of the random numbers (any number) | fixed |

Percent values above 100 are cut to 100.

## Example

A small agent learns the way through a maze (tested: after training 100 of 100 rounds reach the goal, an untrained brain 6 of 100). The maze is a 6 x 6 field, the state is the field number (36 states), the actions are up, right, down, left (4 actions):

```
import <Basic.ibyt>
import <Ai.ibyt>

define EV_STEP: 1
define EV_GOAL: 3

int64 Brain[224]                                  // 80 + 36 * 4 entries

Start{
    prepare $pBase: Brain, $work: 36, $value: 4 call Ai.Init(keep base, keep work, keep value, focus _, item, admin)

    prepare $base, $temp: EV_STEP, $work: -1 call Ai.Rule(keep base, keep temp, keep work, focus _, item)       // every step costs 1
    prepare $base, $temp: EV_GOAL, $work: 100 call Ai.Rule(keep base, keep temp, keep work, focus _, item)      // the goal pays 100

    // every step of a round:
    prepare $base, $temp: 17 call Ai.Choose(keep base, keep temp, focus counter, focus _, item, admin)         // state 17 -> $counter = action
    // ... the program carries out the action and reports what happened:
    prepare $base, $temp: EV_STEP call Ai.Event(keep base, keep temp, focus _, item)

    // goal reached: report it and end the round
    prepare $base, $temp: EV_GOAL call Ai.Event(keep base, keep temp, focus _, item)
    prepare $base call Ai.End(keep base, focus _, item, admin)
}
```

The complete test program (`AiMaze`: training, Save, Load without learning, skill throttling, a file that does not fit) is in the project as `apps/aimaze/Main.ibyt`.

## Use in a game (for example one AI per ghost)

```text
Own brain per figure:  int64 BrainRed[...], int64 BrainPink[...] ... each with its own reward table. Same code, different behaviour,
                       because every brain learns from its own rewards (a ghost that is paid for being close to the player behaves differently
                       from one that is paid for keeping its distance).
Decide:                Choose gives the action. Only when the figure really has a choice (a junction) call Choose.
Difficulty:            AI_SKILL = 100 strong, 50 half of the decisions follow the classic rule, 0 plays without the AI.
Training:              Let it learn while a bot or you play (AI_LEARN = 1), save the brain, ship the file.
Playing:               Load the file and set AI_LEARN = 0: the brain is used as it is and does not change.
```

## Methods

### `Ai.Bytes(keep work, keep value, focus counter, focus _)`

*asm method*

```text
Bytes: $counter = size of the brain in bytes for $work states and $value actions (= (80 + states * actions) * 8).
Example:  prepare $work: 49, $value: 4 call Ai.Bytes(keep work, keep value, focus counter, focus _)
```

### `Ai.Init(keep base, keep work, keep value, focus _, item, admin)`

*asm method*

```text
Init: turns the array at $base into an empty brain for $work states and $value actions (everything 0, settings at their defaults).
carry = 1: ok, carry = 0: states or actions are 0. The array must have 80 + states * actions int64 entries.
Example:  prepare $pBase: Brain, $work: 49, $value: 4 call Ai.Init(keep base, keep work, keep value, focus _, item, admin)
```

### `Ai.Set(keep base, keep temp, keep work, focus _, item)`

*asm method*

```text
Set: changes a setting. $temp = which one (AI_ALPHA, AI_GAMMA, AI_EXPLORE, AI_LEARN, AI_SKILL, AI_SEED), $work = the value.
Percent values above 100 are cut to 100, AI_LEARN: any value but 0 means 1. carry = 0: unknown setting.
Example:  prepare $base, $temp: AI_LEARN, $work: 0 call Ai.Set(keep base, keep temp, keep work, focus _, item)
```

### `Ai.Rule(keep base, keep temp, keep work, focus _, item)`

*asm method*

```text
Rule: defines the reward of an event ($temp = event number, any number; $work = reward, signed, for example 100 or -50).
An event that exists already gets the new reward. carry = 0: the table is full (32 events).
```

### `Ai.Event(keep base, keep temp, focus _, item)`

*asm method*

```text
Event: something happened that has a reward in the table. Its reward is added to what is collected for the next Choose or End.
carry = 0: no rule for this event (nothing changes).
```

### `Ai.Reward(keep base, keep work)`

*asm method*

```text
Reward: adds a reward directly ($work = amount, signed), without a rule in the table (for rewards that depend on a value, for example the distance).
```

### `Ai.Choose(keep base, keep temp, focus counter, focus _, item, admin)`

*asm method*

```text
Choose: the program is in the state $temp (0 .. states-1) and wants an action.
First it credits the step before (if learning is on): the events since then are its reward, $temp is where it arrived.
Then it decides: carry = 1: $counter = action (0 .. actions-1). carry = 0: the AI does not decide (skill throttling, or $temp is no state):
the program uses its classic rule. Learning on: with the probability "explore" the action is random. Learning off: always the best known.
Equal values: one of them at random.
```

### `Ai.End(keep base, focus _, item, admin)`

*asm method*

```text
End: the round is over (game over, goal reached, caught): credits the last decision with the events since then, nothing follows.
The next Choose starts a new round. Without learning End only forgets the last step.
```

### `Ai.Best(keep base, keep temp, focus counter, focus _, item, admin)`

*asm method*

```text
Best: $counter = the best known action for the state $temp, without learning and without exploring. carry = 0: $temp is no state.
```

### `Ai.Value(keep base, keep temp, keep work, focus counter, focus _)`

*asm method*

```text
Value: $counter = the Q-value (times 256, signed) of the action $work in the state $temp. carry = 0: no such state or action.
```

### `Ai.Forget(keep base, focus _, item, admin)`

*asm method*

```text
Forget: the brain forgets everything it learned (all Q-values and the last step become 0). Settings and reward table stay.
```

## Notes

- A state that was never seen has only zeros: the AI then picks any action (at random among the equal ones). A coarse state (few values) learns fast, a fine state (many values) learns slowly: 50 to a few hundred states is a good start.
- Report an event only once per thing that happened; a reward that is reported twice counts twice.
- Learning is online: rewards that arrive late (a ghost is eaten many steps after the decision) reach the earlier decisions through `gamma`.
- Layout of the brain in int64 entries: 0 id, 1 states, 2 actions, 3 alpha, 4 gamma, 5 explore, 6 learn, 7 skill, 8 last state, 9 last action, 10 reward collected, 11 random state, 12 number of rules, 13 number of decisions, 14 last step valid, 15 free, 16..79 reward table (event, reward), 80.. Q-values (state * actions + action).

## Status and limits (7 December 2026, compiler 1.45)

Stage 1 is finished and tested. The test program `AiMaze` (`apps/aimaze/Main.ibyt`) gives with compiler 1.45:

| Check | Result |
|---|---|
| Training in 800 rounds | goal in 90 to 98 of 100 rounds while still exploring (20 percent random) |
| Saved brain, loaded into a new brain, learning off | takes the shortest way: 10 steps (`DDDDRRRRDR`) |
| Trained brain, 100 rounds | 100 of 100 reach the goal |
| Untrained brain, 100 rounds | 6 of 100 |
| `AI_SKILL` 50, 1000 decisions | the AI decided 482 times |
| File of a brain with 36 states into a brain with 37 states | refused (carry = 0) |

Limits:

- Tabular learning: one number per state and action. It is meant for a few dozen up to a few hundred states; a state that combines many values (a whole game board) learns too slowly. Make the state coarse (for example: distance in 4 steps, direction in 4 values).
- Reward table: 32 events per brain.
- Integer only: Q-values times 256, percent values for alpha, gamma, explore and skill.
- The credit goes only to the last decision plus what `gamma` carries back through the next ones (no traces over many steps).
- One brain belongs to one figure; two figures that should learn together need to be given the same brain (the program decides who uses which array).
- Saving and loading (`AiFile`) work on Linux; on BareMetal the brain is an ordinary array that can be part of the image.

Later (not decided): traces over several steps, a helper that builds a state number from several values, a readable dump of the Q-values and statistics.




==================== AiFile ====================
AiFile

# AiFile

**Save and load the brain of Ai.ibyt as a file (Linux).**

## Include

```
import <Ai.ibyt>
import <AiFile.ibyt>
```

Call: `call AiFile.Method(...)`. Linux only (system calls open, read, write, lseek, close). The brain itself (Ai.md) needs no file system and also runs on BareMetal.

## Overview

```text
Save:     writes the brain (the int64 array that Ai.Init prepared) as it is: learned values, reward table and settings.
Load:     puts a saved brain back. The brain must be prepared with Ai.Init for the same number of states and actions first.
          The file must have exactly the size of the brain and the same numbers in its header, otherwise carry = 0 and nothing changes.
          Load takes over the learned values and the reward table but keeps the settings that the program has made (learning on/off,
          skill, speed, ...): so the program decides after loading whether the brain learns on or is only used.
File:     a plain copy of the memory (little endian, 8 bytes per entry), (80 + states * actions) * 8 bytes. A BareMetal program with the same
          layout can read it from a stick or an image.
Carry:    1 = done, 0 = error (no such file, wrong size, different brain, write error).
```

## Example

Train, save, and use the brain later without learning (tested):

```
import <Basic.ibyt>
import <Ai.ibyt>
import <AiFile.ibyt>

int64 Brain[224]

Start{
    prepare $pBase: Brain, $work: 36, $value: 4 call Ai.Init(keep base, keep work, keep value, focus _, item, admin)
    // ... train: Choose, Event, End ...
    prepare $base, $pTemp: "maze.ai" call AiFile.Save(keep base, keep temp, focus _, item, admin)

    // later, in another program run:
    prepare $pBase: Brain, $work: 36, $value: 4 call Ai.Init(keep base, keep work, keep value, focus _, item, admin)
    prepare $base, $pTemp: "maze.ai" call AiFile.Load(keep base, keep temp, focus _, item, admin)
    prepare $base, $temp: AI_LEARN, $work: 0 call Ai.Set(keep base, keep temp, keep work, focus _, item)       // use it, do not learn any more
}
```

## Methods

### `AiFile.Save(keep base, keep temp, focus _, item, admin)`

*asm method*

```text
Save: writes the brain at $base to the file whose 0-terminated name is at $temp (created or overwritten). carry = 1: all bytes written.
```

### `AiFile.Load(keep base, keep temp, focus _, item, admin)`

*asm method*

```text
Load: reads the file whose 0-terminated name is at $temp into the brain at $base. The brain must have been prepared with Ai.Init for the same
states and actions. carry = 1: loaded (Q-values and reward table from the file, settings as they were). carry = 0: no such file,
wrong size or different numbers of states/actions: the brain is not changed. (A file that breaks off while reading leaves the brain half loaded: Init it again.)
```



==================== AppBios ====================


==================== Args ====================
Args

# Args

**Read the command line.**

## Include

```
import <Args.ibyt>
```

Call: `call Args.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Usage:   call Args.Load(_, base, temp, work, index, counter, slot)  goto_flag not_carry Error
             Args.argsPub64.Count = count (argument 0 is the program name), at most 128; further arguments are ignored
             prepare $base: 1 call Args.Get(_, focus base)     // $base = pointer to argument 1 (0 = not present)
```

## Methods

### `Args.Load(_, base, temp, work, index, counter, slot)`

*method*

```text
Load: reads the command line and splits it. carry = 1: ok.
```

### `Args.Get(_, focus base)`

*method*

```text
Get: $base = index → $base = pointer to the argument (0 if there is no such argument).
```

## Example

```
import <Basic.ibyt>
import <Args.ibyt>

Start{
    call Args.Load(_, base, temp, work, index, counter, slot)
    goto_flag not_carry Failed

    // print argument 1 (argument 0 is the program name)
    $base@Index: 1
    prepare $base@Index
    call Args.Get(_, focus base)
    compare ($base@Argument = 0) goto_true None
    prepare $base@Argument
    call Basic.Print(keep base, item, admin)
    exit

    ->None->
        $pBase@Text: "no argument\n"
        prepare $base@Text
        call Basic.Print(keep base, item, admin)
        exit

    ->Failed->
}
```



==================== Array ====================
Array

# Array

**Array access as elements: Array.Get and Array.Set in an element chain (Array.ele, no module).**

## Include

```
import <Array.ele>
```

`Array.ele` has no library module behind it: its two elements are statements that the compiler writes on the same line (no call). The array is the first argument, written as in ibyt (`Name` or `Module.Name`).

## Overview

```text
Purpose:    Reads and writes one element of an array inside a chain, without prepare and without a register list:
            `element 42 | Array.Set Table 2` stores 42 in Table[2]; `element 2 | Array.Get Table | Console.PrintInt` prints Table[2].
Elements:   Get   number, name > number    the index flows in, the value of Array[index] flows out (in $counter)
            Set   number, name, number     the flowing number is stored: Array.Set Name Index
Notes:      An element whose body starts with = is a statement written on the same line, not a call. The tags {IN}, {OUT}, {1}, {2} mark the flowing number,
            the result and the arguments.
```

## Methods

### `Array.Get` (element)

*element*  ·  `element Index | Array.Get Name`

```text
Get: the flowing number is the index; the value of Name[index] flows on as a number.
```

### `Array.Set` (element)

*element*  ·  `element Value | Array.Set Name Index`

```text
Set: stores the flowing number in Name[Index]. Nothing flows on.
```

## Example

```
import <Console.ele>
import <Number.ele>
import <Array.ele>

int32 Table[4]                                           // an array for Array.Get and Array.Set

Start{
    element 7 | Number.Add 5 | Console.PrintInt          // 12
    element 10 | Console.PrintChar
    element 7 | Number.Mul 3 | Console.PrintInt          // 21
    element 10 | Console.PrintChar
    element 9 | Number.Min 4 | Console.PrintInt          // 4
    element 10 | Console.PrintChar
    element 9 | Number.Max 4 | Console.PrintInt          // 9
    element 10 | Console.PrintChar
    element 42 | Array.Set Table 2                       // Table[2] = 42
    element 2 | Array.Get Table | Number.Sub 2 | Console.PrintInt   // Table[2] - 2 = 40
    element 10 | Console.PrintChar
}
```

Output as in Number: the last output line is `40` (Table[2] = 42, minus 2).

## Use in a program (fill a table and read it back)

A look-up table that is filled once and read in many places: `Array.Set` fills it, `Array.Get` reads it, and the read value can go straight into the next element, here `Number.Sub 2` and `Console.PrintInt`.
The chain `element 2 | Array.Get Table | Number.Sub 2 | Console.PrintInt` in the example above is exactly that.

## Pitfall

Only the array named in the line is accessed. Keep the index inside the array yourself.
Write `Table`, not `$pTable`: the name of the array is the argument.



==================== Ascii ====================
Ascii

# Ascii

**Standard ASCII characters (0–127) as defines**

## Include

```
import <Ascii.ibyt>
```

Call: `call Ascii.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Purpose: instead of every programmer building their own defines
for character codes, they simply import this module
and use uniform, checked constants.
Example:
  import <Ascii.ibyt>
  prepare $base: NEWLINE call IO.AddBufChar(keep base, item, admin)
Deliberately DEFINE, not enum8 — ASCII codes are fixed numbers
given by history, without running-count semantics,
each value stands on its own.
Range: only 0–127 (classic 7-bit ASCII). Umlauts/extensions
are deliberately not included — a module of its own would make sense for that.
```

## Example

```
import <Basic.ibyt>
import <Ascii.ibyt>

Start{
    // Instead of numbers the code uses the names of the characters: 72 = 'H', NEWLINE = 10
    $base@Char: 72
    prepare $base@Char
    call Basic.PrintChar(keep base, item, admin)
    $base@Char: NEWLINE
    prepare $base@Char
    call Basic.PrintChar(keep base, item, admin)
}
```



==================== Auth ====================
Auth

# Auth

**users, passwords and sessions for small web servers (Linux).**

## Include

```
import <Sys.ibyt>
import <Sha256.ibyt>
import <Auth.ibyt>
```

Call: `call Auth.Method(...)`. Auth needs `Sha256` and `Sys` (import them yourself, modules do not import each other).

## Overview

```text
Purpose:    Keeps up to 1000 users (e-mail, name, password) and the visitors that are logged in.
            Passwords are never stored: only a salted PBKDF2-HMAC-SHA256 key (Sha256.Pbkdf2, 120000 repetitions) is kept.
File:       users.dat in the working folder, one record of 160 bytes per user, new users are appended (permissions 0600).
            Record: e-mail (64, lower case, 0 terminated), name (32), salt (16), key (32), registered (8, seconds since 1970), spare (8).
            The record of user N is at Auth.Users + N * 160 (e-mail at 0, name at 64, registered at 144).
Flow:       Load at the start. Register for a new user, Login for a known one. After a good Login: NewSession and send
            "sid=<Auth.Token>" to the browser as a cookie. At every request: Check with the text of the Cookie line.
Data:       authPub64.Count    number of users
            authPub64.User     number of the user (after a good Register, Login or Check)
            authPub64.Result   reason after carry = 0 (see the methods)
            Token[40]          cookie text of the newest session (32 characters + 0)
Limits:     Sessions live 24 hours and are forgotten when the program stops (everybody has to log in again).
            Up to 1024 visitors are logged in at the same time (the oldest session is replaced).
            20 wrong logins per minute for the whole server, then Login answers Result 6.
Notes:      Login always computes the key, also for an unknown e-mail, so the time does not tell whether the address exists.
            The e-mail is compared in lower case. Check and Logout read only "sid=" + 32 characters, other cookies do not matter.
```

## Methods

### `Auth.Load(_, item, admin)`

*asm method*

```text
Load: reads users.dat once at the start. A missing file is fine (no users yet). Carry = 1 always.
```

### `Auth.Register(_, keep base, keep temp, keep work, item, admin)`

*asm method*  ·  prepare `$base@Email, $temp@Name, $work@Password`

```text
Register: makes a new user and appends it to users.dat (with fsync).
Carry = 1: the user exists now, authPub64.User = its number.
Carry = 0: authPub64.Result tells why:  1 e-mail not usable (5..63 characters, exactly one @, a dot behind it, no < > " ' & \ and no blanks),
           2 password not 8..100 characters,  3 e-mail already registered,  4 user list full (1000),  5 file could not be written.
```

### `Auth.Login(_, keep base, keep work, item, admin)`

*asm method*  ·  prepare `$base@Email, $work@Password`

```text
Login: checks e-mail and password. Carry = 1: right, authPub64.User = the user number.
Carry = 0: authPub64.Result = 1 wrong (or e-mail not usable), 6 too many wrong attempts lately (20 per minute for the whole server).
```

### `Auth.NewSession(_, keep base, item, admin)`

*asm method*  ·  prepare `$base@User`

```text
NewSession: starts a session for the user number in $base. The text for the cookie (32 hex characters + 0) stands in Auth.Token.
The oldest session is replaced when 1024 are in use. Carry = 1 always.
```

### `Auth.Check(_, keep base, keep temp, item, admin)`

*asm method*  ·  prepare `$base@Cookie, $temp@Length`

```text
Check: $base = the value of the Cookie line, $temp = its length. Carry = 1 when it holds "sid=<token>" of a logged in visitor
(authPub64.User = the user number). Carry = 0: no valid session (also when the session is older than 24 hours).
```

### `Auth.Logout(_, keep base, keep temp, item, admin)`

*asm method*  ·  prepare `$base@Cookie, $temp@Length`

```text
Logout: ends the session named in the Cookie text (same input as Check). Carry = 1: it existed. Carry = 0: nothing to end.
```

### Private working parts

`Rand`, `NowSec`, `Norm`, `Find`, `TextLen`, `CookieSid` and `SessFind` are `private`: only the methods above use them (random bytes from the system, seconds of a clock that never jumps back, e-mail check and lower-casing, search of a user, length of a text, finding "sid=" in a cookie, session lookup). A program calls only `Load`, `Register`, `Login`, `NewSession`, `Check` and `Logout`.

## Example

```
ibyt_regcheck
import <Basic.ibyt>
import <String.ibyt>
import <Sys.ibyt>
import <Sha256.ibyt>
import <Auth.ibyt>

byte Cookie[64]

prepare $pBase@Text
private methode Say(_, base, item, admin){
    prepare $base
    call Basic.Print(keep base, item, admin)
    prepare $base: 10
    call Basic.PrintChar(keep base, item, admin)
}

Start{
    call Auth.Load(_, item, admin)                      // at the start: reads users.dat (a missing file is fine)

    prepare $pBase: "Anna@Example.org", $pTemp: "Anna", $pWork: "geheim-1234"
    call Auth.Register(_, keep base, keep temp, keep work, item, admin)
    goto_flag not_carry Failed
    prepare $pBase: "registered"
    call Say(_, base, item, admin)

    prepare $pBase: "anna@example.org", $pWork: "geheim-1234"      // the e-mail is compared in lower case
    call Auth.Login(_, keep base, keep work, item, admin)
    goto_flag not_carry Failed
    prepare $pBase: "login ok"
    call Say(_, base, item, admin)

    $base: Auth.authPub64.User                          // number of the user that has just logged in
    prepare $base
    call Auth.NewSession(_, keep base, item, admin)     // the token stands in Auth.Token (32 characters)

    // the browser sends "sid=<token>" back in its Cookie line: build that text and ask Check
    prepare $pBase: Cookie, $pTemp: "sid="
    call String.StrCopy(keep base, keep temp, focus counter, item, admin)
    prepare $pBase: Cookie, $pTemp: Auth.Token
    call String.StrCat(keep base, keep temp, focus counter, item, admin)
    prepare $pBase: Cookie, $temp: 36                   // the text and its length
    call Auth.Check(_, keep base, keep temp, item, admin)
    goto_flag not_carry Failed
    prepare $pBase: "session ok"
    call Say(_, base, item, admin)

    prepare $pBase: Cookie, $temp: 36
    call Auth.Logout(_, keep base, keep temp, item, admin)
    prepare $pBase: Cookie, $temp: 36
    call Auth.Check(_, keep base, keep temp, item, admin)
    goto_flag carry Failed                              // after Logout the session is gone
    prepare $pBase: "logged out"
    call Say(_, base, item, admin)
    exit

    ->Failed
    prepare $pBase: "failed"
    call Say(_, base, item, admin)
}
```

Output: `registered`, `login ok`, `session ok`, `logged out` (the example creates `users.dat` in the current folder).

## Pitfall

The session table lives in memory only. After a restart every cookie is invalid, but the users stay (they are in `users.dat`). Do not keep the cookie text in a register across other calls; copy `Auth.Token` into your answer right after `NewSession`.


## More methods of Auth (read from the source)

### Auth.Rand (asm)
call Auth.Rand(_, item, admin)
Fills [rdi] with rsi random bytes.

### Auth.NowSec (asm)
call Auth.NowSec(_, item, admin)
Seconds of a clock that never jumps back. rax = seconds.

### Auth.Norm (asm)
call Auth.Norm(_, item, admin)
Copies the e-mail text at rsi into Mail in lower case and checks it: characters 33..126 without < > " ' & \, exactly one @,
a dot after the @ (not right behind it, not at the end), 5..63 characters. Carry = 1: ok.

### Auth.Find (asm)
call Auth.Find(_, item, admin)
Looks for the e-mail in Mail. Carry = 1: rax = number of the user.

### Auth.TextLen (asm)
call Auth.TextLen(_, item, admin)
Length of the text at rsi (stops after 200). rax = length.

### Auth.CookieSid (asm)
call Auth.CookieSid(_, item, admin)
Looks for "sid=" + 32 characters in the cookie text (rsi = text, rdx = length). Result: rax = start of the 32 characters or 0.

### Auth.SessFind (asm)
call Auth.SessFind(_, item, admin)
Looks up the session for the 32 characters at rax. Carry = 1: rdi = the session record.


==================== Ball ====================
Ball

# Ball

**three bouncing balls for the terminal demo; elements `Ball.Init` and `Ball.Update`.**

## Include

```
import <Console.ele>
import <ConsoleGfx.ele>
import <Ball.ele>
```

Ball needs `Basic.Random` and `ConsoleGfx.DrawSprite/MoveSprite`. `Ball.ele` brings `Ball.ibyt` itself (`needs <Ball.ibyt>`); the `.ele` files of Console and ConsoleGfx bring their modules, so do not import Basic again.

## Overview

```text
Purpose:    A small demo of sprites and element chains: every ball is a sprite with the same number as the ball (0, 1, 2).
Method:     The state of a ball lives in arrays indexed by the ball number (position, direction -1/+1, visible, timer).
            Init gives a random start (x 5..30, y 3..15) and a random direction. Ball 0 is drawn at once, ball n appears after n * 30 frames.
            Update moves a visible ball one step and turns it around when the border blocks it.
Data:       BALL_COUNT 3 (number of balls), BALL_DELAY 30 (frames between the balls appearing). All arrays are private.
Limits:     The sprites 0..BALL_COUNT-1 must exist before Init (build them with ConsoleGfx.BuildSprite).
```

## Methods

### `Ball.Init(_, base, temp, work, index, counter, admin, keep peta)`

*method*  ·  prepare `$base@Ball`

```text
Init: $base = ball number. Sets the random start and direction; ball 0 is drawn at once. Element: `element 0 | Ball.Init`.
```

### `Ball.Update(_, keep base, temp, work, admin, keep peta)`

*method*  ·  prepare `$base@Ball`

```text
Update: $base = ball number. One frame: a hidden ball counts frames and appears when its time has come, a visible ball moves.
Element: `element 0 | Ball.Update`.
```

## Example

```
ibyt_regcheck
import <Console.ele>
import <ConsoleGfx.ele>
import <Ball.ele>

// BuildBall - make sprite number $work: a small ball of 2 x 2 dots (the number goes in $work)
prepare $work@Sprite
private methode BuildBall(_, base, temp, keep work, item, admin){
    prepare $pBase: "##", $temp: 0, $work
    call ConsoleGfx.BuildSprite(_, keep base, keep temp, keep work)
    prepare $pBase: "##", $temp: 1, $work
    call ConsoleGfx.BuildSprite(_, keep base, keep temp, keep work)
}

Start{
    call ConsoleGfx.RawOn(_, item, admin)
    call ConsoleGfx.CursorOff(_, item, admin)
    call ConsoleGfx.Clear(base, item, admin)

    $work: 0                                             // three sprites 0, 1, 2 (BALL_COUNT = 3)
    loop ($work < 3){
        prepare $work
        call BuildBall(_, base, temp, keep work, item, admin)
        $work++
    }

    element 0 | Ball.Init                                // chain: the number goes in, a random start comes out
    element 1 | Ball.Init
    element 2 | Ball.Init

    $counter: 0                                          // 300 frames, ball n appears after n * 30 frames
    loop ($counter < 300){
        element 0 | Ball.Update
        element 1 | Ball.Update
        element 2 | Ball.Update
        prepare $base: 30
        call ConsoleGfx.Sleep(keep base, item, admin)
        $counter++
    }

    call ConsoleGfx.CursorOn(_, item, admin)
    call ConsoleGfx.RawOff(_, item, admin)
}
```

The program draws three 2 x 2 balls that bounce for 300 frames of 30 ms.

## Pitfall

Call `Ball.Init` once per ball before the first `Ball.Update`, and build the sprites first. Do not import Basic again next to the `.ele` files (importing the same module twice is an error).



==================== Basic ====================
Basic

# Basic

**small helper methods.**

## Include

```
import <Basic.ibyt>
```

Call: `call Basic.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Output:       Print, PrintChar, PrintInt, PrintFl, PrintFlSigned, PrintHex, PrintHexFix, Out, OutLine, Put
Text/bytes:   CopyByteMini, CompareByteMini, GetByteRegion*, CopyByteRegionCount, FillByte
Numbers/text: AtoI (text to number), ItoA (number to text), IsDigit
Other:        Random, RandomFast, HashString*, HashStringHW, GetCoreID; inline variants as asm codeblock (Name_Inline)
Convention:   Carry = success, or equal, or found. For every method see Basic.md.
```

## Example

Convert a number to text and print it (tested):

```
import <Basic.ibyt>

public byte Num[24]

Start{
    $pBase@Buffer: Num
    $value@Number: -45
    prepare $base@Buffer, $value@Number
    call Basic.ItoA(_, keep base, keep value, item, admin)    // Num = "-45", _ = 3

    $pBase@Text: Num
    prepare $base@Text
    call Basic.Print(keep base, item, admin)

    $base@Char: 10                                             // line break
    prepare $base@Char
    call Basic.PrintChar(keep base, item, admin)
}
```

Basic has no variables: all values go through registers. `Carry` almost everywhere means success, equal or found.

## Methods

### `Basic.Out(_, item, admin)`

*asm method*  ·  Preparation: `prepare r11`

```text
r11 = pointer to the 0-terminated string, without control-character translation (Print does that)
```

### `Basic.Put(_, item, admin)`

*asm method*  ·  Preparation: `prepare r11, rcx`

```text
r11 = pointer to the text, rcx = length in bytes. Writes exactly that many bytes to stdout (16 bytes of code, no search for the 0).
Call with text directly:   prepare "Hello, World!\n", 14   call Basic.Put(_, item, admin)
```

### `Basic.OutLine(_, item, admin)`

*asm method*  ·  Preparation: `prepare r11`

```text
r11 = pointer to the 0-terminated string (like Out), then a line break is written
No control-character translation (Print does that)
```

### `Basic.Print(keep base, item, admin)`

*asm method*

```text
$pBase must point to a 0-terminated string
Escapes (\n \t \r \e \a \\ \xHH) are converted by the compiler when it translates the string; Print writes the bytes unchanged.
```

### `Basic.PrintChar(keep base, item, admin)`

*asm method*

```text
$base (r14) = character (lowest byte). r14 is kept, changes: rax, rcx, rdx, rsi, rdi, r11
```

### `Basic.PrintInt(keep base, item, admin)`

*asm method*

```text
PrintInt: writes $base as a signed decimal number to standard output, without line break. $base is kept.
Example:  $base@Number: -45  prepare $base@Number  call Basic.PrintInt(keep base, item, admin)
```

### `Basic.PrintHex(keep base, item, admin)`

*asm method*

```text
PrintHex: writes $base as a hex number with prefix 0x, capital letters, without leading zeros (0 gives 0x0).
Example:  prepare $base: 31500 call Basic.PrintHex(keep base, item, admin)   gives   0x7B0C
```

### `Basic.PrintHexFix(keep base, keep work, item, admin)`

*asm method*

```text
PrintHexFix: like PrintHex, but with a fixed number of digits $work (1 to 16), padded with zeros at the front.
Values that are too large are cut off at the front. Example:  prepare $base: 31500, $work: 8 call Basic.PrintHexFix(keep base, keep work, item, admin)   gives   0x00007B0C
```

### `Basic.PrintFl(_, base, item, admin)`

*asm method*  ·  Preparation: `prepare r11`

```text
PrintFl: writes a fixed-point number. $base = value (read as unsigned), r11 = decimal places (0..60): the value is divided by 10^r11.
Carry = 1: r11 was greater than 60, nothing was written. Changes: rax, rcx, rdx, rsi, rdi, r11.
```

### `Basic.PrintFlSigned(_, base, item, admin)`

*asm method*  ·  Preparation: `prepare r11`

```text
PrintFlSigned: like PrintFl, but $base is read as a signed number (negative values get a '-' in front).
```

### `Basic.CopyByteMini(keep base, keep temp, keep work, item, admin)`

*asm method*

```text
r14 = destination, r15 = source, rbx = length
```

### `Basic.GetByteRegion(_, keep base, keep temp, focus work, focus counter, item, admin)`

*asm method*  ·  Preparation: `prepare r11 // Maximal Lesezeichen`

```text
Base target, Temp source, Counter counts, work = character
```

### `Basic.GetByteRegionMulti(_, keep base, keep temp, keep work, keep value, focus counter, item)`

*asm method*  ·  Preparation: `prepare rcx`

```text
GetByteRegionMulti: copies bytes from $temp (source) to $base (target) until one of the characters in $value (stop characters, 0-terminated text) occurs, the source ends (0) or $work bytes are copied.
Result: $counter = number of copied bytes.
```

### `Basic.HashStringMini(keep base, focus work, focus value)`

*asm method*

```text
r14 - $þBase , out $result
```

### `Basic.HashString(keep base, focus value)`

*asm method*

```text
══════════════════════════════════════════════════════
HashString — fast hash (h = h*31 + byte) for names, simple and without loading a constant
in:  r14 ($pBase) = pointer to the text (0-terminated), r8 ($value) = start value (seed)
out: r8 ($value)  = Hash (64 Bit)
changes: rax, r11, r8
There are two variants: HashString (call) and HashString_Inline (inline, without call/ret)
══════════════════════════════════════════════════════
```

### `Basic.HashString_Inline`

*asm-Codeblock*

```text
Inline variant of HashString:  inline Basic.HashString_Inline()
```

### `Basic.HashStringMini_Inline`

*asm-Codeblock*

```text
Inline variant of HashStringMini (without call/ret):  inline Basic.HashStringMini_Inline()
r14 = pointer to the name (0-terminated), result in rbx. Changes: rax, rbx, r8, r11
```

### `Basic.HashStringHW(keep base, keep work)`

*asm method*

```text
══════════════════════════════════════════════════════
$HashStringHW — Hardware-beschleunigter Hash via CRC32
$base (r14) = pointer to the string, $work (rbx) = length
Result: rax
══════════════════════════════════════════════════════
```

### `Basic.IsDigit(keep base)`

*asm method*

```text
r14, $þBase
```

### `Basic.AtoI(_, keep base, focus work)`

*asm method*

```text
Text -> number without sign. Formats: 123, 3_000_000, 0xDEAD_BEEF, 0b1010_0101
The underscore is a separator and is skipped. Stops at the first invalid character.
$þBase = text, result in $work
```

### `Basic.CompareByteMini(keep base, keep temp, keep work, admin)`

*asm method*

```text
$þBase 1 keep, $þTemp 2 keep, rbx = number of characters to compare keep
```

### `Basic.CopyByteRegionCount(keep base, keep temp, keep value, keep work, focus counter, focus _)`

*asm method*

```text
Copies a byte block into another one until the stop character. Counts a given character that occurs in it
base = target, Temp = source, value = character to be counted, work = maximum total length
Counter = total bytes written, _ = number of characters found
```

### `Basic.Random(keep base, keep temp, focus counter)`

*asm method*

```text
Real hardware randomness (rdrand), not predictable: for keys, tokens, salt.
MIN = $base, MAX = $temp  ->  $counter = number from MIN to MAX (both included).
The range is formed with mul instead of div. The full 64-bit range (MIN = 0, MAX = 2^64-1) works too.
Changes: rax, rdx, r11.
```

### `Basic.RandomFast(keep base, keep temp, focus value, focus counter)`

*asm method* · Inline: `inline Basic.RandomFast_Inline()`

```text
Fast random numbers (xorshift64), about 5x faster than Random. NOT cryptographic.
MIN = $base, MAX = $temp  ->  $counter = number from MIN to MAX (both included).
$value (r8) = state, is preserved between the calls (do not overwrite).
  $value: 0   at the first call: start value from the time counter (rdtsc)
  $value: 42  fixed number: always the same sequence (for tests)
The state lives in the register of the caller, not in memory. Every thread and every power unit
therefore has its own, without a race.
Changes: rax, rdx, r11, $value.
```

```
$value: 0
loop ($work < N){
    prepare 0, 99
    call Basic.RandomFast(keep base, keep temp, focus value, focus counter)
    ...
}
```

### `Basic.RandomFast_Inline(_, keep base, keep temp, value, focus counter)`

*asm-Codeblock*

```text
Inline variant of RandomFast (without call/ret):  inline Basic.RandomFast_Inline(_, keep base, keep temp, value, focus counter)
Same effect as RandomFast. The register list at the call must be right: $value (state) and $counter (result) are also in the list of the calling method,
plus `_` (rax), because the block uses rax and rdx.
Example in a power block (needs `ibyt_power` in Main.ibyt; every register used in the block is in the power list): power: $slot ($base, $temp, $item, $index, $value, $counter){ ... inline Basic.RandomFast_Inline(_, keep base, keep temp, value, focus counter) ... }
```

### `Basic.GetCoreID(focus base)`

*asm method*

```text
Gives the CPU core the program is running on
Return $base
```

### `Basic.FillByte(keep base, keep work, keep value, keep _, admin)`

*asm method*

```text
FillByte: fills a memory area with one byte (rep stosb).
$pBase = target address, $work = number of bytes, $value = fill value (lowest byte)
All registers are kept (rax is saved via r11, rcx/rdi are scratch). Direction flag = forward.
Example:  prepare $pBase: buffer, $work: 256, $value: 0 call Basic.FillByte(keep base, keep work, keep value, keep _, admin)
```

### `Basic.ItoA(_, keep base, keep value, item, admin)`

*asm method*

```text
ItoA: writes a signed 64-bit number as decimal text with a terminating 0.
$value = number, $pBase = target buffer (at least 21 bytes: '-' + 19 digits + 0), return _ = length without the 0.
base and value are kept. The value -9223372036854775808 works.
Example:  prepare $pBase: buffer, $value: -45 call Basic.ItoA(_, keep base, keep value, item, admin)
```

### `Basic.GetByteRegionX(focus _, keep base, keep temp, keep work, focus counter, value, keep unit, xmm10, xmm11, xmm12)`

*method*

```text
GetByteRegionX: like GetByteRegion (copies from pTemp to pBase up to character $work, 0 or limit $unit),
but 16 bytes per step with xmm. in: pBase target, pTemp source, work character, unit limit. out: counter = count.
The source may be read up to 15 bytes past the end (Source is generously sized).
```




==================== BasicBare ====================
BasicBare

# BasicBare

**like Basic, but for ibyt_bare (no operating system, no syscalls).**

## Include

```
import <BasicBare.ibyt>
```

Call: `call BasicBare.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
All output goes to the screen (VGA text 80x25 at 0xB8000) and to the serial
port COM1 (port 0x3F8, 115200 8N1). Same method names as Basic:
Out, OutLine, Print, PrintChar, PrintInt, PrintFl, PrintFlSigned. New: PutChar, WriteBuf, SetColor, Clear.
The rest (CopyByteMini, CompareByteMini, AtoI, ItoA, ...) is taken over unchanged.
Usage:  import <BasicBare.ibyt>   and   call BasicBare.Print(keep base, item)
```

## Methods

### `BasicBare.PutChar(keep base, item, admin)`

*asm method*

```text
r14 = character (lowest byte). Writes to the screen and COM1. r14 is kept,
changes: rax, rcx, rdx, rsi, rdi, r11. Control characters: 10 (line break), 13, 9 (tab), 8 (backspace: cursor one cell back and delete the character), 7 and 27 are not shown.
```

### `BasicBare.WriteBuf(keep base, keep item)`

*asm method*

```text
rsi = pointer, rdx = length: writes the bytes (replaces write(1, rsi, rdx)). r14 is kept.
```

### `BasicBare.SetColor(keep work)`

*asm method*

```text
$work (rbx) = attribute: foreground in the lower, background in the upper nibble (e.g. 0x1F = white on blue)
```

Farbnamen: `BasicBare.Vga` (Black, Blue, Green, Cyan, Red, Magenta, Brown, LightGray, DarkGray, LightBlue, LightGreen, LightCyan,
LightRed, LightMagenta, Yellow, White = 0..15, order of the VGA palette, not that of the ANSI console `Console.Color`).

```
$work: BasicBare.Vga.Yellow                 // yellow on black
call BasicBare.SetColor(keep work)
```

### `BasicBare.Clear(_, admin)`

*asm method*

```text
clear the screen, write position top left
```

### `BasicBare.ShowCursor(_)`

*asm method*

```text
Moves the blinking hardware cursor of the screen to the write position. PutChar does not call this itself
(4 port accesses per character would be a waste): call it before waiting for input.
Changes: rax, rcx, rdx.
```

### `BasicBare.Out(_, item)`

*asm method*  ·  Preparation: `prepare r11`

```text
r11 = pointer to the 0-terminated string, without control-character translation (Print does that)
```

### `BasicBare.OutLine(keep base, item)`

*asm method*  ·  Preparation: `prepare r11`

```text
r11 = pointer to the 0-terminated string (like Out), then a line break is written
No control-character translation (Print does that)
```

### `BasicBare.Print(keep base, item)`

*asm method*

```text
$pBase must point to a 0-terminated string
Escapes (\n \t \r \e \a \\ \xHH) are converted by the compiler when it translates the string; Print writes the bytes unchanged.
```

### `BasicBare.PrintChar(_)`

*asm method*

```text
$base (r14) = character (lowest byte). r14 is kept, changes: rax, rcx, rdx, rsi, rdi, r11
```

### `BasicBare.PrintInt(keep base, item)`

*asm method*

```text
PrintInt: writes $base as a signed decimal number to standard output, without line break. $base is kept.
Example:  $base@Number: -45  prepare $base@Number  call BasicBare.PrintInt(keep base, item)
```

### `BasicBare.PrintHex(keep base, item)`

*asm method*

```text
PrintHex: writes $base as a hex number with prefix 0x, capital letters, without leading zeros (0 gives 0x0).
Example:  prepare $base: 31500 call BasicBare.PrintHex(keep base, item)   gives   0x7B0C
```

### `BasicBare.PrintHexFix(keep base, keep work, item)`

*asm method*

```text
PrintHexFix: like PrintHex, but with a fixed number of digits $work (1 to 16), padded with zeros at the front.
Values that are too large are cut off at the front. Example:  prepare $base: 31500, $work: 8 call BasicBare.PrintHexFix(keep base, keep work, item)   gives   0x00007B0C
```

### `BasicBare.PrintFl(_, base, item, admin)`

*asm method*  ·  Preparation: `prepare r11`

```text
PrintFl: writes a fixed-point number. $base = value (read as unsigned), r11 = decimal places (0..60): the value is divided by 10^r11.
Carry = 1: r11 was greater than 60, nothing was written. Changes: rax, rcx, rdx, rsi, rdi, r11.
```

### `BasicBare.PrintFlSigned(_, base, item)`

*asm method*  ·  Preparation: `prepare r11`

```text
PrintFlSigned: like PrintFl, but $base is read as a signed number (negative values get a '-' in front).
```

### `BasicBare.CopyByteMini(keep base, keep temp, keep work, item, admin)`

*asm method*

```text
r14 = destination, r15 = source, rbx = length
```

### `BasicBare.GetByteRegion(_, keep base, keep temp, focus work, focus counter, item, admin)`

*asm method*  ·  Preparation: `prepare r11 // Maximal Lesezeichen`

```text
Base target, Temp source, Counter counts, work = character
```

### `BasicBare.GetByteRegionMulti(_, keep base, keep temp, keep work, keep value, focus counter, item)`

*asm method*  ·  Preparation: `prepare rcx`

```text
GetByteRegionMulti: copies bytes from $temp (source) to $base (target) until one of the characters in $value (stop characters, 0-terminated text) occurs, the source ends (0) or $work bytes are copied.
Result: $counter = number of copied bytes.
```

### `BasicBare.HashStringMini(keep base, focus work, focus value)`

*asm method*

```text
r14 - $þBase , out $result
```

### `BasicBare.HashString(keep base, focus value)`

*asm method*

```text
══════════════════════════════════════════════════════
HashString — fast hash (h = h*31 + byte) for names, simple and without loading a constant
in:  r14 ($pBase) = pointer to the text (0-terminated), r8 ($value) = start value (seed)
out: r8 ($value)  = Hash (64 Bit)
changes: rax, r11, r8
There are two variants: HashString (call) and HashString_Inline (inline, without call/ret)
══════════════════════════════════════════════════════
```

### `BasicBare.HashString_Inline`

*asm-Codeblock*

```text
Inline variant of HashString:  inline Basic.HashString_Inline()
```

### `BasicBare.HashStringMini_Inline`

*asm-Codeblock*

```text
Inline variant of HashStringMini (without call/ret):  inline Basic.HashStringMini_Inline()
r14 = pointer to the name (0-terminated), result in rbx. Changes: rax, rbx, r8, r11
```

### `BasicBare.HashStringHW(keep base, keep work)`

*asm method*

```text
══════════════════════════════════════════════════════
$HashStringHW — Hardware-beschleunigter Hash via CRC32
$base (r14) = pointer to the string, $work (rbx) = length
Result: rax
══════════════════════════════════════════════════════
```

### `BasicBare.IsDigit(keep base)`

*asm method*

```text
r14, $þBase
```

### `BasicBare.AtoI(_, keep base, focus work)`

*asm method*

```text
Text -> number without sign. Formats: 123, 3_000_000, 0xDEAD_BEEF, 0b1010_0101
The underscore is a separator and is skipped. Stops at the first invalid character.
$þBase = text, result in $work
```

### `BasicBare.CompareByteMini(keep base, keep temp, keep work, admin)`

*asm method*

```text
$þBase 1 keep, $þTemp 2 keep, rbx = number of characters to compare keep
```

### `BasicBare.CopyByteRegionCount(keep base, keep temp, keep value, keep work, focus counter, focus _)`

*asm method*

```text
Copies a byte block into another one until the stop character. Counts a given character that occurs in it
base = target, Temp = source, value = character to be counted, work = maximum total length
Counter = total bytes written, _ = number of characters found
```

### `BasicBare.Random(keep base, keep temp, focus counter)`

*asm method*

```text
Real hardware randomness (rdrand), not predictable. The CPU must support rdrand.
MIN = $base, MAX = $temp  ->  $counter = number from MIN to MAX (both included).
The range is formed with mul instead of div. The full 64-bit range (MIN = 0, MAX = 2^64-1) works too.
Changes: rax, rdx, r11.
```

### `BasicBare.RandomFast(keep base, keep temp, focus value, focus counter)`

*asm method* · Inline: `inline BasicBare.RandomFast_Inline(_, keep base, keep temp, value, focus counter)`

```text
Fast random numbers (xorshift64), about 5x faster than Random. NOT cryptographic.
MIN = $base, MAX = $temp  ->  $counter = number from MIN to MAX (both included).
$value (r8) = state, is preserved between the calls (do not overwrite).
  $value: 0   at the first call: start value from the time counter (rdtsc)
  $value: 42  fixed number: always the same sequence (for tests)
Changes: rax, rdx, r11, $value.
```

### `BasicBare.RandomFast_Inline(_, keep base, keep temp, value, focus counter)`

*asm-Codeblock*

```text
Inline variant of RandomFast (without call/ret). The register list at the call must be right.
```

### `BasicBare.GetCoreID(focus base)`

*asm method*

```text
Gives the CPU core the program is running on
Return $base
```

### `BasicBare.FillByte(keep base, keep work, keep value, keep _, admin)`

*asm method*

```text
FillByte: fills a memory area with one byte (rep stosb).
$pBase = target address, $work = number of bytes, $value = fill value (lowest byte)
All registers are kept (rax is saved via r11, rcx/rdi are scratch). Direction flag = forward.
Example:  prepare $pBase: buffer, $work: 256, $value: 0 call Basic.FillByte(keep base, keep work, keep value, keep _, admin)
```

### `BasicBare.ItoA(_, keep base, keep value, item, admin)`

*asm method*

```text
ItoA: writes a signed 64-bit number as decimal text with a terminating 0.
$value = number, $pBase = target buffer (at least 21 bytes: '-' + 19 digits + 0), return _ = length without the 0.
base and value are kept. The value -9223372036854775808 works.
Example:  prepare $pBase: buffer, $value: -45 call Basic.ItoA(_, keep base, keep value, item, admin)
```

## Example

```
ibyt_bare
import <BasicBare.ibyt>

Start{
    $pBase@Text: "Hello ibytBMS\n"
    prepare $base@Text
    call BasicBare.Print(keep base, item)

    $base@Number: 42
    prepare $base@Number
    call BasicBare.PrintInt(keep base, item)
}
```



==================== Bios ====================
Bios

# Bios

**arbitrary BIOS calls (INT n) from 64-bit mode (only with ibyt_bare and ibyt_app).**

## Include

```
import <Bios.ibyt>
```

Call: `call Bios.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Purpose:    The BIOS offers many services (graphics card INT 10h, disks INT 13h, clock INT 1Ah, ...), but only in 16-bit mode.
            Bios switches back to real mode for a moment, calls the interrupt and returns to 64-bit mode.
            Vbe uses it for the graphics mode, Disk for the disks.
Method:     The switching code is in library/BiosThunk.inc (ibyt_bare: in the start stage, ibyt_app: the compiler adds it
            to the program). The registers are in a block that you set with Put and read with Get. Every call
            switches the CPU twice: it is slow (milliseconds), but that does not matter for settings like the graphics mode.
Registers:  number 0 eax, 1 ebx, 2 ecx, 3 edx, 4 esi, 5 edi, 6 ebp (32 bits each), 7 es, 8 ds (16 bits each, segments).
Usage:      call Bios.Clear(_, admin)                          all registers to 0 (call first)
            prepare $base: number, $work: value call Bios.Put(keep base, keep work)
            prepare $base: number call Bios.Get(keep base, focus counter)            → $counter = value
            prepare $base: 0x10 call Bios.Int(keep base)              → Carry = carry flag of the BIOS after the call
            call Bios.Buffer(focus counter)                         → $counter = 0x70000 (64 KiB exchange buffer below 1 MiB)
            Example (set text mode 80x25):  call Bios.Clear(_, admin)  prepare $base: 0, $work: 3 call Bios.Put(keep base, keep work)  $base: 0x10  call Bios.Int(keep base)
Notes:      Pointers that the BIOS receives or returns are real-mode addresses segment:offset below 1 MiB. The buffer at
            0x70000 has segment 0x7000, offset 0..65535; a program puts data for the BIOS there (es = 0x7000, edi = 0) and
            reads answers from there. Disk and Vbe use the same buffer. During the call interrupts are off (except
            briefly in the BIOS), the keyboard is blocked, a key press stays in the controller. Changes the
            Register rax, rcx, rdx, rsi, rdi, r11 (Bios.Int).
```

## Methods

### `Bios.Clear(_, admin)`

*asm method*

```text
Clear: all registers of the block to 0. Changes: rax, rcx, rdi.
```

### `Bios.Put(keep base, keep work)`

*asm method*

```text
Put: $base = register number (0..8), $work = value. Numbers outside of 0..8 are ignored. Changes: nothing.
```

### `Bios.Get(keep base, focus counter)`

*asm method*

```text
Get: $base = register number (0..8) → $counter (r12) = value (number outside: 0). Changes: only r12.
```

### `Bios.Int(keep base)`

*asm method*

```text
Int: $base = interrupt number (for example 0x10) → calls the BIOS with the registers of the block, writes the answers
back. Carry = 1: the BIOS has set the carry flag (an error for most services). Changes: rax, rcx, rdx, rsi, rdi, r11.
```

### `Bios.Buffer(focus counter)`

*asm method*

```text
Buffer: → $counter (r12) = 0x70000, start of the 64 KiB exchange buffer below 1 MiB (segment 0x7000). Changes: only r12.
```

## Example

```
ibyt_bare
import <BasicBare.ibyt>
import <Bios.ibyt>

Start{
    // set text mode 80x25: INT 10h, AH = 0, AL = 3
    call Bios.Clear(_, admin)                         // all register values to 0
    $base@Register: 0                                 // number 0 = eax
    $work@Value: 3
    prepare $base@Register, $work@Value
    call Bios.Put(keep base, keep work)
    $base@Interrupt: 0x10
    prepare $base@Interrupt
    call Bios.Int(keep base)

    $pBase@Text: "text mode set\n"
    prepare $base@Text
    call BasicBare.Print(keep base, item)
}
```



==================== BiosThunk ====================


==================== Bms ====================
Bms — files and information from ibytBMS (ibyt_app only)

# Bms — files and information from ibytBMS (ibyt_app only)

An app runs under ibytBMS. ibytBMS already knows the drive, the partition and the file system the app was started from. `Bms` hands that on: the app reads and writes files **without** bringing `Disk`, `Fat`, `ExFat`, `Ntfs`, `FatWrite` or `Usb` along. Nothing here is a must: an app may still use the hardware itself.

Needs `ibyt_app` and ibytBMS 0.41 or later. Design: Ibyt-187.

## How it works

ibytBMS writes a table of entry points at 0x4D00 before it starts the app: the marker `IBMS`, the version of the interface, the number of entries, then 8 bytes per entry. Every method of `Bms` reads its entry and jumps to it. The numbers of the entries never change, new ones are only added at the end. An app built today therefore runs under later ibytBMS versions.

Without ibytBMS (no table) or with an entry that does not exist, a method ends with Carry = 0 and error 99.

## Information

```
call Bms.Present(_)                  → Carry = 1: ibytBMS is there and has the table
call Bms.Version(focus counter)      → $counter = version of the interface (1)
call Bms.RamMax(focus counter)       → $counter = bytes of RAM this app can take at most
```

`RamMax` is about what `Ram.All` hands to the heap: all usable RAM from the start of the free memory (behind the program) to the end of every area of the memory map.

## Files

One partition is mounted: the one the app was started from (`run 1.1:/t.app` → drive 1, partition 1). One file and one folder can be open at a time.

```
prepare $pBase: "/data/note.txt" call Bms.Open(keep base, keep work, keep temp, focus counter, item)
        → Carry = 1: $counter = size. Carry = 0: $counter = error
prepare $pTemp: buffer, $work: count call Bms.Read(keep base, keep work, keep temp, focus value, focus unit, focus counter, item, admin)
        → Carry = 1: $counter = bytes read (0 at the end)
prepare $base: position call Bms.Seek(keep base, focus counter)     → $counter = new position
call Bms.Size(focus counter)                                         → $counter = size of the open file

prepare $pBase: "/data" call Bms.DirOpen(keep base, keep work, keep temp, focus counter, item)
call Bms.DirNext(keep base, keep work, keep temp, focus value, focus unit, focus counter)
        → Carry = 1: $counter = size, $value = first cluster, $unit = attributes (bit 4 folder, bit 0 read only)
call Bms.Name(focus base)            → $pBase = name of the last entry (0-terminated)
call Bms.Label(focus base)           → $pBase = name of the drive

prepare $pBase: path, $pTemp: data, $work: bytes call Bms.Save(keep base, keep work, keep temp, keep value, keep unit, focus counter, item, admin)
prepare $pBase: path call Bms.Delete(keep base, keep work, keep temp, keep value, keep unit, focus counter, item)
prepare $pBase: path call Bms.Mkdir(keep base, keep work, keep temp, keep value, keep unit, focus counter, item, admin)
```

`Open`, `Read`, `Seek`, `Size`, `DirOpen`, `DirNext`, `Name` and `Label` work on FAT, exFAT and NTFS. `Save`, `Delete` and `Mkdir` work only on FAT; on exFAT and NTFS they end with Carry = 0 and error 16. After `Save`, `Delete` and `Mkdir` no file and no folder is open any more.

## Errors

Like `Fat` and `FatWrite`: 1 read error, 2 not found, 3 wrong kind (file instead of folder or the other way round), 8 nothing mounted or no file open, 9 cluster chain damaged, 10 disk full, 11 write error, 12 folder full, 13 name not allowed, 14 write-protected, 15 short name taken, 30 exFAT or NTFS could not be mounted.

New: **16** this drive is read only (exFAT, NTFS), **99** no ibytBMS or no such entry.

## Notes

- Paths with `/` or `\`, upper and lower case do not matter. Buffers must be below 1 GiB.
- The methods change only their output registers and rax, rcx, rdx, rsi, rdi, r11.
- An app started from a program directory of ibytBMS (not from a FAT path) has nothing mounted; `Bms.Open` then gives an error.
- **Use `Bms` or `Disk`, not both.** An app that imports `Disk` (also through `Fat`, `FatWrite`, `ExFat` or `Ntfs`) copies its own BIOS call to 0x8000 and overwrites a part of ibytBMS. The `Bms` entries stop working then.
- Not yet tested on real hardware.

## Test

`bmstest` (FAT): writes `/BMSTEST.TXT`, opens, reads, seeks, makes a folder, lists the root, opens a missing file (error 2), deletes both, and checks that the file is gone. `bmsro` (exFAT and NTFS): reads `/small.txt`, lists the root, and checks that Save, Delete and Mkdir are refused with error 16. All checks pass in QEMU (512 MiB); `fsck.fat` finds no error afterwards.



==================== BootBare ====================


==================== Build ====================
Build

# Build

**starts nasm and ld automatically**

## Include

```
import <Build.ibyt>
```

Call: `call Build.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Call after the .asm file is completely written and CLOSED
(flush the buffer, close the file — otherwise nasm sees half a file):
  prepare $pBase: <pointer to "name.asm">     // null-terminated
  prepare $pTemp: <pointer to "name">         // null-terminated, name of the program
  call Build.Run(keep base, keep work, keep temp, keep value, keep unit, keep counter, keep item, keep admin)
  if_flag carry{ ... }       // carry = program was created
  if_flag not_carry{ ... }   // error, the detailed message is already on stderr
Flow:     read PATH (/proc/self/environ) -> find nasm and ld ->
          nasm -f elf64 -o name.o name.asm -> ld -n -s -o name name.o -> delete name.o
          (with `extern "…"` in the program: ld -s -o name name.o -dynamic-linker … -L… -l:<library>, without -n)
If nasm or ld is missing, the message explains what is missing and how to install it.
The .asm file is always kept.
All ibyt registers are kept (only rax, rcx, rdx, rsi, rdi, r11 are changed).
Adapt the texts "asm_only" in the messages to the real name of the directive.
`Build.pLibs` (pointer to the names, each 0-terminated) and `Build.buildPub8.LibCount` (count) are filled by the compiler from the `extern` lines; count > 0 = link dynamically.
1 = ibyt_bare: nasm -f bin instead of elf64, no ld, result <name>.img;  2 = ibyt_app: like 1, result <name>.app
```

## Methods

### `Build.Fail(_, admin)`

*asm method*

```text
Build.Fail — ends the compiler at once with exit code 1 (call it when Build.Run reports an error)
```

### `Build.Run(keep base, keep work, keep temp, keep value, keep unit, keep counter, keep item, keep admin)`

*asm method*

```text
Build.Run: starts nasm and ld. $base = name of the .asm file (0-terminated), $temp = name of the program (0-terminated).
Carry = 1: program created. Carry = 0: error (the message is already on stderr). All ibyt registers are kept.
```

## Example

```
import <Basic.ibyt>
import <Build.ibyt>

Start{
    // hello.asm is completely written and closed in the current folder; this produces the program "hello"
    $pBase@AsmName: "hello.asm"
    $pTemp@Name: "hello"
    prepare $base@AsmName, $temp@Name
    call Build.Run(keep base, keep work, keep temp, keep value, keep unit, keep counter, keep item, keep admin)
    goto_flag not_carry Failed
    $pBase@Text: "hello is ready\n"
    prepare $base@Text
    call Basic.Print(keep base, item, admin)
    exit

    ->Failed->
        $pBase@Text: "Error: message is on stderr\n"
        prepare $base@Text
        call Basic.Print(keep base, item, admin)
}
```



==================== Clock ====================
Clock

# Clock

**Time, speaker and randomness for BareMetal games, plus the CPU time stamp counter (only with ibyt_bare and ibyt_app).**

## Import

```
import <Clock.ibyt>
```

## Overview

```text
Time:     The PIT counter (channel 0, 1.193182 MHz) runs 65536 ticks per cycle. Ms reads it and adds up the difference to the
          last read. Ms must be called at least every 50 ms (in every game loop).
Sound:    PC speaker (PIT channel 2, port 0x61). Tone puts a tone into a queue (15 places), Pump plays it.
          Without a speaker (some laptops) it stays silent, the game keeps running.
Random:   xorshift, start value from the TSC.
```

## Methods

```text
call Clock.Init(_)                         Time to 0, mix the random generator, speaker off. Once at the start.
call Clock.Ms(_)                          _ = milliseconds since Init.
call Clock.Rand(keep base, focus counter) $base = n  →  $counter = number 0 .. n-1 (n = 0 returns 0).
call Clock.Tone(keep base, keep work)   $base = frequency in Hz (0 = pause), $work = duration in ms. Full → the tone is discarded.
call Clock.Pump(keep base)                         Call every round: ends expired tones, starts the next one.
call Clock.Silence(_)                      Speaker off, empty the queue. Call before ending.
call Clock.Tsc(focus counter)             $counter = CPU time stamp counter (rdtsc).
call Clock.TscMhz(focus counter)          $counter = TSC ticks per microsecond, measured against the PIT (about 50 ms), 0 if not measurable. Needs no Init.
```

## Example

```
ibyt_bare
import <BasicBare.ibyt>
import <Clock.ibyt>

Start{
    call Clock.Init(_)

    ->Loop->
        call Clock.Pump(keep base)
        call Clock.Ms(_)
        // ... game ...
        $base@Limit: 7
        prepare $base@Limit
        call Clock.Rand(keep base, focus counter)   // $counter = 0..6
        goto Loop↑
}
```

Example in practice: `apps_bare/tetris`.

## Pitfall

A text pointer (`$pBase: "SCORE "`) was lost in Tetris as soon as code using `$base` ran in between (character methods overwrite registers).
So set a pointer only immediately before the call that needs it, and do not hold it across other calls.



==================== Console ====================
Console

# Console

**the standard module for text in the terminal (Linux): clear the screen, set the cursor, colors, read lines, single keys without waiting.**

## Include

```
import <Console.ibyt>
```

Call: `call Console.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
For games with dot graphics and sprites there is ConsoleGfx. What both need is in both (copies with their own state):
always call RawOn and RawOff from the same module.
```

## Methods

### `Console.Clear(base, item, admin)`

*method*

```text
Clears the whole screen and puts the cursor at the top left.
```

### `Console.SetCursor(base, keep temp, work, index, slot, item, admin)`

*method*

```text
SetCursor: puts the cursor at column $base and row $temp (the top left corner is 0, 0).
```

### `Console.Sleep(keep base, item, admin)`

*asm method*

```text
in: r14 = milliseconds
```

### `Console.RawOn(_, item, admin)`

*asm method*

```text
Set the terminal to "immediate, no echo, no waiting".
out: Carry = 1 ok, Carry = 0 (stdin is not a terminal)
changes: rax, rcx, rdx, rsi, rdi, r11
```

### `Console.RawOff(_, item, admin)`

*asm method*

```text
Restore the terminal. ALWAYS call at the end of the program!
changes: rax, rcx, rdx, rsi, rdi, r11
```

### `Console.GetKey(focus base, item, admin)`

*asm method*

```text
Get one key, does not wait.
out: Carry = 1 -> key in r14 ($base), Carry = 0 -> no key
     character = ASCII value, arrows: 128 up, 129 down, 130 right, 131 left
changes: rax, rcx, rdx, rsi, rdi, r11, r14
```

### `Console.ReadLine(focus base, focus counter, item, admin)`

*asm method*

```text
Reads exactly ONE line from standard input (keyboard or pipe). What was already read behind it
stays in the buffer for the next call (so two lines in a row also work from a pipe).
out: $pBase = text (null-terminated, without Enter and without CR), $counter = length
Carry = line read; no carry = end of input (Ctrl+D) or error
A line without a line end at the end of the file counts as a line. Longer than 255 characters: it is split into pieces of 255.
```

### `Console.CursorOff(_, item, admin)`

*asm method*

```text
CursorOff: hides the cursor.
```

### `Console.CursorOn(_, item, admin)`

*asm method*

```text
CursorOn: shows the cursor again.
```

### `Console.UpdateSize(_, item, admin)`

*asm method*

```text
UpdateSize: reads the size of the terminal into Columns and Rows.
out: carry = 1 ok, carry = 0 (no terminal): the values stay at 80 x 24
```

### `Console.NumberToCharMini(base, counter, admin)`

*asm method*  ·  Preparation: `prepare rax`

```text
rax = number/input, $counter = length
Turns the number 100 into a string 1 0 0, that is 3 characters
$þBase pointer to the string
```

### `Console.SetForeground(keep base, admin)`

*asm method*

```text
SetForeground: sets the text color. $base = color 0..255 (for example Color.Red)
```

### `Console.SetBackground(keep base, admin)`

*asm method*

```text
SetBackground: sets the background color. $base = color 0..255
```

### `Console.ResetColor(_, item, admin)`

*asm method*

```text
ResetColor: restore the default colors of the terminal
```

### `Console.AddBuf(keep base, item)`

*asm method*

```text
Buffered output: collects text in the buffer (8192 bytes) instead of writing at once (like IO.AddBuf).
in: r14 ($pBase) = pointer to text (null-terminated). r14 is preserved.
changes: rax, rcx, rdx, rsi, rdi, r11
If the buffer is full, it is written by itself; texts over 8192 bytes work too.
```

### `Console.AddBufInt(keep base, focus unit, item)`

*asm method*

```text
Appends a number (int64, signed) as a decimal number to the buffer.
in: r14 ($base) = number. r14 is preserved.
changes: rax, rcx, rdx, rsi, rdi, r9, r11
```

### `Console.AddBufChar(keep base, item)`

*asm method*

```text
Appends a character to the buffer.
in: r14b ($base) = character. r14 is preserved.
changes: rax, rcx, rdx, rsi, rdi, r11
```

### `Console.SetBuf(_, item, admin)`

*asm method*

```text
Writes the collected text to the screen (stdout) with one syscall and empties the buffer. Without content nothing happens.
changes: rax, rcx, rdx, rsi, rdi, r11
```

#### Rules for buffered output

```text
- All other outputs of Console (Clear, SetCursor, CursorOn/Off, colors) and Sleep, GetKey, ReadLine empty the buffer beforehand
  by themselves: the order is right, and a prompt is visible before ReadLine waits.
- Basic.Print, Basic.PrintInt and so on, by contrast, write at once and appear BEFORE buffer content that has not been flushed yet.
  With mixed use call Console.SetBuf beforehand.
- Always call Console.SetBuf at the end of the program, otherwise the rest in the buffer is lost.
- Example (output of a picture with many small parts, one syscall instead of hundreds):
      prepare $pBase: "Value: " call Console.AddBuf(keep base, item)
      prepare $base: $index call Console.AddBufInt(keep base, focus unit, item)
      prepare $base: 10 call Console.AddBufChar(keep base, item)
      call Console.SetBuf(_, item, admin)
- ConsoleGfx has its own state and does not (yet) have these methods.
```

## Example

```
import <Basic.ibyt>
import <Console.ibyt>

Start{
    call Console.Clear(base, item, admin)

    // cursor to column 5, row 3
    $base@Column: 5
    $temp@Row: 3
    prepare $base@Column, $temp@Row
    call Console.SetCursor(base, keep temp, work, index, slot, item, admin)

    // green text, then restore the standard colors
    $base@Color: Console.Color.Green
    prepare $base@Color
    call Console.SetForeground(keep base, admin)

    $pBase@Text: "Hello terminal"
    prepare $base@Text
    call Console.AddBuf(keep base, item)
    call Console.SetBuf(_, item, admin)

    call Console.ResetColor(_, item, admin)
}
```



==================== ConsoleGfx ====================
ConsoleGfx

# ConsoleGfx

**Console games: dot graphics (one dot = 2 characters wide), sprites with frame sequences, drawing tools, collision, keyboard without waiting.**

## Include

```
import <ConsoleGfx.ibyt>
```

Call: `call ConsoleGfx.Method(...)`. The register lists are given at the methods below; `prepare` lines with names are in the source text before each method.

## Overview

```text
Meant for games and animations in the terminal. Everyday things (text, reading lines, colors) are in Console.
What is in both modules (Clear, SetCursor, CursorOn/Off, RawOn/RawOff, GetKey, UpdateSize, Sleep, Color, KEY_*)
is a copy here, so that a game only needs ConsoleGfx. The copies each have their own state:
always call RawOn and RawOff from the same module. UpdateSize measures in dots here (Width = columns / 2, Height = rows - 1).
Dot coordinates are 0-based. A dot is a cell with 2 spaces in the background color.
```

The module needs a terminal (`needs not ibyt_bare`).

## Typical flow

```text
call ConsoleGfx.RawOn(=)             terminal to "immediate, without echo"
call ConsoleGfx.CursorOff(=)
call ConsoleGfx.Fit(_, keep base, keep temp, keep work, keep value)             measure the size
... draw (SetPoint, DrawSprite, Line, ...), keys with GetKey, pauses with Sleep ...
call ConsoleGfx.CursorOn(=)
call ConsoleGfx.RawOff(=)            ALWAYS at the end
```

For calm pictures: `BufferOn`, then draw, then `Present` (see frame buffer). For games with many changes: `ShadowOn` (see shadow buffer).

## Data and defines

**`consoleGfxPub64`** (publicly readable): `Width` (width in dots, default 40), `Height` (height in rows, default 20), `Contact` (result of the collider, bits), `HitSprite` (sprite that was hit, -1 = none). `UpdateSize` and `Fit` set Width and Height.

**Keys** (`GetKey`): `KEY_UP` 128, `KEY_DOWN` 129, `KEY_RIGHT` 130, `KEY_LEFT` 131; otherwise the ASCII value.

**Anchors** (for `DrawAdjust`, `PlaceSprite`): horizontal `LEFT` 0, `HCENTER` 1, `RIGHT` 2; vertical `TOP` 0, `VMIDDLE` 4, `BOTTOM` 8. Ready-made: `TOP_LEFT` 0, `TOP_CENTER` 1, `TOP_RIGHT` 2, `MIDDLE_LEFT` 4, `CENTER` 5, `MIDDLE_RIGHT` 6, `BOTTOM_LEFT` 8, `BOTTOM_CENTER` 9, `BOTTOM_RIGHT` 10.

**Colors** (`enum Color`, 0 to 15): Black, Red, Green, Yellow, Blue, Magenta, Cyan, White, Gray, BrightRed, BrightGreen, BrightYellow, BrightBlue, BrightMagenta, BrightCyan, BrightWhite.

**Sprites:** `SPRITE_MAX` = 32 (number 0 to 31), every sprite has `SPRITE_FRAMES` = 5 frames (0 to 4), every frame up to 10 rows x 30 columns. `SPRITE_IMAGES` = `SPRITE_MAX * SPRITE_FRAMES` (160), `SPRITE_BYTES` = `SPRITE_IMAGES * 300`. Numbers from `SPRITE_MAX` up are rejected by `BuildSprite`, `BuildFrame`, `DrawSprite`, `ClearSprite`, `MoveSprite`, `PlaceSprite`, `SetFrame`, `SetCycle`, `NextFrame` and `MoveAnim` with Carry = 0.

**Hit bits** (`Contact`): `HIT_LEFT` 1, `HIT_RIGHT` 2, `HIT_TOP` 4, `HIT_BOTTOM` 8.

**Buffers:** `OUT_MAX` = 32768 bytes (frame buffer). Shadow buffer: `FRAME_COLS` = 512 columns, `FRAME_ROWS` = 128 rows, `FRAME_BYTES` = `FRAME_COLS * 256`, `FRAME_QWORDS` = `FRAME_COLS * 32`.

## Terminal and keyboard

### `ConsoleGfx.RawOn(_, item, admin)`

*asm method*

```text
Set the terminal to "immediate, no echo, no waiting".
out: Carry = 1 ok, Carry = 0 (stdin is not a terminal)
changes: rax, rcx, rdx, rsi, rdi, r11
```

### `ConsoleGfx.RawOff(_, item, admin)`

*asm method*

```text
Restore the terminal. ALWAYS call at the end of the program!
Writes out a full frame buffer beforehand.
changes: rax, rcx, rdx, rsi, rdi, r11
```

### `ConsoleGfx.GetKey(focus base, item, admin)`

*asm method*

```text
Get one key, does not wait.
out: Carry = 1 -> key in r14 ($base), Carry = 0 -> no key
     character = ASCII value, arrows: 128 up, 129 down, 130 right, 131 left
changes: rax, rcx, rdx, rsi, rdi, r11, r14
```

### `ConsoleGfx.Sleep(keep base, item, admin)`

*asm method*

```text
Pause. prepare $base@Milliseconds
in: r14 = milliseconds
A full frame buffer is written beforehand.
```

### `ConsoleGfx.UpdateSize(_, item, keep admin)`

*asm method*

```text
Measures the terminal and sets consoleGfxPub64.Width (columns / 2) and Height (rows - 1).
```

### `ConsoleGfx.Fit(_, keep base, keep temp, keep work, keep value)`

*asm method*

```text
Measures the terminal (UpdateSize), checks the minimum size and cuts to the maximum size.
prepare $base@MinWidth, $temp@MinHeight, $work@MaxWidth, $value@MaxHeight
in:  $base = min. width, $temp = min. height, $work = max. width, $value = max. height (in dots; 0 = unlimited)
out: Carry = terminal measured and large enough; Width / Height are then set
```

### `ConsoleGfx.CursorOff(_, item, admin)` / `ConsoleGfx.CursorOn(_, item, admin)`

*asm methods*

```text
Hide / show the cursor again. In the frame buffer the output is collected.
```

## Screen, dots, color

### `ConsoleGfx.Clear(base, item, admin)`

*method*

```text
Clears the whole screen and puts the cursor at the top left.
```

### `ConsoleGfx.SetCursor(base, keep temp, work, index, slot, item, admin)`

*method*

```text
Sets the text cursor. prepare $base@Column, $temp@Row
```

### `ConsoleGfx.SetPointColor(keep base)`

*method*

```text
Remembers the color for the following dots (nothing is drawn). prepare $base@Color
```

### `ConsoleGfx.SetPoint(base, keep temp, index, counter, slot, item, admin)`

*method*

```text
Sets a dot in the current dot color.
prepare $base@X, $temp@Y
in: $base = x, $temp = y  (point coordinates, 0-based)
Destroys $index, $counter and $slot (Plot spares them).
```

### `ConsoleGfx.MovePoint(focus base, keep temp, focus value, focus unit, focus counter, item, admin)`

*asm method*

```text
Moves the current dot (erases the old one, draws the new one).
prepare $base@Dx, $temp@Dy
in:  r14 = dx, r15 = dy (-1 / 0 / +1)
out: Carry = 1 moved, Carry = 0 blocked (edge)
```

### `ConsoleGfx.ClearPoint(focus base, focus counter, item, admin)`

*asm method*

```text
Erases the current dot.
```

### `ConsoleGfx.DrawRow(_, base, temp, index, counter, slot, item, admin, xmm2)`

*method*

```text
Draws a row from text: '#' = dot.
prepare $base@Row, $temp@Y
in: $pBase = row (23 characters, '#' = dot), $temp = y position relative to OffY
```

### `ConsoleGfx.DrawAdjust(_, keep base, keep temp, keep work)`

*asm method*

```text
Sets OffX/OffY so that an object of size $temp x $work lies at the position $base.
prepare $base@Anchor, $temp@Width, $work@Height
in:  $base = position (TOP_LEFT ... BOTTOM_RIGHT, see anchors), $temp = width in dots, $work = height in rows
out: OffX, OffY (top left); needs UpdateSize (Width, Height)
```

### `ConsoleGfx.Plot(_, keep base, keep temp, keep work)`

*asm method*

```text
Sets a dot in color $work. The color then stays the current dot color (like SetPointColor).
Does not destroy $index, $counter and $slot, unlike SetPoint.
prepare $base@X, $temp@Y, $work@Color
in: $base = x, $temp = y, $work = color   out: Carry = in the field
```

### `ConsoleGfx.Erase(_, keep base, keep temp)`

*asm method*

```text
Erases a dot (empty field, terminal background). Spares $index, $counter and $slot.
prepare $base@X, $temp@Y
in: $base = x, $temp = y   out: Carry = in the field
```

### `ConsoleGfx.GetPoint(_, keep base, keep temp)`

*asm method*

```text
Color of the dot (x, y). Needs TrackOn or ShadowOn.
prepare $base@X, $temp@Y
in: $base = x, $temp = y   out: _ = color, Carry = dot set (no Carry: empty / outside)
```

## Lines and areas

All three draw in the color of `SetPointColor` and clip at the edge.

### `ConsoleGfx.Line(_, keep base, keep temp, keep work, keep value, keep peta)`

*asm method*

```text
Line.  prepare $base@X0, $temp@Y0, $work@X1, $value@Y1
in: $base = x0, $temp = y0, $work = x1, $value = y1
```

### `ConsoleGfx.Rect(_, keep base, keep temp, keep work, keep value)`

*asm method*

```text
Rectangle, outline only.  prepare $base@X, $temp@Y, $work@Width, $value@Height
in: $base = x, $temp = y, $work = width, $value = height
```

### `ConsoleGfx.FillRect(_, keep base, keep temp, keep work, keep value, keep peta)`

*asm method*

```text
Filled rectangle.  prepare $base@X, $temp@Y, $work@Width, $value@Height
in: $base = x, $temp = y, $work = width, $value = height
```

## Sprites

A sprite is built row by row from text: `.` = transparent, `#` = dot color, `1`-`9` and `a`-`f` = colors 1 to 15. It has up to 5 frames; what is drawn, moved and used by the collider is always the **current** frame (frame 0 first). The frames may have different sizes.

### `ConsoleGfx.BuildSprite(_, keep base, keep temp, keep work)`

*asm method*

```text
Builds a row of frame 0. prepare $base@Row, $temp@Line, $work@Sprite
in:  $base = row as text, $temp = row number 0..9, $work = sprite number 0 .. SPRITE_MAX - 1 (32)
out: Carry = valid; SpriteW/SpriteH grow with it; row 0 begins a new sprite
```

### `ConsoleGfx.BuildFrame(_, keep base, keep temp, keep work, keep value, item, keep admin)`

*asm method*

```text
Like BuildSprite, but for frame $value (0 .. 4) of the sprite $work. Row 0 begins a new frame.
prepare $base@Row, $temp@Line, $work@Sprite, $value@Frame
in:  $base = row as text, $temp = row number 0..9, $work = sprite number, $value = image 0..4
The first image built is the current one at once; DrawSprite always shows the current image.
```

### `ConsoleGfx.DrawSprite(_, keep base, keep temp, keep work, admin, keep peta)`

*asm method*

```text
Draws a sprite (without erasing the old one). Parts outside the field are clipped.
prepare $base@Sprite, $temp@X, $work@Y
in: $base = number, $temp = x, $work = y (also negative)   out: Carry = valid number
```

### `ConsoleGfx.ClearSprite(_, keep base, admin, keep peta)`

*asm method*

```text
Erases a drawn sprite. prepare $base@Sprite
in: $base = number   out: Carry = it was drawn
```

### `ConsoleGfx.MoveSprite(_, keep base, keep temp, keep work, admin, keep peta)`

*asm method*

```text
Moves a drawn sprite by ($temp, $work). The whole sprite must stay in the field.
prepare $base@Sprite, $temp@Dx, $work@Dy
in: $base = number, $temp = dx, $work = dy   out: Carry = moved, no carry = blocked
```

### `ConsoleGfx.PlaceSprite(_, keep base, keep temp)`

*asm method*

```text
Puts a sprite at an anchor (TOP_LEFT ... BOTTOM_RIGHT) and draws it.
prepare $base@Sprite, $temp@Anchor
in: $base = sprite number, $temp = anchor (e.g. 9 = BOTTOM_CENTER)   out: Carry = drawn
```

### `ConsoleGfx.SetFrame(_, keep base, keep temp, admin, keep peta)`

*asm method*

```text
Switches to frame $temp (0 .. number of built frames - 1) of the sprite $base. If the sprite is drawn,
the old frame is erased and the new one is drawn at the same place (one write).
prepare $base@Sprite, $temp@Frame
in: $base = sprite number, $temp = frame   out: Carry = valid
```

### `ConsoleGfx.NextFrame(_, keep base, item)`

*asm method*

```text
Switches to the next frame in the cycle (at the end back to the first). Cycle = all built frames,
as long as SetCycle does not say otherwise.
prepare $base@Sprite
in: $base = sprite number   out: Carry = valid
```

### `ConsoleGfx.SetCycle(_, keep base, keep temp, keep work)`

*asm method*

```text
Sets the cycle for NextFrame: $temp = first frame, $work = count (0 = all built frames).
Example: frame 0 = standing, frames 1..4 = walking -> SetCycle(id, 1, 4).
prepare $base@Sprite, $temp@First, $work@Count
in: $base = sprite number   out: Carry = valid
```

### `ConsoleGfx.MoveAnim(_, keep base, keep temp, keep work)`

*asm method*

```text
MoveSprite and, if the move succeeded, the next frame at once: one step = one figure phase.
prepare $base@Sprite, $temp@Dx, $work@Dy
in: $base = number, $temp = dx, $work = dy   out: Carry = moved
```

## Collision

Checks whether sprites touch (frames of the sprites; adjacent edges and overlap count). Only drawn sprites (`DrawSprite`) are compared. The result is in `consoleGfxPub64.Contact` as bits `HIT_LEFT` 1, `HIT_RIGHT` 2, `HIT_TOP` 4, `HIT_BOTTOM` 8. With overlap the side with the smallest penetration depth counts; corners set two bits. `consoleGfxPub64.HitSprite` = number of the sprite that was hit (with `CollideAny` the first one, -1 = none).

### `ConsoleGfx.Collide(_, keep base, keep temp)`

*asm method*

```text
Two sprites.  prepare $base@SpriteA, $temp@SpriteB
in: $base = sprite A, $temp = sprite B   out: Carry = contact
```

### `ConsoleGfx.CollideAny(_, keep base)`

*asm method*

```text
One sprite against all others.  prepare $base@Sprite
in: $base = sprite A   out: Carry = contact
```

### `ConsoleGfx.CollideWall(_, keep base)`

*asm method*

```text
One sprite against the edge of the field.  prepare $base@Sprite
in: $base = sprite A   out: Carry = contact
```

## Frame buffer

With `BufferOn` all drawing calls (Clear, SetCursor, SetPoint, MovePoint, ClearPoint, sprites, CursorOn/Off) collect their output in a buffer of `OUT_MAX` bytes. `Present` writes everything with one call: no flicker, one syscall per frame instead of one per dot. Without `BufferOn` (default) it is written at once. `Sleep` and `RawOff` write a full buffer first. If the buffer is full, it is written before appending. At the end of the program do not forget `Present` or `BufferOff`.

### `ConsoleGfx.BufferOn(_)` / `ConsoleGfx.Present(_)` / `ConsoleGfx.BufferOff(_)`

*asm methods*

```text
BufferOn:  collect from now on.
Present:   writes what has been collected (in shadow mode the changes of the shadow buffer).
BufferOff: Present, then back to immediate writing.
changes: rax, rcx, rdx, rsi, rdi, r11
```

## Tracking and shadow buffer

`GetPoint` and `Collide` need a tracked picture (frame).

### `ConsoleGfx.TrackOn(_)` / `ConsoleGfx.TrackOff(_)`

*asm methods*

```text
Tracking on/off: the frame is tracked, the output continues as normal.
```

### `ConsoleGfx.ShadowOn(_, keep admin)`

*asm method*

```text
Shadow buffer on: from now on drawing happens only in the frame, Present outputs only the changes
(compares the wanted picture with what the terminal shows). Good for games with a lot of movement.
```

### `ConsoleGfx.ShadowOff(_)`

*asm method*

```text
Back to immediate writing (changes are output beforehand); Track stays on.
```

## Game helpers

### `ConsoleGfx.Rand(_, keep base, keep temp)`

*asm method*

```text
Random number from $base to $temp (both included, rdrand), result in _. If $temp < $base, $base comes out.
prepare $base@Min, $temp@Max
```

### Status line: `StatusBegin`, `StatusText`, `StatusInt`

*asm methods:* `StatusBegin(_, item, admin)`, `StatusText(_, keep base, item)`, `StatusInt(_, keep base, item, admin)`

```text
The row below the field (row Height + 1).
StatusBegin: cursor into the row, clear the row, standard colors.
StatusText:  appends a text (terminated with 0). in: $base = pointer to the text
StatusInt:   appends a number (also negative).         in: $base = number
Also works in shadow and buffer mode and is not written into the frame.
```

### `ConsoleGfx.Banner(_, keep base, item, admin)`

*asm method*

```text
A text in the middle of the field: bar (white, bold on red) at half height, centered horizontally.
prepare $base@Text   in: $base = pointer to the text (terminated with 0)
Is not written along; in shadow mode the shadow becomes invalid, so that the next Present restores the picture.
```

## Example

```
import <Basic.ibyt>
import <ConsoleGfx.ibyt>

Start{
    call ConsoleGfx.UpdateSize(=)           // Width/Height in dots (1 dot = 2 columns x 1 row)
    call ConsoleGfx.Clear(=)
    call ConsoleGfx.CursorOff(=)
    call ConsoleGfx.BufferOn(_)

    // rectangle 10 x 5 dots in red, at x = 3, y = 2
    $base@Color: ConsoleGfx.Color.Red
    prepare $base@Color
    call ConsoleGfx.SetPointColor(keep base)
    $base@X: 3
    $temp@Y: 2
    $work@Width: 10
    $value@Height: 5
    prepare $base@X, $temp@Y, $work@Width, $value@Height
    call ConsoleGfx.FillRect(_, keep base, keep temp, keep work, keep value, keep peta)

    call ConsoleGfx.Present(_)                           // output everything with one call
    $base@Milliseconds: 1000
    prepare $base@Milliseconds
    call ConsoleGfx.Sleep(=)

    call ConsoleGfx.CursorOn(=)
    call ConsoleGfx.Clear(=)
    call ConsoleGfx.BufferOff(_)
}
```


## More methods of ConsoleGfx (read from the source)

### ConsoleGfx.StatusBegin (asm)
call ConsoleGfx.StatusBegin(_, item, admin)
Begins the status line: cursor into the row below the field (row Height+1), empty the row, default colors.
Then append StatusText / StatusInt. Also works in shadow and buffer mode.

### ConsoleGfx.StatusText (asm)
prepare $base@Text
call ConsoleGfx.StatusText(_, keep base, item)
Appends a text (terminated by 0) to the status line. in: $base = pointer to the text

### ConsoleGfx.StatusInt (asm)
prepare $base@Number
call ConsoleGfx.StatusInt(_, keep base, item, admin)
Appends a number (also negative) to the status line. in: $base = number


==================== Core ====================


==================== Db ====================
Db

# Db

**A small database with tables and typed columns, kept in memory and in the file data.db (Linux, no libc).**

## Include

```
import <Basic.ibyt>
import <Sys.ibyt>
import <String.ibyt>
import <Db.ibyt>
```

Call: `call Db.Method(...)` (register lists and effects are given at the methods below). Db needs `Basic`, `Sys` and `String` (import them yourself, modules do not import each other).

## Overview

```text
Purpose:    Tables with columns of the types flag, int, time, float and text. Rows are packed: a flag takes 1 bit, a number 32 bits, the length of a
            text 12 bits, the texts follow without gaps. A row with five short texts takes about 60 bytes. Every change is written to data.db at once
            (a journal: schema, rows and delete marks one after another, each with a checksum); Open reads it back, Compact shrinks it.
Types:      1 flag (1 bit), 2 int (32 bit with sign; the size is the number of places after the point, for display and import), 3 time (32 bit, seconds
            since 1970), 4 float (32 bit float; the size is the number of places), 5 text (at most 512 characters, the size is the longest text).
Limits:     16 tables, 32 columns per table, about 16 MB of rows, ids up to 262143. Names of tables and columns have at most 24 characters.
Cells:      A row is built and read in the "cells" (one per column): Clear empties them, SetInt, SetText, SetField fill them, Save writes them as a new
            row; Load puts a stored row into the cells, GetInt, GetText, CellText read them. Columns are numbered from 0 in the order of ColAdd.
Owner:      Every row belongs to an owner (a number, for example the number of a user from Auth). Next walks through the rows of one owner;
            ANYOWNER (0x7FFFFFFF) means every owner.
Data:       dbPub64.Tab, Owner, Id   table, owner and id of the row in the cells (after Load or Next)
            dbPub64.Cursor           the place to continue with for the next Next call
            dbPub64.Live, Dead       rows that exist; bytes of old versions in the rows (Compact removes them)
            dbPub64.Sync             1 (default): fsync after every change; 0: faster, but a power failure can lose the last changes
            dbPub64.Error            0 ok, 1 no room, 2 not found, 3 wrong input, 4 file error, 5 not a Db 0.2 file
            dbPub64.Bad, Imported    cells that did not convert (type change, import); rows added by the last CsvImport
            dbPub64.Dec, Max         decimals and longest text of the column asked with ColInfo
Defines:    TABMAX 16, COLMAX 32, TEXTMAX 512, CELLSIZE 520, ROWSMAX 16000000, IDMAX 262144, ANYOWNER 0x7FFFFFFF
Notes:      A replaced row moves behind the others in Next (the new version is appended). The whole file is read into memory at Open.
            Without Open the database lives in memory only (dbPub64.Fd = 0).
```

## Methods

### `Db.Open(base, temp, work, index, counter, slot, value, unit, item, admin)`

*method*

```text
Open: opens data.db (it is created if it does not exist) and reads the whole journal into memory. Carry = 0: dbPub64.Error tells why.
```

### `Db.Compact(base, temp, work, index, counter, slot, value, unit, item, admin)`

*method*

```text
Compact: writes a new file with only what is alive (schema, then the newest version of every row) and lets it replace data.db. Afterwards Rows
is packed as well. A power failure leaves either the old or the new file. Carry = 0: file error (nothing changed).
```

### `Db.TableAdd(base, temp, work, index, focus counter, slot, value, unit, item, admin)`

*method*  ·  prepare `$base@Name`

```text
TableAdd: new table. $pBase = name (at most 24 characters). Carry = 1: $counter = table number.
```

### `Db.TableRename(base, temp, work, index, counter, slot, value, unit, item, admin)`

*method*  ·  prepare `$base@Table, $temp@Name`

```text
TableRename: renames the table $base to the name $temp (at most 24 characters).
```

### `Db.TableDrop(base, temp, work, index, counter, slot, value, unit, item, admin)`

*method*  ·  prepare `$base@Table`

```text
TableDrop: removes the table $base with all its rows and columns.
```

### `Db.TableInfo(base, temp, work, index, focus counter, slot, value, unit, item, admin)`

*method*  ·  prepare `$base@Table`

```text
TableInfo: is the table $base in use? Carry = 1: $counter = the address of its name (0 terminated).
```

### `Db.ColAdd(base, temp, work, index, counter, slot, value, unit, item, admin)`

*method*  ·  prepare `$base@Table, $temp@Type, $work@Size, $slot@Name`

```text
ColAdd: new column. $base = table, $temp = type (1 flag, 2 int, 3 time, 4 float, 5 text), $work = size (text: longest text 1..512, int and float: decimals 0..9),
$slot = name (at most 24 characters). Carry = 1: $counter = column number. A table that already has rows is rebuilt (the new cell is empty).
```

### `Db.ColRename(base, temp, work, index, counter, slot, value, unit, item, admin)`

*method*  ·  prepare `$base@Table, $temp@Col, $work@Name`

```text
ColRename: renames the column $temp of the table $base to the name $work (at most 24 characters).
```

### `Db.ColDrop(base, temp, work, index, counter, slot, value, unit, item, admin)`

*method*  ·  prepare `$base@Table, $temp@Col`

```text
ColDrop: removes the column $temp of the table $base and its data from every row.
```

### `Db.ColChange(base, temp, work, index, counter, slot, value, unit, item, admin)`

*method*  ·  prepare `$base@Table, $temp@Col, $work@Type, $slot@Size, $value@Try`

```text
ColChange: changes the type of the column $temp of the table $base. $work = new type, $slot = size (text: longest text, int and float: decimals).
$value = 1: only try (nothing changes). Carry = 1: done, $counter = the number of cells that did not convert (they became 0 or empty).
```

### `Db.ColInfo(base, temp, work, index, focus counter, slot, value, unit, item, admin)`

*method*  ·  prepare `$base@Table, $temp@Col`

```text
ColInfo: is column $temp of the table $base in use? Carry = 1: $counter = its type, dbPub64.Dec = decimals, dbPub64.Max = longest text.
```

### `Db.ColNamePtr(base, temp, work, index, focus counter, slot, value, unit, item, admin)`

*method*  ·  prepare `$base@Table, $temp@Col`

```text
ColNamePtr: the address of the name of column $temp of the table $base. $counter = the address (0 terminated).
```

### `Db.Clear(base, work, index, value)`

*method*  ·  prepare `$base@Table`

```text
Clear: empties all cells and sets the table of the row. $base = table.
```

### `Db.SetInt(base, temp)`

*method*  ·  prepare `$base@Col, $temp@Value`

```text
SetInt: sets the number, flag, time or float bits of column $base to $temp.
```

### `Db.SetText(base, temp, work, index, counter, slot, value, item)`

*method*  ·  prepare `$base@Col, $temp@Text`

```text
SetText: sets the text of column $base to the text $temp. A longer text is cut to the size of the column.
```

### `Db.SetField(base, temp, work, index, counter, slot, value, unit, item, admin)`

*method*  ·  prepare `$base@Col, $temp@Text`

```text
SetField: puts the text $temp into column $base of the cells (as an import does: an int with its decimals, a flag from 0/1/yes/no, a text cut to its size).
Carry = 1: it fitted. Carry = 0: the cell stays 0 or empty (counted in dbPub64.Bad).
```

### `Db.GetInt(base, focus counter, value, unit)`

*method*  ·  prepare `$base@Col`

```text
GetInt: value of column $base. An int is read with its sign, the other types as they are stored (flag 0/1, time and float bits). $counter = the value.
```

### `Db.GetText(base, focus counter)`

*method*  ·  prepare `$base@Col`

```text
GetText: address of the text of column $base in the cells. $counter = the address of the 0-terminated text.
```

### `Db.CellText(base, temp, work, index, counter, slot, value, unit, item, admin)`

*method*  ·  prepare `$base@Col, $temp@Dest`

```text
CellText: the cell of column $base as text, copied to $temp (an int with its decimals, a flag 0 or 1, a float as text, a text as it is).
```

### `Db.Save(base, temp, work, index, focus counter, slot, value, unit, item, admin)`

*method*  ·  prepare `$base@Table, $temp@Owner`

```text
Save: the cells become a new row of the table $base for the owner $temp. Carry = 1: $counter = the new id.
```

### `Db.Load(base, temp, work, index, counter, slot, value, unit, item, admin)`

*method*  ·  prepare `$base@Id`

```text
Load: loads the row $base into the cells. Carry = 1: found.
```

### `Db.Replace(base, temp, work, index, counter, slot, value, unit, item, admin)`

*method*  ·  prepare `$base@Id`

```text
Replace: the cells replace the row $base (its table and owner are the ones in dbPub64, as after Load). Carry = 1: done.
```

### `Db.Delete(base, temp, work, index, counter, slot, value, unit, item, admin)`

*method*  ·  prepare `$base@Id`

```text
Delete: removes the row $base. Carry = 1: done.
```

### `Db.Next(base, temp, work, index, focus counter, slot, value, unit, item, admin)`

*method*  ·  prepare `$base@Table, $temp@Owner, $work@From`

```text
Next: the next row of the table $base and the owner $temp (ANYOWNER: every owner), starting at the place $work (the first time 0).
Carry = 1: $counter = id, the row is in the cells, dbPub64.Cursor = the place to continue with.
```

### `Db.CsvExport(base, temp, work, index, counter, slot, value, unit, item, admin)`

*method*  ·  prepare `$base@Table, $pTemp@Path`

```text
CsvExport: writes the table $base as a CSV file with the name $temp (it is replaced). Carry = 1: done.
```

### `Db.CsvImport(base, temp, work, index, counter, slot, value, unit, item, admin)`

*method*  ·  prepare `$base@Table, $pTemp@Path, $work@Owner`

```text
CsvImport: reads the CSV file $temp into the table $base for the owner $work. The first line holds the column names (a column that is not in the table is
skipped, a column that is not in the file stays empty); ; or , separates the fields. Cells that do not fit their column become 0 or empty and are
counted in dbPub64.Bad. Carry = 1: dbPub64.Imported = the number of rows added.
```

### `Db.GetBits(_, keep base, keep temp, keep work, focus counter, item, admin)`

*asm method*  ·  prepare `$base@Area, $temp@Bit, $work@Width`

```text
GetBits: $base = start of a bit area, $temp = bit position, $work = width (1..32). $counter = the value.
```

### `Db.PutBits(_, keep base, keep temp, keep work, keep value, item, admin)`

*asm method*  ·  prepare `$base@Area, $temp@Bit, $work@Width, $value@Number`

```text
PutBits: $base = start of a bit area, $temp = bit position, $work = width (1..32), $value = the value (cut to the width).
```

## Example

```
ibyt_regcheck
import <Basic.ibyt>
import <Sys.ibyt>
import <String.ibyt>
import <Db.ibyt>

// Add - store one person in table 0 for owner 1: $base = pointer to the name, $work = age
prepare $base@Name, $work@Age
private methode Add(base, temp, work, index, counter, slot, value, unit, item, admin, xmm2, xmm3){
    $xmm2: $base                                         // the calls change every register: name and age wait in xmm registers
    $xmm3: $work
    prepare $base@Table: 0
    call Db.Clear(base, work, index, value)
    $temp@Text: $xmm2
    prepare $base@Col: 0, $temp@Text
    call Db.SetText(base, temp, work, index, counter, slot, value, item)
    $temp@Value: $xmm3
    prepare $base@Col: 1, $temp@Value
    call Db.SetInt(base, temp)
    prepare $base@Table: 0, $temp@Owner: 1
    call Db.Save(base, temp, work, index, focus counter, slot, value, unit, item, admin)
}

Start{
    call Db.Open(base, temp, work, index, counter, slot, value, unit, item, admin)    // data.db is created if it is missing
    goto_flag not_carry Failed

    prepare $base@Table: 0                               // does the file hold the table already (second run)?
    call Db.TableInfo(base, temp, work, index, focus counter, slot, value, unit, item, admin)
    goto_flag carry More                                 // yes: only show the rows that were saved before

    prepare $pBase@Name: "people"
    call Db.TableAdd(base, temp, work, index, focus counter, slot, value, unit, item, admin)
    goto_flag not_carry Failed
    prepare $base@Table: 0, $temp@Type: 5, $work@Size: 30, $pSlot@Name: "name"       // column 0: text of up to 30 characters
    call Db.ColAdd(admin, base, counter, index, item, slot, temp, unit, value, work)
    prepare $base@Table: 0, $temp@Type: 2, $work@Size: 0, $pSlot@Name: "age"          // column 1: number without decimals
    call Db.ColAdd(admin, base, counter, index, item, slot, temp, unit, value, work)

    prepare $pBase@Name: "Anna", $work@Age: 34
    call Add(base, temp, work, index, counter, slot, value, unit, item, admin, xmm2, xmm3)
    prepare $pBase@Name: "Ben", $work@Age: 28
    call Add(base, temp, work, index, counter, slot, value, unit, item, admin, xmm2, xmm3)
    prepare $pBase@Name: "Clara", $work@Age: 41
    call Add(base, temp, work, index, counter, slot, value, unit, item, admin, xmm2, xmm3)

    // walk through the rows of table 0 (owner 1): Next puts each row into the cells and leaves the place to continue with
    // in Db.dbPub64.Cursor; it goes into $work again at the end of the loop (the register is changed by the calls)
    ->More
    $work@From: 0
    ->Again->
        prepare $base@Table: 0, $temp@Owner: 1, $work@From
        call Db.Next(base, temp, work, index, focus counter, slot, value, unit, item, admin)
        goto_flag not_carry Done

        prepare $base@Col: 0
        call Db.GetText(base, focus counter)
        prepare $base@Name: $counter
        call Basic.Print(keep base, item, admin)
        prepare $base@Char: 32
        call Basic.PrintChar(keep base, item, admin)
        prepare $base@Col: 1
        call Db.GetInt(base, focus counter, value, unit)
        prepare $base@Number: $counter
        call Basic.PrintInt(keep base, item, admin)
        prepare $base@Char: 10
        call Basic.PrintChar(keep base, item, admin)
        $work@From: Db.dbPub64.Cursor
        goto Again↑

    ->Done
    exit

    ->Failed
    prepare $pBase@Text: "failed\n"
    call Basic.Print(keep base, item, admin)
}
```

Output (also on the second run, from the file): `Anna 34`, `Ben 28`, `Clara 41`. The example creates `data.db` in the current folder.

## Use in a program (change, delete, export)

An address list, a shop, a user table: rows are loaded, changed and written back. `Load` brings row 2 into the cells, `SetInt` changes one cell, `Replace` writes it back;
`Delete` removes row 1; `CsvExport` writes the table for a spreadsheet; `Compact` drops the old versions from the file. Run it after the example above.

```
ibyt_regcheck
import <Basic.ibyt>
import <Sys.ibyt>
import <String.ibyt>
import <Db.ibyt>

// Birthday for Ben (row 2), delete Anna (row 1), write everything as CSV
Start{
    call Db.Open(base, temp, work, index, counter, slot, value, unit, item, admin)
    goto_flag not_carry Failed

    prepare $base@Id: 2
    call Db.Load(base, temp, work, index, counter, slot, value, unit, item, admin)       // row 2 is in the cells now
    goto_flag not_carry Failed
    prepare $base@Col: 1, $temp@Value: 29                // Ben is one year older
    call Db.SetInt(base, temp)
    prepare $base@Id: 2
    call Db.Replace(base, temp, work, index, counter, slot, value, unit, item, admin)
    goto_flag not_carry Failed

    prepare $base@Id: 1
    call Db.Delete(base, temp, work, index, counter, slot, value, unit, item, admin)
    goto_flag not_carry Failed

    prepare $base@Table: 0, $pTemp@Path: "people.csv"
    call Db.CsvExport(base, temp, work, index, counter, slot, value, unit, item, admin)
    goto_flag not_carry Failed

    call Db.Compact(base, temp, work, index, counter, slot, value, unit, item, admin)    // throw away the old versions in the file
    exit

    ->Failed
    prepare $pBase@Text: "failed\n"
    call Basic.Print(keep base, item, admin)
}
```

Result: `people.csv` holds `"name";"age"`, `"Clara";41`, `"Ben";29` (a text is in quotes, `;` separates).

## Pitfall

Every call changes (almost) all registers: park what you need in a free xmm register (`$xmm2: $base`, see `Add` in the example) and fetch it back with `$base: $xmm2`; RAM is only for data that has to stay in memory. After `Open` check whether the table exists (`TableInfo`) before you add it again, otherwise
every start adds a new table. A text longer than the column is cut silently. Do not call `Compact` in a busy loop: it rewrites the whole file.



==================== Disk ====================
Disk

# Disk

**Read and write sectors, find drives (with ibyt_bare and ibyt_app).**

## Include

```
import <Disk.ibyt>
```

Call: `call Disk.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Purpose:    reads and writes sectors (LBA) on drives that the BIOS knows: hard disks, SSDs, USB sticks. The default is the
            drive the system was started from; SetDrive selects another one. Info asks for size and sector size.
Method:     The BIOS can do that already, but only in 16-bit mode. Read jumps back to real mode for a moment,
            calls INT 13h (extended read) and returns to 64-bit mode (_bare_bios_call in BootBare.inc).
            This is slow (every call switches the CPU twice), but it works with every drive the BIOS knows.
            In an ibyt_app the program brings the switching code itself (library/AppBios.inc, the compiler adds it).
Usage:      $base: 0   $work: 1   $pTemp: buffer   call Disk.Read(_, keep base, keep temp, keep work, focus counter, item, admin)
            goto_flag not_carry Error        (Write the same way; prepare $base: 0x80 call Disk.SetDrive(keep base); $base: 0x80 call Disk.Info(keep base, focus value, focus counter, admin))
            prepare $base: 0x81 call Disk.Boot(keep base, focus counter, item, admin)        (starts from another drive; does not return on success)
Notes:      Sector 0 is the boot sector. WARNING: Write overwrites data without asking; safety questions are up to the program. During the call interrupts are off (except
            briefly in the BIOS); the keyboard is blocked, a key press stays in the controller.
```

## Example

Read the boot sector and check whether it ends with `55 AA` (tested in QEMU as a disk and as a USB stick; not yet on real hardware):

```
ibyt_bare
import <BasicBare.ibyt>
import <Disk.ibyt>

byte Buf[512]

Start{
    $base@Sector: 0                // sector 0
    $work@Count: 1                 // one sector
    $pTemp@Target: Buf             // target
    prepare $base@Sector, $temp@Target, $work@Count
    call Disk.Read(_, keep base, keep temp, keep work, focus counter, item, admin)
    goto_flag not_carry Failed

    _: Buf[511]
    $base@Number: _
    prepare $base@Number
    call BasicBare.PrintInt(keep base, item)      // 170 (= 0xAA)
    exit

    ->Failed->
        $pBase@Text: "read error\n"
        prepare $base@Text
        call BasicBare.Print(keep base, item)
        exit
}
```

## Notes

- Every call switches the CPU back to 16-bit mode for the BIOS and up again. Better a few large reads than many small ones (`$work` up to any number of sectors; internally in pieces of 64).
- The BIOS call itself is in `BootBare.inc` and so is contained in **every** `ibyt_bare` image (a Hello World grew from 2048 to 2560 bytes because of it).
- No writing. No access to drives other than the boot drive.

## Methods

### `Disk.Read(_, keep base, keep temp, keep work, focus counter, item, admin)`

*asm method*

```text
Read: reads $work sectors from sector number $base (LBA) to $pTemp. The target must be below 1 GiB (identity mapping).
Carry = 1: read, $counter = 0.  Carry = 0: error, $counter = error code of the BIOS (for example 0x01 invalid call,
0x04 sector not found, 0xAA drive not ready).
Internally it reads in pieces of 64 sectors through a buffer at 0x70000. Changes: rax, rcx, rdx, rsi, rdi, r11.
```

### `Disk.SetDrive(keep base)`

*asm method*

```text
SetDrive: $base = BIOS drive number (0x00 floppy, 0x80 first disk, 0x81 second ...). Read and Write then use this
drive. Changes: nothing.
```

### `Disk.Redirect(keep base, keep work)`

*asm method*

```text
Redirect: $base = BIOS drive (0x80..0x8F), $work = USB drive (0xE0..0xE3) or 0: Read, Write and Info then use the USB drive for this BIOS
drive. Needed when the system runs from a USB stick: after Usb.Init the controller belongs to the
driver, and the BIOS can no longer read the stick. 0 removes the redirect. Changes: rax.
```

### `Disk.BootDrive(focus counter)`

*asm method*

```text
BootDrive: → $counter (r12) = number of the drive ibytBMS was started from (it is at 0x4C10). Changes: only r12.
```

### `Disk.Info(keep base, focus value, focus counter, admin)`

*asm method*

```text
Info: $base = drive number → Carry = 1: $counter (r12) = number of sectors, $value (r8) = bytes per sector.
Carry = 0: the BIOS does not know this drive. Asks the BIOS (INT 13h, AH=48h). Changes: rax, rcx, rdx, rsi, rdi, r11, r8, r12.
```

### `Disk.Write(_, keep base, keep temp, keep work, focus counter, item, admin)`

*asm method*

```text
Write: writes $work sectors from sector number $base (LBA) from $pTemp to the drive (SetDrive). Otherwise like Read.
WARNING: overwrites data. Carry = 1: written, $counter = 0. Carry = 0: error, $counter = error code of the BIOS
(0x03 write-protected, 0x04 sector not found, 0xAA drive not ready).
```

### `Disk.Boot(keep base, focus counter, item, admin)`

*asm method*

```text
Boot: $base = BIOS drive number → starts the boot sector of this drive (like a boot manager: sector 0 to 0x7C00, dl = drive,
jump in real mode). On success the method does NOT return: the computer starts from this drive (for example an
installed ibytBMS, Linux, Windows). Carry = 0: nothing started, $counter = error code of the BIOS or 0x100 = sector 0 has
no signature 0x55AA (no boot sector, for example an empty or pure data disk). Changes: all registers.
```




==================== Dns ====================
Dns

# Dns

**Resolve names: "example.org" -> IP address (Linux only, without libc, through Net).**

## Include

```
import <Sys.ibyt>
import <Net.ibyt>
import <Dns.ibyt>
```
(The order is important: Dns calls Sys and Net, whose modules must be imported first.)

Call: `call Dns.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Dns.Resolve(_, keep base, keep temp, keep work, focus counter, item, admin)
  $base = name (0-terminated), $temp = Addr buffer (32 bytes, see Net), $work = wanted family: 0 = any, 4 = IPv4 only, 6 = IPv6 only.
  carry = 1: address in the Addr buffer (port 0), $counter = family (2 or 10).
  carry = 0: $counter = 1 not found, 2 no name server answered (timeout / not reachable),
                       3 invalid name, 4 error of the name server (SERVFAIL, REFUSED ...).
Order: an IP address as text is only converted (no network); then /etc/hosts; then the name servers from /etc/resolv.conf
(up to 3, 127.0.0.1 if there is no entry) via UDP, with a truncated answer (TC) via TCP. "localhost" also works without a hosts file.
With family 0 IPv4 (A) is searched first, then IPv6 (AAAA), so that a computer without IPv6 connection does not get stuck on an IPv6 address.
Answers are checked: number of the request, question, and only entries that belong to the name or to the CNAME chain count.
Names with only one part ("computer") are not extended by search domains. A dot may follow the name.
Dns.SetFiles(_, keep base, keep temp, item, admin): other files instead of /etc/resolv.conf ($base) and /etc/hosts ($temp), for example for tests (paths up to 127 characters).
Dns.SetServer(_, keep base): fixed address of the name server (Addr buffer with port, usually 53) instead of resolv.conf; $base = 0 removes it again.
Dns.dnsPub64.Timeout (ms, default 2000) and Dns.dnsPub64.Attempts (attempts per server, default 2) control the waiting.
```

## Methods

### `Dns.SetFiles(_, keep base, keep temp, item, admin)`

*asm method*

```text
SetFiles: other files for name servers and hosts.
```

### `Dns.SetServer(_, keep base)`

*asm method*

```text
SetServer: fixed name server. $base = Addr buffer (family and port set) or 0.
```

### `Dns.Resolve(_, keep base, keep temp, keep work, focus counter, item, admin)`

*asm method*

```text
Resolve: see above.
```

## Example

```
import <Basic.ibyt>
import <Sys.ibyt>
import <Net.ibyt>
import <Dns.ibyt>

byte Addr[32]
byte Text[48]

Start{
    // resolve "localhost" (works without a network too)
    $pBase@Name: "localhost"
    $pTemp@Address: Addr
    $work@Family: 4                    // IPv4 only
    prepare $base@Name, $temp@Address, $work@Family
    call Dns.Resolve(_, keep base, keep temp, keep work, focus counter, item, admin)
    goto_flag not_carry Failed

    // print the address as text
    $pBase@Address: Addr
    $pTemp@Text: Text
    prepare $base@Address, $temp@Text
    call Net.FormatIP(_, keep base, keep temp, focus counter, item, admin)
    $pBase@Text: Text
    prepare $base@Text
    call Basic.Print(keep base, item, admin)           // 127.0.0.1
    exit

    ->Failed->
        $pBase@Text: "not found\n"
        prepare $base@Text
        call Basic.Print(keep base, item, admin)
}
```



==================== Efi ====================
Efi

# Efi

**Text, keyboard, screen and the handover to the own drivers for programs that run as UEFI applications (ibyt_efi).**

## Include

```
ibyt_efi
import <Efi.ibyt>
```

Call: `call Efi.Method(...)` (register lists and effects are given at the methods below). The compiler writes `MyProgram.efi`; copy it to a FAT stick as `EFI/BOOT/BOOTX64.EFI` and boot the computer from the stick (ibytWriter makes such a stick).

## Overview

```text
Purpose:    A UEFI computer has no BIOS. The firmware starts the program, offers text output, keyboard, screen (GOP) and drives, and stays until the program
            hands the computer over with Boot. Efi is the thin layer to the firmware and the handover.
Phases:     A: the firmware is there: Init, Print, OutLine, Gop, Key, GetKey, EfiDisk.Init (files from the stick).
            B: after Boot the firmware is gone: only the own drivers work (Gfx, Paging, Memmap, Pci, Usb, Hda, Nvme, Ahci, Storage, Keyboard for PS/2).
Data:       Efi.EfiGop{Fb, Pitch, Width, Height, Bpp, Red, Green, Blue}   the screen that Gop found (Fb = frame buffer address, Red/Green/Blue = bit positions)
            The start stub leaves 0x1FFF000 = image handle and 0x1FFF008 = pointer to the system table; the program is loaded at 0x2000000.
Calls:      Firmware calls use the Microsoft x64 convention; every method here keeps the registers it does not list (it saves r8, r9, r10, rbx and aligns the stack).
Limits:     The screen mode is the one the firmware chose (no mode switching yet). The built-in font has the characters 32 to 126 only.
            After Gop do not print with Efi.Print any more (text and graphics share the screen).
            After Boot no firmware call may be used any more: Print, Key, GetKey, Gop, EfiDisk.
Tested:     QEMU with OVMF (graphics, keyboard, Boot, drives) and on a UEFI-only notebook (AMD): start from the stick, Boot, graphics, sound, keys, USB stick, NVMe.
```

## Methods

### `Efi.Init(keep base, item, admin)`

*asm method*

```text
Init: switches the firmware watchdog off (otherwise the PC restarts after 5 minutes). Call it once at the start.
```

### `Efi.Print(keep base, item, admin)`

*asm method*  ·  prepare `$base@Text`

```text
Print: $pBase = address of a text (ASCII, ends with a zero byte). Writes it to the screen via ConOut. A line break (10) becomes CR + LF. $base is kept.
```

### `Efi.OutLine(base, item, admin)`

*method*  ·  prepare `$base@Text`

```text
OutLine: like Print, then a line break.
```

### `Efi.FontTable(focus counter)`

*asm method*

```text
FontTable: $counter (r12) = address of the own 8x16 font (256 characters * 16 bytes, one byte per row, bit 7 = left pixel). UEFI has no BIOS font ROM.
```

### `Efi.Gop(base, item, admin)`

*asm method*

```text
Gop: takes over the screen mode of the firmware (frame buffer, pitch, width, height, pixel format RGB or BGR), stores it in Efi.EfiGop and hands it to Vbe.Adopt together with the own font.
Carry = 1: ready, go on with Gfx.Init (prepare $base: 0). Carry = 0: no 32 bit mode or no GOP. Call it BEFORE Boot.
```

### `Efi.Key(focus value, focus counter, item, admin)`

*asm method*

```text
Key: asks for a pressed key without waiting. Carry = 1: $counter (r12) = the character (Unicode, ASCII for the usual keys; 13 = Enter, 8 = Backspace),
$value (r8) = scan code (0 for normal keys; 1 up, 2 down, 3 right, 4 left, 0x17 = Esc ...). Carry = 0: no key.
```

### `Efi.GetKey(focus value, focus counter, item, admin)`

*asm method*

```text
GetKey: waits for a key. $counter (r12) = the character, $value (r8) = scan code (as Key).
```

### `Efi.Boot(base, work, temp, value, unit, counter, item, admin)`

*asm method*

```text
Boot: ends the boot services (ExitBootServices). The firmware is gone, the program owns the machine and the BareMetal drivers work as under BIOS. Boot prepares what they expect from BootBare.inc:
- the memory map of the firmware as an E820 table at 0x4000 (usable memory, ACPI, reserved; the program itself is reserved),
- own page tables (identity, first GiB; Paging.MapAll extends them) at 0x1000 to 0x3FFF, own GDT and own stack,
- the cells 0x4C10 to 0x4D40 cleared and 0x4C18 = 1 GiB (upper limit of the mapped memory),
- the ACPI root pointer from the configuration table of the firmware in the cell 0x4CB8 (Acpi.Find reads it first).
Carry = 1: done. Carry = 0: nothing changed (the firmware is still there): the memory map did not fit into 64 KiB, the firmware marks the low memory 0x1000 to 0x4FFF as used,
or ExitBootServices was refused three times. All registers are changed. Call Boot from Start (or from a methode of Start): only the first 128 bytes of the caller's stack are kept.
```

## Example

```
ibyt_efi
import <Efi.ibyt>
import <Paging.ibyt>
import <Gfx.ibyt>

// Take over the screen of the firmware, draw a square and the key that the user presses (before Efi.Boot, so the firmware keyboard works)
Start{
    call Efi.Init(keep base, item, admin)
    call Efi.Gop(base, item, admin)                      // Carry = 1: a 32 bit screen mode was taken over
    goto_flag not_carry Halt
    prepare $base: 0                                     // no page table room needed: the firmware has mapped the screen
    call Gfx.Init(keep base, keep counter)
    goto_flag not_carry Halt

    prepare $base: 0x2060A0
    call Gfx.Color(keep counter)
    prepare $base: 100, $work: 100, $temp: 200, $value: 120
    call Gfx.Fill(keep base, keep work, keep temp, keep value, keep unit, keep counter, item, admin)

    call Efi.GetKey(focus value, focus counter, item, admin)    // waits: $counter = the character, $value = scan code
    prepare $base: 0xFFFFFF
    call Gfx.Color(keep counter)
    prepare $base: 150, $work: 140, $value: $counter
    call Gfx.Char(keep base, keep work, keep value, keep unit, item, admin)

    ->Halt
    exit
}
```

Tested in QEMU with OVMF: a blue square; after a key press (monitor `sendkey k`) the character `k` appears in it.

## Use in a program (leave the firmware and use the own drivers)

The usual order: everything that needs the firmware first (Init, Gop, files from the stick through EfiDisk), then `Efi.Boot`, then `Memmap.Claim` for free memory, `Paging.MapAll`, `Paging.Pool`, `Paging.MapPci`,
then `Gfx.Init` and the drivers. The program below does that and reads a file from the first internal drive (see Storage for the drivers).

```
ibyt_efi
import <Efi.ibyt>
import <Paging.ibyt>
import <Gfx.ibyt>
import <Memmap.ibyt>
import <Pci.ibyt>
import <Disk.ibyt>
import <Fat.ibyt>
import <Nvme.ibyt>
import <Ahci.ibyt>
import <Storage.ibyt>
import <Keyboard.ibyt>
import <Bios.ibyt>

// UEFI program with its own drivers for the internal drives: leaves the firmware, starts Storage and reads /HELLO.TXT from the first internal drive.
byte Buf[64]

// Show - writes the text in $pTemp at the left edge of the screen in line $work
prepare $pTemp@Text, $work@Line
private methode Show(base, work, keep counter, temp, keep unit, keep value){
    prepare $base@Rgb: 0xFFFFFF
    call Gfx.Color(keep counter)
    prepare $base@X: 20, $work@Y, $pTemp@Text
    call Gfx.Text(keep base, keep work, keep temp, keep value, keep unit)
}

Start{
    call Efi.Init(keep base, item, admin)
    call Efi.Gop(base, item, admin)                      // take over the screen of the firmware BEFORE Boot
    goto_flag not_carry Halt
    call Efi.Boot(base, work, temp, value, unit, counter, item, admin)    // from here on the firmware is gone
    goto_flag not_carry Halt

    call Memmap.Claim(focus base, focus counter)         // free memory for the drivers
    $temp: $base
    $temp +: 4095
    $temp &: -4096
    $peta: $temp                                         // the room waits in peta (no driver here lists it)
    prepare $base: $temp
    call Paging.MapAll(keep base, focus counter, item, admin)
    $base: $peta
    $base +: 0x100000
    prepare $base, $work: 0x10000
    call Paging.Pool(keep base, keep work)               // room for page tables above 1 GiB
    call Paging.MapPci(base, work, temp, value, unit, counter, item, admin)
    prepare $base: 0
    call Gfx.Init(keep base, keep counter)
    goto_flag not_carry Halt

    $base: $peta
    $base +: 0x120000                                    // room for the drivers (Storage.Need bytes, 4096-aligned)
    prepare $base
    call Storage.Init(base, work, temp, value, unit, index, focus counter, item, admin)
    goto_flag not_carry NoDrive

    call Storage.First(focus counter)                    // 0xD0 = first NVMe drive, 0xD8 = first SATA disk
    prepare $base: $counter, $work: 0
    call Fat.Mount(keep base, keep work, keep temp, focus value, focus counter)
    goto_flag not_carry NoDrive
    prepare $pBase: "/HELLO.TXT"
    call Fat.Open(keep base, keep work, keep temp, focus counter, item)
    goto_flag not_carry NoDrive
    prepare $pTemp: Buf, $work: 40
    call Fat.Read(keep base, keep work, keep temp, keep value, keep unit, focus counter, item, admin)
    $index: $counter
    $pBase: Buf
    $value: 0
    $pBase[$index]: $value
    prepare $pTemp: Buf, $work: 40
    call Show(base, keep counter, temp, keep unit, keep value, work)
    exit

    ->NoDrive
    prepare $pTemp: "no internal drive or no HELLO.TXT", $work: 40
    call Show(base, keep counter, temp, keep unit, keep value, work)

    ->Halt
    exit
}
```

## Pitfall

`Efi.Boot` cannot be undone: after it `Print`, `Key`, `GetKey`, `Gop` and `EfiDisk.Init` are forbidden and the drives of the firmware answer with error 0xAA. Read what you need from the stick before `Boot`, and call `Gop` before it too.
Do not use `Efi.Print` after `Gfx.Init`. An `asm methode` gets no automatic `ret`: a method of this library that runs on into the next one is the classic cause of a restart loop.



==================== EfiDisk ====================
EfiDisk

# EfiDisk

**The drives of the UEFI firmware (hard disks, SSDs, USB sticks) as drives 0xC0 to 0xCF in Disk (only with ibyt_efi, only BEFORE Efi.Boot).**

## Include

```
ibyt_efi
import <Efi.ibyt>
import <Disk.ibyt>
import <EfiDisk.ibyt>
import <Fat.ibyt>
```

Call: `call EfiDisk.Init(...)`. Then work with `Disk`, `Fat`, `FatWrite`, `ExFat` and `Ntfs` as with BIOS drives.

## Overview

```text
Purpose:    Disk reads and writes sectors with the BIOS (INT 13h). A UEFI computer has no BIOS, but the firmware knows all its drives and offers them as "block I/O".
            EfiDisk lists them and puts them into Disk as drives 0xC0 to 0xCF.
Use:        prepare $base: 0xC0 call Disk.Info(keep base, focus value, focus counter, admin)    $counter = sectors
            prepare $base: 0xC0 call Disk.SetDrive(keep base)   then Disk.Read / Disk.Write as always
            prepare $base: 0xC0 call Fat.Scan(keep base, keep work, keep temp, focus counter)   and so on, as with any drive
Limits:     Only whole drives (no partitions, Fat finds those itself: superfloppy, MBR, GPT) with a medium in them and 512 bytes per sector.
            Only before Efi.Boot: afterwards the firmware is gone and the drives report error 0xAA. A program that wants files from the stick reads them before Boot;
            afterwards only the own drivers (Usb for sticks, Nvme, Ahci, Storage for the internal drives).
            The number of a drive depends on the order of the firmware. The stick the program was started from is the drive whose FAT partition holds EFI/BOOT/BOOTX64.EFI.
Tested:     QEMU with OVMF: drive 0xC0 (FAT superfloppy), 0xC1 (MBR, FAT32): list, read, and Disk.Write (checked from outside). Not yet tested with a GPT stick on real hardware, no 4Kn drives.
```

## Methods

### `EfiDisk.Init(base, work, temp, value, unit, counter, item, admin)`

*asm method*

```text
Init: lists the drives of the firmware and enters them into Disk (0xC0 ...). Carry = 1: $counter = number of drives (the first is 0xC0). Call it once, before Efi.Boot.
```

## Example

```
ibyt_efi
import <Efi.ibyt>
import <Disk.ibyt>
import <EfiDisk.ibyt>
import <Fat.ibyt>

// Starts as BOOTX64.EFI: greets through the firmware, lists the drives of the firmware and reads /HELLO.TXT from the second one (0xC1)
byte Buf[64]

Start{
    call Efi.Init(keep base, item, admin)                // switch the watchdog off, call it once at the start
    prepare $pBase: "ibyt on UEFI"
    call Efi.OutLine(base, item, admin)

    call EfiDisk.Init(base, work, temp, value, unit, counter, item, admin)
    goto_flag not_carry NoDrive                          // $counter = number of drives, the first is 0xC0
    prepare $pBase: "drives found"
    call Efi.OutLine(base, item, admin)

    prepare $base: 0xC1, $work: 0
    call Fat.Mount(keep base, keep work, keep temp, focus value, focus counter)
    goto_flag not_carry NoDrive
    prepare $pBase: "/HELLO.TXT"
    call Fat.Open(keep base, keep work, keep temp, focus counter, item)
    goto_flag not_carry NoDrive
    prepare $pTemp: Buf, $work: 40
    call Fat.Read(keep base, keep work, keep temp, keep value, keep unit, focus counter, item, admin)
    $index: $counter
    $pBase: Buf
    $value: 0
    $pBase[$index]: $value
    prepare $pBase: Buf
    call Efi.OutLine(base, item, admin)
    exit

    ->NoDrive
    prepare $pBase: "no drive or file"
    call Efi.OutLine(base, item, admin)
}
```

Output: `ibyt on UEFI`, `drives found`, `Hello from the second drive` (QEMU with two IDE disks: the boot stick and a data disk).

## Use in a program (files from the stick before the handover)

A program that needs data from its stick (settings, pictures, a level file) reads it between `Efi.Init` and `Efi.Boot`: `EfiDisk.Init`, `Fat.Mount` on the right drive, `Fat.Open` and `Fat.Read` into a buffer.
The buffer stays valid after `Boot`; the drives do not. To find the right drive, mount each one (0xC0, 0xC1, ...) and look for the file; the stick that was booted holds `EFI/BOOT/BOOTX64.EFI`.

## Pitfall

The order of the drives comes from the firmware: do not hard-code 0xC1 in a program for other people, search for the file. After `Efi.Boot` every call on 0xC0 to 0xCF fails with 0xAA.



==================== ExFat ====================
ExFat

# ExFat

**Read files from exFAT drives (large USB sticks and SD cards; with ibyt_bare and ibyt_app).**

## Include

```
import <ExFat.ibyt>
```

Call: `call ExFat.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Purpose:    reads directories and files from sticks, cards and disks formatted with exFAT (this is how sticks over 32 GB and
            SD cards from 64 GB are usually formatted). Read only, nothing is written. The calls are the same as in Ntfs and Fat.
Structure:  Disk reads sectors (512 bytes). ExFat mounts a partition (Mount: drive and start sector, which Fat.Part supplies),
            reads directories as a sequence of 32-byte entries (file, data stream, name pieces) and files through their cluster chain
            in the FAT or, if the entry says so, as a contiguous area without the FAT.
Usage:      import <Disk.ibyt> and import <ExFat.ibyt> (libraries do not import each other). The partitions and their type
            (5 = exFAT) are found by Fat.Scan / Fat.Part, so Fat must be imported too.
            prepare $base: 0x81, $work: start sector call ExFat.Mount(keep base, keep work, keep temp, focus counter)  → Carry = 1: ok. Carry = 0: $counter = error
            call ExFat.Info(focus value, focus counter)  → $counter = bytes per cluster, $value = number of clusters
            call ExFat.Label(focus base)                             → $pBase = name of the drive (0-terminated, may be empty)
            prepare $pBase: "/Photos" call ExFat.DirOpen(keep base, keep work, keep temp, focus counter)  → open a directory for walking through it ("/" or "" = root)
            call ExFat.DirNext(keep base, keep work, keep temp, focus value, focus unit, focus counter)
                   → Carry = 1: $counter = size, $value = first cluster, $unit = attributes (bit 4 = directory, bit 0 = read-only, 1 = hidden, 2 = system)
                     Carry = 0: end ($counter = 0) or error ($counter = number, see below)
            call ExFat.Name(focus base)                              → $pBase = name of the last entry (0-terminated)
            call ExFat.Stamp(focus counter)                          → $counter = time of the last change of the last entry (bits 0-4 seconds/2, 5-10 minute,
                                                                        11-15 hour, 16-20 day, 21-24 month, 25-31 year since 1980)
            prepare $pBase: "/Photos/a.jpg" call ExFat.Open(keep base, keep work, keep temp, focus counter)  → Carry = 1: $counter = size in bytes
            prepare $pTemp: buffer, $work: count call ExFat.Read(keep base, keep work, keep temp, focus counter)  → reads from the current position
                   $counter = bytes read (0 at the end of the file, fewer than asked only at the end)
            prepare $base: position call ExFat.Seek(keep base, focus counter)  → $counter = new position (at most the size)
            call ExFat.Size(focus counter)  /  call ExFat.Pos(focus counter)  → size / current position of the open file
            call ExFat.Unmount(_)  /  call ExFat.BiosError(focus counter)
Errors:     1 read error (ExFat.BiosError gives the code), 2 not exFAT, 3 layout not supported (sector not 512 bytes, cluster over
            32 MiB), 6 not found (path), 7 wrong kind (file instead of directory or the other way round), 8 nothing mounted or
            nothing open, 9 directory or cluster chain damaged.
Paths:      separator / or \, upper and lower case do not matter (ASCII). Names are Unicode: characters above 255 become ?, the German
            umlauts and the ß are given in the PC character set CP437 (as in Fat). "." in the path means here, ".." is not understood.
            Exactly one partition is always mounted, with one file and one directory open.
```

## Example

Mount an exFAT drive, show its name, list the root and read a file. Compiled and run in QEMU as the second drive (0x81) with a self-built image that `fsck.exfat` accepts as clean (label IBYT, `HELLO.TXT`, folder `Photos` with `a.txt`); the screen shows `IBYT`, `HELLO.TXT`, `Photos` and `file in a subfolder`. Earlier tests used images with cluster sizes from 512 bytes to 32 KiB; not yet on real hardware.

```
ibyt_bare
import <BasicBare.ibyt>
import <Disk.ibyt>
import <ExFat.ibyt>

byte Buf[64]                                       // zero bytes at the end terminate the text

Start{
    prepare $base: 0x81, $work: 0                  // second drive, the partition starts at sector 0
    call ExFat.Mount(keep base, keep work, keep temp, focus counter)
    goto_flag not_carry Failed↓

    call ExFat.Label(focus base)
    prepare $base
    call BasicBare.Print(keep base, item)          // drive name
    prepare $pBase: "\n"
    call BasicBare.Print(keep base, item)

    prepare $pBase: "/"
    call ExFat.DirOpen(keep base, keep work, keep temp, focus counter)
    goto_flag not_carry Failed↓
    ->Next
        call ExFat.DirNext(keep base, keep work, keep temp, focus value, focus unit, focus counter)
        goto_flag not_carry Listed↓
        call ExFat.Name(focus base)
        prepare $base
        call BasicBare.Print(keep base, item)
        prepare $pBase: "\n"
        call BasicBare.Print(keep base, item)
        goto Next↑

    ->Listed
        prepare $pBase: "/Photos/a.txt"
        call ExFat.Open(keep base, keep work, keep temp, focus counter)
        goto_flag not_carry Failed↓
        prepare $pTemp: Buf, $work: 40
        call ExFat.Read(keep base, keep work, keep temp, focus counter)   // $counter bytes are in Buf
        prepare $pBase: Buf
        call BasicBare.Print(keep base, item)
        goto Stop↓

    ->Failed
        prepare $pBase: "Error\n"
        call BasicBare.Print(keep base, item)
    ->Stop
    goto Stop↑
}
```

The partition is found by `Fat.Scan` / `Fat.Part` (type 5 = exFAT, start sector in `$counter`). A whole drive without a partition table starts at sector 0 (as in the example).

## Use in a program (a folder listing with sizes)

A file manager, a photo viewer or a loader shows what is on a stick before it opens anything: `DirOpen`, then `DirNext` until Carry = 0, `Name` for the name, `$counter` for the size and `$unit` for the attributes (bit 4 = folder). The size (`$counter`) and the attributes (`$unit`) stay in their registers while the name is printed. Compiled and run in QEMU with the same image: `HELLO.TXT  26 bytes` and `Photos  <folder>`.

```
ibyt_bare
import <BasicBare.ibyt>
import <Disk.ibyt>
import <ExFat.ibyt>

Start{
    prepare $base: 0x81, $work: 0
    call ExFat.Mount(keep base, keep work, keep temp, focus counter)
    goto_flag not_carry Failed↓
    prepare $pBase: "/"
    call ExFat.DirOpen(keep base, keep work, keep temp, focus counter)
    goto_flag not_carry Failed↓
    ->Next
        call ExFat.DirNext(keep base, keep work, keep temp, focus value, focus unit, focus counter)
        goto_flag not_carry Stop↓
        call ExFat.Name(focus base)
        prepare $base
        call BasicBare.Print(keep base, item)
        $value: $unit                              // $counter (size) and $unit (attributes) stay in their registers
        $value &: 16                               // bit 4 = directory
        compare ($value > 0) goto_true Folder↓
        prepare $pBase: "  "
        call BasicBare.Print(keep base, item)
        $base: $counter
        prepare $base
        call BasicBare.PrintInt(keep base, item)
        prepare $pBase: " bytes"
        call BasicBare.Print(keep base, item)
        goto Line↓
        ->Folder
        prepare $pBase: "  <folder>"
        call BasicBare.Print(keep base, item)
        ->Line
        prepare $pBase: "\n"
        call BasicBare.Print(keep base, item)
        goto Next↑
    ->Failed
    prepare $pBase: "Error\n"
    call BasicBare.Print(keep base, item)
    ->Stop
    goto Stop↑
}
```

## Pitfall

Only one partition, one open file and one open directory exist at a time: a second `Open` or `DirOpen` replaces the first. `DirNext` ends with Carry = 0 both at the end of the directory (`$counter` = 0) and on an error (`$counter` = number): test `$counter` before saying "done".
Names are Unicode but come out in CP437: characters above 255 become `?`. The buffer for `Read` must lie below 1 GiB. exFAT is read only here: `FatWrite` writes to FAT drives only.

## Notes

- Files with the flag "no FAT chain" (most of those that were written in one piece) are read by ExFat with a single access, even for large read requests.
- Bytes behind the valid length of a file (preallocated space) are read by ExFat as zeros.
- Deleted entries are skipped.
- Sectors of 512 bytes only.
- Buffers must be below 1 GiB.
- ExFat calls Disk.SetDrive itself.
- The methods leave base, work and temp unchanged (except what the list names with focus); all other registers may change.

## Methods

### `ExFat.Mount(keep base, keep work, keep temp, focus counter)`

*asm method*  ·  prepare `$base@Drive, $work@Start`

```text
Mount: $base = BIOS drive, $work = start sector of the partition (Fat.Part) → mounts the exFAT drive.
Carry = 1: ok. Carry = 0: $counter (r12) = error (1 read error, 2 not exFAT, 3 layout not supported).
```

### `ExFat.Unmount(_)`

*asm method*

```text
Unmount: forgets the mounted partition, the open file and the open directory.
```

### `ExFat.BiosError(focus counter)`

*asm method*

```text
BiosError: → $counter (r12) = BIOS error code of the last failed read.
```

### `ExFat.Info(focus value, focus counter)`

*asm method*

```text
Info: → Carry = 1: $counter = bytes per cluster, $value = number of clusters. Carry = 0: nothing mounted.
```

### `ExFat.Label(focus base)`

*asm method*

```text
Label: → $pBase (r14) = name of the drive (0-terminated, may be empty). Changes: only r14.
```

### `ExFat.DirOpen(keep base, keep work, keep temp, focus counter)`

*asm method*  ·  prepare `$base@Path`

```text
DirOpen: $pBase = path (0-terminated) → opens the directory for walking through it ("/" or "" = root). Carry = 1: ok. Carry = 0: $counter (r12) = error.
```

### `ExFat.DirNext(keep base, keep work, keep temp, focus value, focus unit, focus counter)`

*asm method*

```text
DirNext: → Carry = 1: next entry: $counter (r12) = size in bytes, $value (r8) = first cluster, $unit (r9) = attributes
(bit 4 = directory, bit 0 = read-only, 1 = hidden, 2 = system); the name is then at ExFat.Name.
Carry = 0: end ($counter = 0) or error ($counter = number) or nothing open (8).
```

### `ExFat.Name(focus base)`

*asm method*

```text
Name: → $pBase (r14) = name of the last entry from DirNext (0-terminated). Changes: only r14.
```

### `ExFat.Stamp(focus counter)`

*asm method*

```text
Stamp: → $counter (r12) = time of the last change of the last entry (date and time as in FAT: bits 0-4 seconds/2, 5-10 minute,
11-15 hour, 16-20 day, 21-24 month, 25-31 year since 1980). Changes: only r12.
```

### `ExFat.Open(keep base, keep work, keep temp, focus counter)`

*asm method*  ·  prepare `$base@Path`

```text
Open: $pBase = path (0-terminated) → opens the file for reading (position 0). Carry = 1: $counter (r12) = size in bytes.
Carry = 0: $counter = error (6 not found, 7 is a directory, 8 nothing mounted).
```

### `ExFat.Read(keep base, keep work, keep temp, focus counter)`

*asm method*  ·  prepare `$temp@Target, $work@Count`

```text
Read: $pTemp = target (below 1 GiB), $work = number of bytes → reads from the current position of the open file. Carry = 1: $counter (r12) = bytes
read (smaller than asked only at the end of the file, 0 = end). Carry = 0: $counter = error (1 read error, 8 no file open, 9 damaged).
$pTemp and $work stay unchanged.
```

### `ExFat.Seek(keep base, focus counter)`

*asm method*  ·  prepare `$base@Position`

```text
Seek: $base = new position in the open file → $counter (r12) = the position (at most the size). Without an open file: 0.
```

### `ExFat.Size(focus counter)`

*asm method*

```text
Size: → $counter (r12) = size of the open file (0 without an open file).
```

### `ExFat.Pos(focus counter)`

*asm method*

```text
Pos: → $counter (r12) = current position in the open file (0 without an open file).
```



==================== Fat ====================
Fat

# Fat

**Read files from FAT drives (FAT12, FAT16, FAT32; with ibyt_bare and ibyt_app).**

## Include

```
import <Fat.ibyt>
```

Call: `call Fat.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Purpose:    reads directories and files from hard disks, SSDs and USB sticks formatted with FAT (almost all
            sticks and the EFI system partition of all PCs are formatted that way). Read only, nothing is written.
Structure:  Disk reads sectors (LBA, 512 bytes). Fat first looks for the partitions (sector 0 as a boot sector without a partition table
            "superfloppy", MBR with four entries, GPT behind the protective MBR), recognizes FAT12/16/32, NTFS and exFAT by the boot sector and
            mounts a FAT partition (Mount). After that directories can be walked through and files can be read one after the other.
Usage:      import <Disk.ibyt> and import <Fat.ibyt> (libraries do not import each other).
            prepare $base: 0x81 call Fat.Scan(keep base, keep work, keep temp, focus counter)               → Carry = 1: $counter = number of partitions (0: none found)
            prepare $base: No call Fat.Part(keep base, focus value, focus unit, focus counter)                → No from 1: $counter = start sector, $value = size in sectors,
                                                          $unit = type (1 FAT12, 2 FAT16, 3 FAT32, 4 NTFS, 5 exFAT, 6 other)
            prepare $base: 0x81, $work: 0 call Fat.Mount(keep base, keep work, keep temp, focus value, focus counter)    → mount a partition; $work = 0: the first FAT partition, otherwise the number (from 1).
                                                          Carry = 1: ok. Carry = 0: $counter = error (see below)
            call Fat.Info(focus value, focus unit, focus counter)                             → $counter = 12, 16 or 32, $value = bytes per cluster, $unit = number of clusters
            call Fat.Label(focus base)                            → $pBase = name of the drive (0-terminated, may be empty)
            call Fat.Free(keep base, keep work, keep temp, focus counter)                             → $counter = free clusters (reads the whole FAT, a few seconds on large sticks)
            prepare $pBase: "/apps" call Fat.DirOpen(keep base, keep work, keep temp, focus counter, item)         → open a directory for walking through it ("/" or "" = root)
            call Fat.DirNext(keep base, keep work, keep temp, focus value, focus unit, focus counter)                          → Carry = 1: $counter = size, $value = first cluster, $unit = attributes
                                                          (bit 4 = directory, bit 0 = read-only, 1 = hidden, 2 = system)
                                                          Carry = 0: end ($counter = 0) or read error ($counter = 1)
            call Fat.Name(focus base)                             → $pBase = name of the last entry (0-terminated)
            call Fat.Stamp(focus value, focus counter)                            → $counter = FAT date, $value = FAT time of the last entry
            prepare $pBase: "/apps/diskcheck.app" call Fat.Open(keep base, keep work, keep temp, focus counter, item)  → Carry = 1: $counter = size in bytes. Carry = 0: $counter = error
            prepare $pTemp: buffer, $work: count call Fat.Read(keep base, keep work, keep temp, keep value, keep unit, focus counter, item, admin)  → reads from the current position, Carry = 1: $counter = bytes read
                                                          (0 at the end of the file, fewer than asked only at the end)
            prepare $base: position call Fat.Seek(keep base, focus counter)              → $counter = new position (at most the size)
            call Fat.Size(focus counter)  /  call Fat.Pos(focus counter)          → $counter = size / current position of the open file
            call Fat.Unmount(_)                          → forgets the mounted partition
            call Fat.BiosError(focus counter)                        → $counter = BIOS error code of the last failed read
Errors:     1 read error (Fat.BiosError gives the code), 2 not found (path) or no FAT partition, 3 wrong kind (file instead of
            directory or the other way round), 4 this partition number does not exist, 5 this partition is not FAT, 6 NTFS (not
            supported), 7 exFAT (not supported), 8 nothing mounted or no file open, 9 cluster chain damaged.
Paths:      separator / or \, upper and lower case do not matter, long file names (Unicode is mapped to ASCII and the German umlauts of the
            PC character set CP437, otherwise ?). "." and ".." in a directory are skipped by DirNext and are not understood in paths.
            Exactly one partition is always mounted, with one file / one directory open.
Notes:      Sectors of 512 bytes (Mount reports other sizes as not FAT). Extended partitions (logical drives in the MBR) are
            not searched. Buffers must be below 1 GiB. Fat calls Disk.SetDrive itself (the drive of Mount/Scan).
            The methods change only their output registers and rax, rcx, rdx, rsi, rdi, r11.
```

## Example

Mount the second drive (for example a USB stick), list `/apps` and read a file in pieces (tested in QEMU with FAT12, FAT16 and FAT32, MBR and GPT; not yet on real hardware):

```
ibyt_bare
import <BasicBare.ibyt>
import <Disk.ibyt>
import <Fat.ibyt>

byte Buf[4096]

Start{
    $base@Drive: 0x81                // second drive (see Disk.Info)
    $work@Partition: 0               // 0 = the first FAT partition
    prepare $base@Drive, $work@Partition
    call Fat.Mount(keep base, keep work, keep temp, focus value, focus counter)
    goto_flag not_carry Failed

    $pBase@Path: "/apps"
    prepare $base@Path
    call Fat.DirOpen(keep base, keep work, keep temp, focus counter, item)
    goto_flag not_carry Failed

    ->Next->
        call Fat.DirNext(keep base, keep work, keep temp, focus value, focus unit, focus counter)
        goto_flag not_carry End
        call Fat.Name(focus base)           // $pBase = Name
        prepare $base@Text
        call BasicBare.Print(keep base, item)
        $base@Char: 10
        prepare $base@Char
        call BasicBare.PutChar(keep base, item, admin)
        goto Next↑

    ->End->
        $pBase@Path: "/apps/diskcheck.app"
        prepare $base@Path
        call Fat.Open(keep base, keep work, keep temp, focus counter, item)
        goto_flag not_carry Failed

        ->Read->
            $pTemp@Target: Buf
            $work@Count: 4096
            prepare $temp@Target, $work@Count
            call Fat.Read(keep base, keep work, keep temp, keep value, keep unit, focus counter, item, admin)
            goto_flag not_carry Failed
            compare ($counter@Got = 0) goto_true Done
            // ... $counter bytes are in Buf ...
            goto Read↑

    ->Done->
        exit

    ->Failed->
        $pBase@Text: "Error\n"
        prepare $base@Text
        call BasicBare.Print(keep base, item)
        exit
}
```

## Notes

- **Read only.** Fat writes nothing to the drive.
- **One partition, one file.** Exactly one partition is always mounted and one file or directory is open. If you need several files at the same time, read them one after the other.
- **Partitions.** `Scan` recognizes drives without a partition table (a boot sector in sector 0, for example floppy disks and some sticks), MBR (four entries) and GPT (the first 64 entries, at most 16 are remembered). Extended partitions with logical drives in the MBR are not searched. The type of a partition comes from the boot sector, not from the type byte of the table.
- **FAT12/16/32.** Fat recognizes FAT32 by the fields of the boot sector (like Linux), FAT12 and FAT16 by the number of clusters. NTFS and exFAT are recognized and rejected with errors 6 and 7, so that a program can say "this is NTFS" instead of "empty".
- **Names.** Long names (VFAT) are read; characters above 255 become `?`, the German umlauts and the ß are given in the PC character set CP437 (as BasicBare shows them too). Names in paths are compared without regard to upper/lower case. The short name (`PROGRA~1`) cannot be found if a long name exists. `DirNext` does not show the entries `.` and `..`, in paths `.` means "here", `..` is not understood.
- **Speed.** Every access goes through the BIOS (two mode switches per call). Fat reads contiguous sectors of a cluster in one call; files with large clusters (`$work` large) are therefore much faster than many small reads. `Free` reads the whole FAT.
- **Sector size.** Only drives with 512 bytes per sector (like Disk).

## Methods

### `Fat.Scan(keep base, keep work, keep temp, focus counter)`

*asm method*

```text
Scan: $base = BIOS drive → looks for the partitions. Carry = 1: $counter (r12) = number of partitions (0 = none, not even a single
boot sector). Carry = 0: sector 0 not readable, $counter = BIOS error code. Unmounts a mounted partition.
```

### `Fat.Part(keep base, focus value, focus unit, focus counter)`

*asm method*

```text
Part: $base = number (from 1) of a partition from Scan (or Mount) → Carry = 1: $counter = start sector, $value (r8) = size in sectors,
$unit (r9) = type (1 FAT12, 2 FAT16, 3 FAT32, 4 NTFS, 5 exFAT, 6 other). Carry = 0: there is no such number.
```

### `Fat.Mount(keep base, keep work, keep temp, focus value, focus counter)`

*asm method*

```text
Mount: $base = BIOS drive, $work = partition (0 = the first FAT partition, otherwise the number from Scan from 1) → mounts it.
Carry = 1: ok. Carry = 0: $counter (r12) = error (1 read error, 2 no FAT partition, 4 number does not exist, 5 not FAT, 6 NTFS, 7 exFAT).
```

### `Fat.Unmount(_)`

*asm method*

```text
Unmount: forgets the mounted partition and the open file. Changes: nothing.
```

### `Fat.BiosError(focus counter)`

*asm method*

```text
BiosError: → $counter (r12) = BIOS error code of the last failed read. Changes: only r12.
```

### `Fat.Info(focus value, focus unit, focus counter)`

*asm method*

```text
Info: → Carry = 1: $counter (r12) = 12, 16 or 32, $value (r8) = bytes per cluster, $unit (r9) = number of clusters.
Carry = 0: nothing mounted.
```

### `Fat.Label(focus base)`

*asm method*

```text
Label: → $pBase (r14) = name of the drive from the boot sector (0-terminated, at most 11 characters, may be empty). Changes: only r14.
```

### `Fat.Free(keep base, keep work, keep temp, focus counter)`

*asm method*

```text
Free: → Carry = 1: $counter (r12) = free clusters. Reads the whole FAT (about 8000 sectors on a 32 GB stick, a few seconds).
Carry = 0: nothing mounted (error 8) or read error (error 1).
```

### `Fat.DirOpen(keep base, keep work, keep temp, focus counter, item)`

*asm method*

```text
DirOpen: $pBase = path of a directory ("/" or "" = root) → Carry = 1: ready for DirNext. Carry = 0: $counter = error (1, 2, 3, 8).
```

### `Fat.DirNext(keep base, keep work, keep temp, focus value, focus unit, focus counter)`

*asm method*

```text
DirNext: → Carry = 1: next entry: $counter (r12) = size in bytes, $value (r8) = first cluster, $unit (r9) = attributes;
the name is then at Fat.Name. Carry = 0: end ($counter = 0) or read error ($counter = 1) or nothing open (8).
```

### `Fat.Name(focus base)`

*asm method*

```text
Name: → $pBase (r14) = name of the last entry of DirNext (or of the end of the path of Open), 0-terminated. Changes: only r14.
```

### `Fat.Stamp(focus value, focus counter)`

*asm method*

```text
Stamp: → $counter (r12) = FAT date (bits 0-4 day, 5-8 month, 9-15 year since 1980), $value (r8) = FAT time (bits 0-4 seconds/2, 5-10 minute,
11-15 hour) of the last entry of DirNext. Changes: r12, r8.
```

### `Fat.Open(keep base, keep work, keep temp, focus counter, item)`

*asm method*

```text
Open: $pBase = path of a file → Carry = 1: opened, $counter (r12) = size in bytes, read position 0. Carry = 0: $counter = error (1, 2, 3 = is a
directory, 8 = nothing mounted). Only one file is open at a time.
```

### `Fat.Read(keep base, keep work, keep temp, keep value, keep unit, focus counter, item, admin)`

*asm method*

```text
Read: $pTemp = target (below 1 GiB), $work = number of bytes → reads from the current position of the open file. Carry = 1: $counter (r12) = bytes
bytes (smaller than asked only at the end of the file, 0 = end). Carry = 0: $counter = error (1 read error, 8 no file open, 9 chain damaged);
what was read before is in the buffer. $pTemp and $work stay unchanged.
```

### `Fat.Seek(keep base, focus counter)`

*asm method*

```text
Seek: $base = new position in the open file (limited to the size) → $counter (r12) = new position. Carry = 0: no file open (8).
```

### `Fat.Size(focus counter)`

*asm method*

```text
Size: → $counter (r12) = size of the open file (0 without an open file). Changes: only r12.
```

### `Fat.Pos(focus counter)`

*asm method*

```text
Pos: → $counter (r12) = current read position of the open file (0 without an open file).
```




==================== FatWrite ====================
FatWrite

# FatWrite

**Save files to FAT drives: Save, Mkdir, Delete (FAT12, FAT16, FAT32; with ibyt_bare and ibyt_app).**

## Include

```
import <BasicBare.ibyt>
import <Bios.ibyt>
import <Disk.ibyt>
import <Fat.ibyt>
import <FatWrite.ibyt>
```

Call: `call FatWrite.Method(...)` (register lists and effects are given at the methods below). Mount the partition with `Fat.Mount` first, exactly as for reading.

## Overview

```text
Purpose:    Writes a file to the partition mounted with Fat: an existing file is replaced, a new one is created (short name 8.3, or a long name
            with a short-name alias, as Windows and Linux do it). ASCII names only. Also Mkdir (create a folder) and Delete (delete a file or an empty folder).
            The time stamps come from the clock of the computer (CMOS).
Flow:       For an existing file new clusters are allocated and written first, then the entry is switched over, and at the end the old
            clusters are freed. With an error before that the old file stays untouched.
Errors:     In $counter when Carry = 0:  1 read error, 2 path (folder) not found, 3 target is a directory or a part before it is not one,
            8 nothing mounted, 10 disk full, 11 write error, 12 directory full, 13 name not allowed (Delete: root or no name),
            14 file is write-protected, 15 short name already taken (too many similar names).
            Delete in addition: 17 folder is not empty.  Mkdir in addition: 16 exists already.
Notes:      Buffers below 1 GiB. All FAT copies are written. FSInfo (FAT32) is set to "unknown". The methods change only rax, rcx, rdx, rsi, rdi, r11
            and $counter. After the call no file and no directory is open any more (Fat is reset).
Tested:     In QEMU on a FAT16 drive (second drive, BIOS drive 0x81): folder and file created, file replaced, file deleted; fsck.fat reports no error.
            Not yet tested on real hardware.
```

## Methods

### `FatWrite.Save(keep base, keep work, keep temp, keep value, keep unit, focus counter, item, admin)`

*asm method*  ·  prepare `$base@Path, $temp@Data, $work@Count`

```text
Save: $pBase = path, $pTemp = data, $work = number of bytes → saves the file (replaces a file of the same name).
Carry = 1: done. Carry = 0: $counter = error (see Errors).
```

### `FatWrite.Delete(keep base, keep work, keep temp, keep value, keep unit, focus counter, item)`

*asm method*  ·  prepare `$base@Path`

```text
Delete: $pBase = path of a file or an empty folder → deletes it. Carry = 1: done. Carry = 0: $counter = error (like Save; in addition 17 = folder is not empty).
```

### `FatWrite.Mkdir(keep base, keep work, keep temp, keep value, keep unit, focus counter, item, admin)`

*asm method*  ·  prepare `$base@Path`

```text
Mkdir: $pBase = path of the new folder (the folder before it must exist) → creates it (with . and ..). Carry = 1: done.
Carry = 0: $counter = error (like Save; in addition 16 = exists already).
```

## Example

```
ibyt_bare
import <BasicBare.ibyt>
import <Bios.ibyt>
import <Disk.ibyt>
import <Fat.ibyt>
import <FatWrite.ibyt>

// Writes a folder and a text file to the second drive (BIOS drive 0x81, for example a USB stick), then deletes nothing.
Start{
    prepare $base@Drive: 0x81, $work@Partition: 0
    call Fat.Mount(keep base, keep work, keep temp, focus value, focus counter)
    goto_flag not_carry Failed

    prepare $pBase@Path: "/docs"
    call FatWrite.Mkdir(keep base, keep work, keep temp, keep value, keep unit, focus counter, item, admin)
    goto_flag not_carry Failed

    prepare $pBase@Path: "/docs/note.txt", $pTemp@Data: "Hello from ibyt\n", $work@Count: 16
    call FatWrite.Save(keep base, keep work, keep temp, keep value, keep unit, focus counter, item, admin)
    goto_flag not_carry Failed

    prepare $pBase@Text: "saved\n"
    call BasicBare.Print(keep base, item)
    exit

    ->Failed
    prepare $base@Code: $counter                         // the error code of Mount or of FatWrite stands in $counter
    call BasicBare.PrintInt(keep base, item)
    prepare $pBase@Text: " = error\n"
    call BasicBare.Print(keep base, item)
}
```

Output `saved`. Tested with a second QEMU drive (`-drive format=raw,file=fat.img,if=ide,index=1`, made with `mkfs.vfat -C -F 16 fat.img 20480`):
`/docs/note.txt` is there with the text `Hello from ibyt`.

## Use in a program (replace a file, delete another, keep going when a folder exists)

A program that saves its data on every run calls `Mkdir` for its folder (error 16 means it is there already and is fine), then `Save` for each file:
a file of the same name is replaced safely, and when something goes wrong before the switch-over the old file stays as it was.

```
ibyt_bare
import <BasicBare.ibyt>
import <Bios.ibyt>
import <Disk.ibyt>
import <Fat.ibyt>
import <FatWrite.ibyt>

// Replace a file and delete another one. A folder that exists already (error 16) is fine.
Start{
    prepare $base@Drive: 0x81, $work@Partition: 0
    call Fat.Mount(keep base, keep work, keep temp, focus value, focus counter)
    goto_flag not_carry Failed

    prepare $pBase@Path: "/docs"
    call FatWrite.Mkdir(keep base, keep work, keep temp, keep value, keep unit, focus counter, item, admin)
    goto_flag carry Made
    compare ($counter != 16) goto_true Failed            // 16 = the folder is there already, anything else is a real error
    ->Made

    prepare $pBase@Path: "/docs/note.txt", $pTemp@Data: "Second version, now a bit longer\n", $work@Count: 33
    call FatWrite.Save(keep base, keep work, keep temp, keep value, keep unit, focus counter, item, admin)   // replaces the old file
    goto_flag not_carry Failed

    prepare $pBase@Path: "/docs/old.txt"
    call FatWrite.Delete(keep base, keep work, keep temp, keep value, keep unit, focus counter, item)
    goto_flag not_carry Failed

    prepare $pBase@Text: "done\n"
    call BasicBare.Print(keep base, item)
    exit

    ->Failed
    prepare $base@Code: $counter
    call BasicBare.PrintInt(keep base, item)
    prepare $pBase@Text: " = error\n"
    call BasicBare.Print(keep base, item)
}
```

Output `done`. After the run `/docs/note.txt` holds the second text (33 bytes) and `/docs/old.txt` is gone.

## Pitfall

`Save` and `Delete` end every time with Fat reset: open files and directory walks of `Fat` are closed afterwards, so mount or open again if you want to read on.
Check the carry and keep the error code from `$counter` before the next call changes it. Only ASCII names; a name that is not allowed is refused (error 13).



==================== Float ====================
Float

# Float

**Floating-point numbers: check text, normalize and convert from/to float32**

## Include

```
import <Float.ibyt>
```

Call: `call Float.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Purpose:    Normalize checks a number text and appends ".0" if there is no dot.
            FromText reads a number text as float32, ToText writes a float32 with a fixed number of decimal places.
```

## Methods

### `Float.Normalize(keep base, item, admin)`

*asm method*

```text
Float.Normalize: checks a number text and appends ".0" if there is no point. $base = 0-terminated text (after the 0, 2 bytes must be free).
Carry = 1: valid. Carry = 0: invalid, text unchanged. $base is preserved.
```

### `Float.FromText(_, keep base, focus counter, item, admin)`

*asm method* · Preparation: `prepare $base@Text`

```text
$base = 0-terminated text: optional "-", digits, one "." or ",", digits. No exponent, no blanks.
At most 18 digits are used (further decimal places are ignored).
Carry = 1: $counter = the float32 bits (lower 32 bits). Carry = 0: not a number or too large.
```

### `Float.ToText(_, keep base, keep temp, keep work, focus counter, item, admin)`

*asm method* · Preparation: `prepare $base@Bits, $temp@Dest, $work@Decimals`

```text
Writes a float32 with a fixed number of decimal places (rounded, with a point) to $temp (at least 32 bytes). $base = float32 bits,
$work = decimal places 0..9. Carry = 1: $counter = length. Carry = 0: NaN, infinite, too large or more than 9 places.
Largest value: about 9e18 divided by 10 to the power of the number of places.
```

A float32 has only about seven valid digits: 16777217 becomes 16777216, and 4.85 is printed with one place as 4.8,
because 4.85 in binary is slightly below. For money and counters an integer field with fixed decimal places is better.

## Example

```
import <Basic.ibyt>
import <Float.ibyt>

byte Number[16]: "42"

Start{
    // "42" becomes "42.0" (after the 0, 2 bytes must be free)
    $pBase@Value: Number
    prepare $base@Value
    call Float.Normalize(keep base, item, admin)
    goto_flag not_carry Failed
    prepare $base@Value
    call Basic.Print(keep base, item, admin)           // 42.0
    exit

    ->Failed->
        $pBase@Text: "not a number\n"
        prepare $base@Text
        call Basic.Print(keep base, item, admin)
}
```



==================== Fs ====================
Fs

# Fs

**Check, delete and rename files and directories (Linux only, builds on Sys).**

## Include

```
import <Fs.ibyt>
```

Call: `call Fs.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Conventions like Sys: $base = path (0-terminated), with two paths $temp is the second one.
Result: carry = 1 yes or ok. carry = 0 no or error, $counter = error number (2 = does not exist, 13 = no permission).
The paths stay unchanged ($base and $temp are keep).
```

## Dependency

Fs builds on **Sys**. Sys must be imported before Fs, otherwise the compiler reports "The module you tried to import could not be found" at the first place that calls `Sys.`.

## Example

Does a path exist? (tested, output `yes`):

```
import <Basic.ibyt>
import <Sys.ibyt>
import <Fs.ibyt>

Start{
    $pBase@Path: "/tmp"
    prepare $base@Path
    call Fs.Exists(_, keep base, focus counter)
    goto_flag carry Da

    $pBase@Text: "no\n"
    prepare $base@Text
    call Basic.Print(keep base, item, admin)
    exit

    ->Da->
        $pBase@Text: "ja\n"
        prepare $base@Text
        call Basic.Print(keep base, item, admin)
}
```

## Methods

### `Fs.Exists(_, keep base, focus counter)`

*method*

```text
Exists: does the path exist (file or directory)? carry = 1: yes
```

### `Fs.Size(_, keep base, temp, focus counter)`

*method*

```text
Size: size of the file in bytes. Result: $counter. For directories the size of the entry (usually 4096).
```

### `Fs.IsDir(_, keep base, temp, work, focus counter)`

*method*

```text
IsDir: is the path a directory? carry = 1: yes.
carry = 0 and $counter = 0: the path exists, but is not a directory. carry = 0 and $counter > 0: error number.
```

### `Fs.IsFile(_, keep base, temp, work, focus counter)`

*method*

```text
IsFile: is the path an ordinary file? carry = 1: yes. Otherwise like IsDir.
```

### `Fs.Delete(_, keep base, focus counter)`

*method*

```text
Delete: deletes a file (not a directory).
```

### `Fs.MakeDir(_, keep base, focus counter)`

*method*

```text
MakeDir: creates a directory (permissions 0755). If it exists already: carry = 0, $counter = 17.
```

### `Fs.RemoveDir(_, keep base, focus counter)`

*method*

```text
RemoveDir: deletes an empty directory.
```

### `Fs.Rename(_, keep base, keep temp, focus counter)`

*method*

```text
Rename: renames $base to $temp (or moves within the same file system). An existing file $temp is replaced.
```




==================== Game ====================
Game

# Game

**Building blocks for BareMetal games: frame clock, keys, tile sheet and sprites, tile map, collision (graphics only; ibyt_bare and ibyt_app).**

## Include

```
import <BasicBare.ibyt>
import <Keyboard.ibyt>
import <Bios.ibyt>
import <Paging.ibyt>
import <Vbe.ibyt>
import <Gfx.ibyt>
import <Clock.ibyt>
import <Game.ibyt>
```

Call: `call Game.Method(...)` (register lists and effects are given at the methods below). Text mode stays with ConsoleGfx. For keys that are independent of the frame rate add `Input.ibyt` (see Input).

## Overview

```text
Purpose:    Takes the always-the-same work off a game like Tetris, Snake or a small jump-and-run: switch on the back buffer,
            draw with a fixed frame rate, poll keys as a bit mask, draw tiles from a picture sheet, check rectangles for collision.
Flow:       Gfx.OpenBest (graphics mode) -> Game.Init (back buffer, clock, keyboard) -> loop: Poll, compute, draw, Frame.
Data:       Key bits GK_LEFT 1, GK_RIGHT 2, GK_UP 4, GK_DOWN 8, GK_FIRE 16, GK_ESC 32, GK_ENTER 64, GK_PAUSE 128, GK_BOMB 256 (public defines).
Notes:      Random numbers and sound come from Clock (Clock.Rand, Clock.Tone, Clock.Pump; call Pump every round).
            Demos: apps/gamedemo/Main.ibyt (map, sprite, collision, points, sound), apps/cave/Main.ibyt (complete cave game).
```

## Methods

### `Game.Init(keep base)`

*asm method*  ·  prepare `$base@Buffer`

```text
Init: $base = back buffer (Gfx.BackSize bytes in mapped memory, free). Starts keyboard and clock; from now on all drawing goes into the buffer.
Carry = 1: ready. Carry = 0: no graphics mode open. Changes: rax, rcx, rdx, rsi, rdi, r11.
```

### `Game.Frame(keep base)`

*asm method*  ·  prepare `$base@Fps`

```text
Frame: $base = frames per second (1..1000). Shows the back buffer (Gfx.Present) and waits for the next tick.
If the game is more than one frame behind, the timing starts anew. Changes: rax, rcx, rdx, rsi, rdi, r11.
```

### `Game.Tick(keep base)`

*asm method*  ·  prepare `$base@Fps`

```text
Tick: like Frame, but only shows the image (Present); the program does the waiting itself, see Due. Changes: rax, rcx, rdx, rsi, rdi, r11.
```

### `Game.Due(focus counter)`

*asm method*

```text
Due: $counter = 1 if the next frame is due (the timing then goes on), otherwise 0. Use it in a waiting loop together with Poll or Input.Sample,
so that no key press is lost between two frames.
```

### `Game.Poll(focus base, focus counter)`

*asm method*

```text
Poll: fetches all waiting keys. $base = bit mask of the keys since the last Poll, $counter = last key as a character or KB_ code (0 = none).
Bits: GK_LEFT 1, GK_RIGHT 2, GK_UP 4, GK_DOWN 8, GK_FIRE 16 (space bar), GK_ESC 32, GK_ENTER 64, GK_PAUSE 128 (P), GK_BOMB 256 (B or 0).
The keyboard repeat counts as new key strokes. Changes: rax, rcx, rdx, rsi, rdi, r11.
```

### `Game.Held(focus base)`

*asm method*

```text
Held: $base = bit mask of the keys that are pressed right now (same GK_ bits as Poll). Call Poll first, it keeps the state up to date. Changes: rax, rcx.
```

### `Game.Sheet(keep base, keep work, keep temp, keep value)`

*asm method*  ·  prepare `$base@Image, $work@SheetWidth, $temp@TileWidth, $value@TileHeight`

```text
Sheet: $base = picture with all tiles (0x00RRGGBB per pixel, row by row), $work = width of the picture in pixels,
$temp = width of a tile, $value = height of a tile. All tiles have the same size and lie in a grid. Remembers the sheet for Tile and DrawMap. Changes: nothing.
```

### `Game.Tile(keep base, keep work, keep temp)`

*asm method*  ·  prepare `$base@X, $work@Y, $temp@Index`

```text
Tile: draws tile number $temp (0 = the first) at x = $base, y = $work as a sprite (Gfx.Key counts as the transparent color).
Changes: rax, rcx, rdx, rsi, rdi, r11.
```

### `Game.Map(keep base, keep work, keep temp)`

*asm method*  ·  prepare `$base@Cells, $work@Columns, $temp@Rows`

```text
Map: $base = map (one byte per cell, row by row, 0 = empty, n = tile n-1), $work = columns, $temp = rows. Changes: nothing.
```

### `Game.DrawMap(keep base, keep work)`

*asm method*  ·  prepare `$base@X, $work@Y`

```text
DrawMap: draws all cells of the map with the top left corner at x = $base, y = $work. Changes: rax, rcx, rdx, rsi, rdi, r11.
```

### `Game.Cell(keep base, keep work, focus counter)`

*asm method*  ·  prepare `$base@Column, $work@Row`

```text
Cell: $counter = value of the cell (255 outside the map). Changes: rax.
```

### `Game.CellSet(keep base, keep work, keep value)`

*asm method*  ·  prepare `$base@Column, $work@Row, $value@Cell`

```text
CellSet: sets the cell to $value; outside the map nothing happens. Changes: rax.
```

### `Game.Hit(keep base, keep temp)`

*asm method*  ·  prepare `$base@RectA, $temp@RectB`

```text
Hit: $base = pointer to rectangle A, $temp = pointer to rectangle B (four int32 each: x, y, width, height).
Carry = 1: the rectangles overlap. Changes: rax, rcx.
```

## Use in a program (a room with a wall)

The player moves with `Input.Dir`. Before a step is taken the new box is tested against every wall cell with `Game.Hit`; the step is made only when nothing is in the way, so the player stops at the wall. The loop reads the keys again and again while it waits for the next frame (`Game.Tick` and `Game.Due`).

```
ibyt_bare
import <BasicBare.ibyt>
import <Keyboard.ibyt>
import <Bios.ibyt>
import <Paging.ibyt>
import <Vbe.ibyt>
import <Gfx.ibyt>
import <Clock.ibyt>
import <Game.ibyt>
import <Input.ibyt>

define COLS: 8
define CELLS: 48                                        // 8 columns x 6 rows
define TILE: 32

byte Level[CELLS]                                  // 0 = free, 1 = wall (filled in Start)
int32 Box{ X: 0, Y: 0, W: 24, H: 24 }                    // the player
int32 Wall{ X: 0, Y: 0, W: 32, H: 32 }               // one wall cell, moved over the map for the test

// Blocked - the player box at x = $base, y = $work; $counter = 1 when it touches a wall cell, otherwise 0
prepare $base@X, $work@Y
private methode Blocked(_, base, focus counter, index, temp, value, keep work){
    Box.X: $base
    Box.Y: $work
    $counter: 0
    $index: 0
    loop ($index < CELLS){
        $pTemp: Level
        $value: $pTemp[$index]
        compare ($value = 0) goto_true Free
        Wall.X: $index                                   // column = index % COLS, row = index / COLS
        Wall.X %: COLS
        Wall.X *: TILE
        Wall.Y: $index
        Wall.Y /: COLS
        Wall.Y *: TILE
        prepare $pBase: Box, $pTemp: Wall
        call Game.Hit(keep base, keep temp)
        goto_flag not_carry Free
        $counter: 1
        return
        ->Free
        $index++
    }
}

Start{
    $temp@Space: 0x800000
    prepare $temp@Space
    call Gfx.OpenBest(base, temp, work, counter, value, unit, item, admin)
    goto_flag not_carry NoMode
    $base@Buffer: 0x2000000
    prepare $base@Buffer
    call Game.Init(keep base)

    $base: 40                                        // the player (x in xmm2, y in xmm3)
    $xmm2: $base
    $base: 56
    $xmm3: $base

    $pTemp: Level                                         // a wall in the middle of the room
    $pTemp[20]: 1
    $pTemp[21]: 1

    ->Loop->
        call Input.Sample(_, base, item, admin)
        call Input.Take(_, focus base, focus counter)
        $base &: Game.GK_ESC
        compare ($base != 0) goto_true End

        call Input.Dir(_, focus base)                    // -1, 0, +1
        $base *: 4
        $temp: $xmm2
        $base +: $temp                                   // try the step first ...
        $slot: $base                                     // (slot is not in the list of Blocked: it stays)
        $work@Y: $xmm3
        prepare $base@X, $work@Y
        call Blocked(_, base, focus counter, index, temp, value, keep work)
        compare ($counter != 0) goto_true Stay
        $base: $slot                                     // ... and take it only when nothing is in the way
        $xmm2: $base
        ->Stay

        $base@Rgb: 0x203060
        prepare $base@Rgb
        call Gfx.Color(keep counter)
        call Gfx.Clear(keep base, keep work, keep temp, keep value)
        $base@Rgb: 0x808890                              // the wall: cells 20 and 21 (row 2, columns 4 and 5)
        prepare $base@Rgb
        call Gfx.Color(keep counter)
        $base@X: 128
        $work@Y: 64
        $temp@Width: 64
        $value@Height: 32
        prepare $base@X, $work@Y, $temp@Width, $value@Height
        call Gfx.Fill(keep base, keep work, keep temp, keep value, keep unit, keep counter, item, admin)
        $base@Rgb: 0xFFD000
        prepare $base@Rgb
        call Gfx.Color(keep counter)
        $base@X: $xmm2
        $work@Y: $xmm3
        $temp@Width: 24
        $value@Height: 24
        prepare $base@X, $work@Y, $temp@Width, $value@Height
        call Gfx.Fill(keep base, keep work, keep temp, keep value, keep unit, keep counter, item, admin)

        $base@Fps: 60
        prepare $base@Fps
        call Game.Tick(keep base)
        ->Wait->
            call Input.Sample(_, base, item, admin)
            call Clock.Pump(keep base)
            call Game.Due(focus counter)
            compare ($counter = 0) goto_true Wait↑
        goto Loop↑

    ->End->
        call Gfx.Close(_)
        exit

    ->NoMode->
        $pBase@Text: "no graphics mode\n"
        prepare $base@Text
        call BasicBare.Print(keep base, item)
}
```

Tested in QEMU: the square runs to the right and stops in front of the wall at x = 104.

## Pitfall

- Pass arrays as pointers: `prepare $pBase: Pic` (not `$base: Pic`, which loads the **content**).
- `Poll` delivers key strokes (with the repeat of the keyboard), `Held` the continuous state. For walking and steering use `Held` or `Input`, for menu, pause and shooting `Poll`.
- The back buffer (`Gfx.BackSize` bytes, 1024x768 = 3 MB) must be in mapped memory and free (0x2000000 is usual).
- `Frame` calls `Clock.Ms` all the time; otherwise `Ms` must run at least every 50 ms.

## Example

```
ibyt_bare
import <BasicBare.ibyt>
import <Keyboard.ibyt>
import <Bios.ibyt>
import <Paging.ibyt>
import <Vbe.ibyt>
import <Gfx.ibyt>
import <Clock.ibyt>
import <Game.ibyt>

Start{
    $temp@Space: 0x800000
    prepare $temp@Space
    call Gfx.OpenBest(base, temp, work, counter, value, unit, item, admin)
    goto_flag not_carry NoMode

    $base@Buffer: 0x2000000                          // start back buffer, clock and keyboard
    prepare $base@Buffer
    call Game.Init(keep base)

    $base: 100                                       // the square: x waits in xmm2
    $xmm2: $base

    ->Loop->
        call Game.Poll(focus base, focus counter)    // $base = key bit mask
        $index: $base@Keys                           // the keys stay in index until the picture is drawn
        $base &: Game.GK_ESC
        compare ($base != 0) goto_true End

        $work: $xmm2                                 // arrow left / right moves the square
        $base: $index
        $base &: Game.GK_LEFT
        compare ($base = 0) goto_true NotLeft
        $work -: 8

        ->NotLeft->
        $base: $index
        $base &: Game.GK_RIGHT
        compare ($base = 0) goto_true NotRight
        $work +: 8

        ->NotRight->
        $xmm2: $work
        $base@Rgb: 0x203060                          // background
        prepare $base@Rgb
        call Gfx.Color(keep counter)
        $base@X: 0
        $work@Y: 0
        $temp@Width: 2000
        $value@Height: 2000
        prepare $base@X, $work@Y, $temp@Width, $value@Height
        call Gfx.Fill(keep base, keep work, keep temp, keep value, keep unit, keep counter, item, admin)

        $base@Rgb: 0xFFD000                          // square 32 x 32
        prepare $base@Rgb
        call Gfx.Color(keep counter)
        $base@X: $xmm2
        $work@Y: 100
        $temp@Width: 32
        $value@Height: 32
        prepare $base@X, $work@Y, $temp@Width, $value@Height
        call Gfx.Fill(keep base, keep work, keep temp, keep value, keep unit, keep counter, item, admin)

        $base@Fps: 60                                // show and wait for the next tick
        prepare $base@Fps
        call Game.Frame(keep base)
        goto Loop↑

    ->End->
        call Gfx.Close(_)
        exit

    ->NoMode->
        $pBase@Text: "no graphics mode\n"
        prepare $base@Text
        call BasicBare.Print(keep base, item)
}
```



==================== Gfx ====================
Gfx

# Gfx

**Drawing in graphics mode: pixels, rectangles, lines, text (only with ibyt_bare and ibyt_app; 32 bits per pixel).**

## Include

```
import <Gfx.ibyt>
```

Call: `call Gfx.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Purpose:    A program switches to graphics mode itself and draws on the screen. ibytBMS stays in text mode; Gfx
            is for programs that want graphics (games, diagrams, a desktop). A pixel is a 32-bit value in the frame buffer.
Method:     Open uses Vbe to look for a mode (width x height x 32), switches it on and makes sure with Paging.MapAll that the
            frame buffer (usually above 1 GiB) is reachable. Drawing goes directly into the frame buffer. The 8x16 character
            set comes from the BIOS (Vbe.Font). Everything is fitted to the screen edge (clipping): coordinates outside
            do no harm. Coordinates are signed (top left = 0, 0).
Usage:      prepare $base: 1024, $work: 768, $temp: 0x800000 call Gfx.Open(base, temp, keep work, counter, keep value, keep unit, item, admin)      → Carry = 1: graphics mode on.
                                 Carry = 0: the mode does not exist (program stays in text mode; try another size).
                                 $temp = room for page tables (4096-aligned, 4096 bytes free per GiB), see Paging.MapAll.
                                 If the program has already called Paging.MapAll, the room is not needed.
            prepare $base: 0xRRGGBB call Gfx.Color(keep counter)                  current drawing color (red, green, blue 0..255 each)
            prepare $base: x, $work: y call Gfx.Pixel(keep base, keep work, admin)            one pixel
            prepare $base: x, $work: y, $temp: width, $value: height call Gfx.Fill(keep base, keep work, keep temp, keep value, keep unit, keep counter, item, admin)      filled rectangle
            prepare $base: x0, $work: y0, $temp: x1, $value: y1 call Gfx.Line(keep base, keep work, keep temp, keep value, keep unit, keep counter, item, admin)      line from (x0,y0) to (x1,y1)
            prepare $base: x, $work: y, $value: character call Gfx.Char(keep base, keep work, keep value, keep unit, item, admin)   one character (8x16)
            prepare $base: x, $work: y, $pTemp: text call Gfx.Text(keep base, keep work, keep temp, keep value, keep unit)    text, 0-terminated; line break at character 10
            call Gfx.Clear(keep base, keep work, keep temp, keep value)                                  fill the whole screen with the color
            prepare $base: 0xRRGGBB call Gfx.Rgb(keep base, focus counter)                    → $counter = pixel value (without setting the color)
            prepare $base: pixel value call Gfx.ColorRaw(keep base)              set the color as a ready pixel value
            call Gfx.Close(_)                                  back to text mode (call before the end of the program!)
Notes:      Width, height, frame, pitch are asked from Vbe. The frame buffer is mapped uncached: filling large areas
            takes a few milliseconds on real hardware. Character set: text is on a transparent background (only
            the letter pixels are set); if you want a background, fill first with Fill. Modes with 8 or 16 bits per pixel
            are not supported (Open looks for 32 bits). The methods other than Open, Close and Clear change only rax, rcx, rdx, rsi,
            rdi, r11 (all other registers are kept).
```

## Methods

### `Gfx.Init(keep base, keep counter)`

*asm method*  ·  prepare `$base@Space`

```text
Init: takes over the mode switched on with Vbe (32 bits per pixel). $base = room for page tables as in Open. Carry = 1: ready.
Carry = 0: no 32-bit graphics mode switched on or the frame buffer is not reachable. Changes: rax, rcx, rdx, rsi, rdi, r11, r12.
```

### `Gfx.Open(base, temp, keep work, counter, keep value, keep unit, item, admin)`

*method*  ·  prepare `$base@Width, $work@Height, $temp@Space`

```text
Open: $base = width, $work = height, $temp = room for page tables → graphics mode on. Carry = 1: done (color white).
Carry = 0: nothing changed or back in text mode. Changes: rax, rcx, rdx, rsi, rdi, r11, r8, r9, r12.
```

### `Gfx.Close(_)`

*asm method*

```text
Close: back to 80x25 text mode. The screen is cleared. Changes: rax, rcx, rdx, rsi, rdi, r11.
```

### `Gfx.Rgb(keep base, focus counter)`

*asm method*  ·  prepare `$base@Rgb`

```text
Rgb: $base = 0xRRGGBB → $counter (r12) = pixel value for this mode. Does not set the color. Changes: rax, rcx, r12.
```

### `Gfx.Color(keep counter)`

*asm method*  ·  prepare `$base@Rgb`

```text
Color: $base = 0xRRGGBB → current drawing color. Changes: rax, rcx, rdx, rsi, rdi, r11 (and r12 is kept).
```

### `Gfx.ColorRaw(keep base)`

*asm method*  ·  prepare `$base@Pixel`

```text
ColorRaw: $base = ready pixel value → current drawing color. Changes: nothing.
```

### `Gfx.Pixel(keep base, keep work, admin)`

*asm method*  ·  prepare `$base@X, $work@Y`

```text
Pixel: $base = x, $work = y → one pixel in the current color. Outside of the screen: nothing. Changes: rax, rdi.
```

### `Gfx.Fill(keep base, keep work, keep temp, keep value, keep unit, keep counter, item, admin)`

*asm method*  ·  prepare `$base@X, $work@Y, $temp@Width, $value@Height`

```text
Fill: $base = x, $work = y, $temp = width, $value = height → filled rectangle in the current color, cut off at the edge.
Changes: rax, rcx, rdx, rsi, rdi, r11.
```

### `Gfx.Clear(keep base, keep work, keep temp, keep value)`

*asm method*

```text
Clear: fills the whole screen with the current color. Changes: rax, rcx, rdx, rsi, rdi, r11.
```

### `Gfx.Line(keep base, keep work, keep temp, keep value, keep unit, keep counter, item, admin)`

*asm method*  ·  prepare `$base@X0, $work@Y0, $temp@X1, $value@Y1`

```text
Line: $base = x0, $work = y0, $temp = x1, $value = y1 → line (Bresenham) in the current color, cut off at the edge.
Changes: rax, rcx, rdx, rsi, rdi, r11.
```

### `Gfx.Char(keep base, keep work, keep value, keep unit, item, admin)`

*asm method*  ·  prepare `$base@X, $work@Y, $value@Char`

```text
Char: $base = x, $work = y, $value = character (0..255) → one 8x16 character in the current color (only the letter pixels).
Changes: rax, rcx, rdx, rsi, rdi, r11.
```

### `Gfx.Text(keep base, keep work, keep temp, keep value, keep unit)`

*asm method*  ·  prepare `$base@X, $work@Y, $temp@Text`

```text
Text: $base = x, $work = y, $pTemp = text (0-terminated) → text in the current color, 8 pixels per character, 16 pixels per row.
Character 10 begins a new row at x. Changes: rax, rcx, rdx, rsi, rdi, r11.
```

## More methods

### `Gfx.TextScale(keep base)`

*asm method*  ·  prepare `$base@Scale`

```text
TextScale: $base = magnification 1..16 (Char and Text draw each pixel of the character set as a square). Changes: nothing.
```

### `Gfx.TextBack(keep counter)`

*asm method*  ·  prepare `$base@Rgb`

```text
TextBack: $base = 0xRRGGBB → background color of the characters (Char, Text, Number). With TextBackOff transparent again.
Changes: rax, rcx, rdx, rsi, rdi, r11 (and r12 is kept).
```

### `Gfx.TextBackOff(_)`

*asm method*

```text
TextBackOff: characters are on a transparent background again. Changes: nothing.
```

### `Gfx.Number(keep base, keep work, keep value, keep unit, keep admin)`

*asm method*  ·  prepare `$base@X, $work@Y, $value@Number`

```text
Number: $base = x, $work = y, $value = number (signed) → decimal number as text, like Text. Changes: rax, rcx, rdx, rsi, rdi, r11.
```

### `Gfx.BackSize(focus counter)`

*asm method*

```text
BackSize: $counter = bytes that a back buffer needs (width * height * 4). Changes: nothing else.
```

### `Gfx.BackOn(keep base)`

*asm method*  ·  prepare `$base@Buffer`

```text
BackOn: $base = address of a buffer with BackSize bytes (in mapped memory, free). From now on all methods draw there,
the screen changes only with Present. Carry = 1: ok, Carry = 0: no graphics mode open. Changes: rax.
```

### `Gfx.BackOff(_)`

*asm method*

```text
BackOff: draws directly on the screen again. Changes: rax.
```

### `Gfx.Present(_, item, admin)`

*asm method*

```text
Present: copies the back buffer to the screen. Carry = 0 if no back buffer is on. Changes: rax, rcx, rdx, rsi, rdi, r11.
```

### `Gfx.GetPixel(keep base, keep work, focus counter, admin)`

*asm method*  ·  prepare `$base@X, $work@Y`

```text
GetPixel: $base = x, $work = y → $counter = pixel value (0 outside). Changes: rax, rdi.
```

### `Gfx.Rect(keep base, keep work, keep temp, keep value, keep unit, keep counter)`

*asm method*  ·  prepare `$base@X, $work@Y, $temp@Width, $value@Height`

```text
Rect: $base = x, $work = y, $temp = width, $value = height → frame (1 pixel) in the current color. Changes: rax, rcx, rdx, rsi, rdi, r11.
```

### `Gfx.Circle(keep base, keep work, keep temp, keep value, keep unit, keep counter)`

*asm method*  ·  prepare `$base@X, $work@Y, $temp@Radius`

```text
Circle: $base = center x, $work = y, $temp = radius → circle line (midpoint method). Changes: rax, rcx, rdx, rsi, rdi, r11.
```

### `Gfx.Disc(keep base, keep work, keep temp, keep value, keep unit, keep counter)`

*asm method*  ·  prepare `$base@X, $work@Y, $temp@Radius`

```text
Disc: like Circle, but a filled circle. Changes: rax, rcx, rdx, rsi, rdi, r11.
```

### `Gfx.TriFill(keep base, keep work, keep temp, keep value, keep unit, keep counter, item, admin)`

*asm method*  ·  prepare `$base@X0, $work@Y0, $temp@X1, $value@Y1, $unit@X2, $counter@Y2`

```text
TriFill: $base = x0, $work = y0, $temp = x1, $value = y1, $unit = x2, $counter = y2 → filled triangle. Changes: rax, rcx, rdx, rsi, rdi, r11.
```

### `Gfx.Key(keep base)`

*asm method*  ·  prepare `$base@Rgb`

```text
Key: $base = 0xRRGGBB → transparent color for Blit (pixels of this color are not drawn). KeyOff: no transparency.
Changes: nothing.
```

### `Gfx.KeyOff(_)`

*asm method*

```text
KeyOff: no transparent color any more for Blit (cancels Key; pixels of every color are drawn again). Changes: nothing.
```

### `Gfx.SrcWidth(keep base)`

*asm method*  ·  prepare `$base@Pixels`

```text
SrcWidth: $base = pixels per row of the picture file for Blit (0 = width of the cut-out). For cut-outs from a sprite sheet.
Changes: nothing.
```

### `Gfx.Blit(keep base, keep work, keep temp, keep value, keep unit, keep item, keep admin)`

*asm method*  ·  prepare `$base@X, $work@Y, $temp@Image, $value@Width, $unit@Height`

```text
Blit: $base = x, $work = y, $temp = picture (32 bits per pixel as 0x00RRGGBB, row by row), $value = width, $unit = height
→ picture at (x, y), cut off at the edge; pixels in the key color stay transparent. Changes: rax, rcx, rdx, rsi, rdi, r11.
```

### `Gfx.OpenBest(base, temp, work, counter, value, unit, item, admin)`

*method*  ·  prepare `$temp@Space`

```text
OpenBest: tries 1024x768, then 800x600, then 640x480 (32 bits per pixel each). $temp = room for page tables as in Open.
Carry = 1: graphics mode on (width and height at Vbe.Width / Vbe.Height). Carry = 0: no mode. Changes as Open.
```

## Example

```
ibyt_bare
import <BasicBare.ibyt>
import <Keyboard.ibyt>
import <Bios.ibyt>
import <Paging.ibyt>
import <Vbe.ibyt>
import <Gfx.ibyt>

Start{
    // switch on graphics mode (1024x768, otherwise 800x600, otherwise 640x480), 0x800000 = room for page tables
    $temp@Space: 0x800000
    prepare $temp@Space
    call Gfx.OpenBest(base, temp, work, counter, value, unit, item, admin)
    goto_flag not_carry NoMode

    $base@Rgb: 0x203060                              // dark blue background
    prepare $base@Rgb
    call Gfx.Color(keep counter)
    $base@X: 0
    $work@Y: 0
    $temp@Width: 2000
    $value@Height: 2000
    prepare $base@X, $work@Y, $temp@Width, $value@Height
    call Gfx.Fill(keep base, keep work, keep temp, keep value, keep unit, keep counter, item, admin)

    $base@Rgb: 0xFFD000                              // yellow circle
    prepare $base@Rgb
    call Gfx.Color(keep counter)
    $base@X: 200
    $work@Y: 150
    $temp@Radius: 60
    prepare $base@X, $work@Y, $temp@Radius
    call Gfx.Disc(keep base, keep work, keep temp, keep value, keep unit, keep counter)

    $base@Rgb: 0xFFFFFF                              // white text
    prepare $base@Rgb
    call Gfx.Color(keep counter)
    $base@X: 40
    $work@Y: 40
    $pTemp@Text: "Hello graphics"
    prepare $base@X, $work@Y, $temp@Text
    call Gfx.Text(keep base, keep work, keep temp, keep value, keep unit)

    call Keyboard.Init(_, admin)                     // wait for a key
    ->Wait->
        call Keyboard.GetKey(_, focus base)
        compare ($base@Key = 0) goto_true Wait↑

    call Gfx.Close(_)
    exit

    ->NoMode->
        $pBase@Text: "no graphics mode\n"
        prepare $base@Text
        call BasicBare.Print(keep base, item)
}
```

## Use in a program (your own mode)

`Gfx.OpenBest` is the easy way (1024x768, then 800x600, then 640x480). A program that wants other sizes asks `Vbe` itself and lets `Gfx.Init` take over the mode: first choice 1280x1024, then 1024x768, and always `Gfx.Close` before the end.

```
ibyt_bare
import <BasicBare.ibyt>
import <Keyboard.ibyt>
import <Bios.ibyt>
import <Paging.ibyt>
import <Vbe.ibyt>
import <Gfx.ibyt>

// Choose your own mode: try 1280 x 1024 first, then 1024 x 768 (both with 32 bits per pixel)
Start{
    call Vbe.Detect(keep work, focus counter, item, admin)
    goto_flag not_carry NoVbe

    prepare $base: 1280, $work: 1024, $temp: 32
    call Vbe.FindMode(keep base, keep work, keep temp, keep value, keep unit, focus counter)
    goto_flag carry Found
    prepare $base: 1024, $work: 768, $temp: 32
    call Vbe.FindMode(keep base, keep work, keep temp, keep value, keep unit, focus counter)
    goto_flag not_carry NoMode

    ->Found
    $base@Mode: $counter                                 // FindMode delivers the mode number in $counter
    prepare $base@Mode
    call Vbe.SetMode(keep base, keep work, admin)
    goto_flag not_carry NoMode

    prepare $base@Space: 0x800000                        // room for the page tables, as with Gfx.Open
    call Gfx.Init(keep base, keep counter)
    goto_flag not_carry Leave

    prepare $base@Rgb: 0x2060A0
    call Gfx.Color(keep counter)
    call Gfx.Clear(keep base, keep work, keep temp, keep value)
    prepare $base@Rgb: 0xFFFFFF
    call Gfx.Color(keep counter)
    call Vbe.Width(focus counter)                        // the real size of the screen
    $base@X: $counter
    $base /: 2                                           // a white square in the middle
    $work@Y: 300
    $temp@Width: 40
    $value@Height: 40
    prepare $base@X, $work@Y, $temp@Width, $value@Height
    call Gfx.Fill(keep base, keep work, keep temp, keep value, keep unit, keep counter, item, admin)

    call Keyboard.Init(_, admin)
    ->Wait->
        call Keyboard.GetKey(_, focus base)
        compare ($base@Key = 0) goto_true Wait↑

    ->Leave
    call Gfx.Close(_)                                    // always back to text mode before the end
    exit

    ->NoMode
    ->NoVbe
    $pBase@Text: "no suitable graphics mode\n"
    prepare $base@Text
    call BasicBare.Print(keep base, item)
}
```

Tested in QEMU (1280 x 1024): blue screen with a white square in the middle.

## Pitfall

Call `Gfx.Close` before every end of the program, otherwise the screen stays in graphics mode and the last message cannot be read. With the back buffer on (`BackOn`) nothing appears before `Gfx.Present`. Colors are `0xRRGGBB` for `Color`, but `ColorRaw` takes the finished pixel value of the mode (see `Rgb`).



==================== GpuI915 ====================
GpuI915

# GpuI915

**Intel graphics (i915) through the kernel: memory on the card, the blitter and compute programs on the execution units (Linux only, Intel only).**

## Include

```
import <Basic.ibyt>
import <Sys.ibyt>
import <GpuI915.ibyt>
```

Call: `call GpuI915.Method(_, base, temp, work, index, focus counter, slot, value, unit)` with a `prepare` line in front (the lists and `prepare` lines are given at the methods below). The program needs the right to open `/dev/dri/renderD128` (group `render` or `video`).

## Overview

```text
Purpose:    Use the graphics chip of the computer for calculation and copying, without C, libc and Mesa: the library speaks the ioctl interface of the kernel through Sys.
Stages:     1 to 3: open, memory objects (Alloc, Free, Write, Read, Wait), GPU writes one number (Store).
            4: command batch building kit (Begin, Emit, Reloc, Submit) and the blitter (Fill, Blit).
            6: Compute on the execution units. 7: Mix (vector computing with reading and writing).
Convention: like Sys: Carry = 1 success, $counter = result. Carry = 0: $counter = errno (1 or 13 no rights, 2 no card, 22 the command checker of the kernel rejected the batch or a field is wrong, 62 timeout).
Limits:     Designed for Haswell (Gen 7.5, for example HD Graphics 4600); other generations need other commands. Linux only (not for ibyt_bare). Plan and background: ibyt-62-Gpu.md.
Tested:     Hardware: Open to Store, the building kit, the blitter, Compute and Mix run on an i5-4210M (HD 4600), 2026-11-01. The examples in this document were compiled here;
            there is no Intel GPU in this environment: `Open` fails with "no Intel graphics" (that path ran), the GPU path was not run for this document.
```

## Memory objects and the first command (stages 1 to 3)


Status 2026-11-01. **`Open` to `Store`, the building kit and the blitter run on hardware (i5-4210M, HD 4600). `Compute` (stage 6, execution units) also runs on hardware: the GPU computed the results of 65536 groups correctly.** Linux only (`needs not ibyt_bare`), Intel only, with the driver `i915` (designed for Haswell, gen 7.5). No C, no libc, no Mesa: the library speaks the ioctl interface of the kernel (`/dev/dri/renderD128`) through `Sys`. Plan and background: `ibyt-62-Gpu.md`.

Convention like `Sys`: carry = 1 success, `$counter` = result; carry = 0 error, `$counter` = errno. All methods have the full register list `(_, base, temp, work, index, counter, slot, value, unit)`.

| Method | Input | Result |
|---|---|---|
| `Open` | – | `$counter` = fd. Tries `renderD128`, `renderD129`, `card0` |
| `Close` | – | – |
| `Param` | `$base` = number (`PARAM_CHIPSET_ID` 4, `PARAM_CMD_PARSER` 28, `PARAM_REVISION` 32) | `$counter` = value |
| `Alloc` | `$base` = bytes | `$counter` = handle (memory on the card, rounded up to 4096) |
| `Free` | `$base` = handle | – |
| `Write` | `$base` = handle, `$temp` = pointer, `$work` = bytes, `$index` = offset in the object | – |
| `Read` | like `Write`, `$temp` = target buffer | – |
| `Wait` | `$base` = handle | waits at most 2 s; `$counter` = 62 (ETIME) on timeout |
| `Store` | `$base` = handle of the target, `$work` = 32-bit number, `$index` = byte offset (divisible by 4) | the **GPU** writes the number into the object |

`Store` builds a command batch from `MI_STORE_DATA_IMM` (`0x10000002`, 4 words) and `MI_BATCH_BUFFER_END` (`0x05000000`), creates it as an object, sends it with `GEM_EXECBUFFER2` to the render ring and waits. The kernel enters the target address through a relocation (batch byte 8).

Typical errors: `1` (EPERM) or `13` (EACCES) = no rights on the render node (group `render` or `video`); `22` (EINVAL) when submitting = the command checker of the kernel rejected the batch or a field is wrong; `2` (ENOENT) = no card.

Example: `apps/gpuhello/Main.ibyt`.

## Command batch building kit and blitter (stage 4)

The **blitter** is the copy unit of the card (own command stream, ring 3 = `RING_BLITTER`). It fills rectangles of 32-bit dots, copies them and combines source and target bitwise (raster operation, ROP). So the GPU works on whole buffers without a program running on the execution units.

| Method | Input | Effect |
|---|---|---|
| `Begin` | – | starts a batch of your own |
| `Emit` | `$base` = word | appends a 32-bit word (at most 60). carry = 0, `$counter` = 7 when full |
| `Reloc` | `$base` = handle, `$temp` = byte offset in the object, `$work` = 1 if the GPU writes | appends a word that the kernel overwrites with the card address (at most 8 per batch) |
| `Submit` | `$base` = ring (`RING_RENDER` 1, `RING_BLITTER` 3) | closes the batch (end + padding), submits it and waits; the library recognizes the targets from the relocations |
| `Fill` | `$base` = target, `$work` = width in dots, `$index` = height, `$slot` = row length in bytes, `$value` = color | `XY_COLOR_BLT` |
| `Blit` | `$base` = source, `$temp` = target, `$work` = width, `$index` = height, `$slot` = row length, `$value` = ROP | `XY_SRC_COPY_BLT` |

ROP: `ROP_COPY` (target = source), `ROP_XOR` (target = target xor source), `ROP_AND`, `ROP_OR`. Width and height 1 to 32767, row length at least width times 4 and below 32768, otherwise carry = 0 and `$counter` = 22. The rectangle starts at the beginning of the objects; they must be at least height times row length bytes in size.

Commands: `XY_COLOR_BLT` = `0x54300004` (6 words: command, `0x03F00000 | row length`, top left, bottom right (height << 16 | width), target address, color). `XY_SRC_COPY_BLT` = `0x54F00006` (8 words: command, `0x03000000 | ROP << 16 | row length`, target top left, target bottom right, target address, source top left, source row length, source address). The encoding comes from memory (Intel manual and Mesa), not from a source that could be retrieved here.

Example: `apps/gpubench/Main.ibyt` (fill, copy, XOR with time and MB/s, GPU against CPU, with a comparison of the results).

## Computing on the execution units (stage 6)

`Compute` starts a ready-encoded compute program (kernel) on the execution units (EU) of the card, not on the blitter.

| Method | Input | Effect |
|---|---|---|
| `Compute` | `$base` = handle of the output buffer, `$temp` = its size in bytes (multiple of 32), `$work` = number of groups, `$index` = level (0 = full kernel, 1 = only build the pipeline without walker, 2 = walker with a kernel that only ends the thread) | every group is one EU thread (SIMD8) and writes 32 bytes: eight times (group number + 1000); waits for the end |

The output buffer needs at least 32 times the group count in bytes. Errors as for `Submit`: `22` = the command checker rejected one of the compute commands, `62` = the card hangs or the kernel does not run (the kernel resets it after a few seconds).

**Layout of the batch object (4096 bytes):** bytes 0 to 183 the commands; from byte 512 the state data: kernel (512), interface descriptor (768), binding table (832), surface state (896, buffer type RAW). `STATE_BASE_ADDRESS` points surface, dynamic and instruction base at the batch object itself (relocation with handle 0 = the batch, delta 1 = modify bit). The base address of the output buffer is in the surface state at byte 900 (own relocation).

**Command sequence:** `PIPE_CONTROL` (flush, stall), `PIPELINE_SELECT` (GPGPU), `STATE_BASE_ADDRESS`, `MEDIA_VFE_STATE`, `MEDIA_INTERFACE_DESCRIPTOR_LOAD`, `GPGPU_WALKER`, `PIPE_CONTROL` (flush data cache), end. Encoding of the commands from `gen75.xml` (Mesa genxml Haswell) and the flow in Mesa's `gen7_cs_state.c`.

**The kernel** (six EU instructions, 16 bytes each): `mov(8) r112 <- r0` (message header), `shl(1) r112.2 <- r0.1 << 1` (offset in oword = group number times 2; `r0.1` is the group number X), `add(8) r113 <- r0.1 + 1000`, `send(8)` to SFID 10 (data cache) with `OWORD_BLOCK_WRITE` (type 8, control 2 oword), message length 2, without EOT; then `mov(8) r120 <- r0` and `send(8)` to SFID 7 (thread spawner) with EOT, descriptor `0x82000010`. The bit positions were checked against `brw_structs.h` from Mesa.

**Learned on the card (2026-11-01):** A compute thread does not end with a write with EOT, but with a message to the thread spawner, and bit 4 (resource select) must be set there (`0x82000010`, not `0x82000000`); otherwise the thread waits for the release of a URB entry that does not exist, and the card hangs (error 62; `/sys/class/drm/card0/error` shows `IPEHR` = last `PIPE_CONTROL`, `ACTHD` behind the batch). The right execution mask for SIMD8 is `0xFF`. The values RAW (`0x1FF`) for the surface format and type 8 (OWORD block write) are thereby confirmed on Haswell. The diagnostic stages of `Compute` (`$index` = 0 full, 1 without walker, 2 kernel with thread end only, bit 4 = URB variant) remain for future debugging.

Example: `apps/gpucompute/Main.ibyt` (four groups to look at, then 65536 groups against the CPU with time and comparison).

## Vector computing with reading and writing (stage 7)

`Mix` lets the EU read a whole array of 32-bit numbers, mix every number in 1 to 16 rounds and write the result into a second buffer.

| Method | Input | Effect |
|---|---|---|
| `Mix` | `$base` = handle of the input buffer, `$temp` = handle of the output buffer, `$work` = number of numbers (multiple of 8, at least 8), `$index` = rounds (1 to 16) | per number and round: `x = x + 0x9E3779B9; x ^= x << 13; x ^= x >> 17; x ^= x << 5`; waits for the end |

Invalid values: carry 0, `$counter` = 22. Both buffers need at least 4 times the number count in bytes. Errors as for `Compute` (`22` command checker, `62` card hangs).

**Layout:** one EU thread (SIMD8) processes eight numbers = 32 bytes. Group number × 2 is the oword offset. The kernel reads an `OWORD_BLOCK_READ` (type 0, control 2 oword, response length 1) from binding table entry 0, computes the rounds (7 EU instructions per round, copied), writes with `OWORD_BLOCK_WRITE` to entry 1 and ends with the message to the thread spawner (`0x82000010`). The state data (4608 bytes) is from byte 512 of the batch object; descriptor at 2560, binding table 2624, surfaces 2688 and 2752, base addresses as relocations (reading / writing).

**Status:** runs on hardware (2026-11-01, i5-4210M): result identical to the CPU. 1 million numbers: 1 round GPU 2938 µs against CPU 2038 µs (scalar) and 1991 µs (SSE2); 16 rounds GPU 6824 µs against 27930 µs and 6899 µs. See `claude/ibyt-65`.

Example: `apps/gpuvec/Main.ibyt` (1 048 576 numbers, 1 and 16 rounds; GPU against CPU scalar and SSE2, time and comparison).

## Methods

### `GpuI915.Open(_, base, temp, work, index, focus counter, slot, value, unit)`

*method*

```text
Open: opens the graphics card. Tries renderD128, renderD129 and card0.
```

### `GpuI915.Close(_, base, temp, work, index, focus counter, slot, value, unit)`

*method*

```text
Close: closes the card.
```

### `GpuI915.Param(_, base, temp, work, index, focus counter, slot, value, unit)`

*method*  ·  prepare `$base@Param`

```text
Param: asks the driver for a value. $base = number (PARAM_*). Result: $counter = value.
```

### `GpuI915.Alloc(_, base, temp, work, index, focus counter, slot, value, unit)`

*method*  ·  prepare `$base@Size`

```text
Alloc: creates an object. $base = size in bytes (rounded up to 4096). Result: $counter = handle.
```

### `GpuI915.Free(_, base, temp, work, index, focus counter, slot, value, unit)`

*method*  ·  prepare `$base@Handle`

```text
Free: frees an object. $base = handle.
```

### `GpuI915.Write(_, base, temp, work, index, focus counter, slot, value, unit)`

*method*  ·  prepare `$base@Handle, $temp@Data, $work@Bytes, $index@Offset`

```text
Write: copies bytes from the CPU into the object. $base = handle, $temp = pointer to the data, $work = bytes, $index = offset in the object.
```

### `GpuI915.Read(_, base, temp, work, index, focus counter, slot, value, unit)`

*method*  ·  prepare `$base@Handle, $temp@Target, $work@Bytes, $index@Offset`

```text
Read: copies bytes from the object to the CPU. $base = handle, $temp = pointer to the target buffer, $work = bytes, $index = offset in the object.
```

### `GpuI915.Wait(_, base, temp, work, index, focus counter, slot, value, unit)`

*method*  ·  prepare `$base@Handle`

```text
Wait: waits until the GPU is done with the object (at most 2 seconds). $base = handle. carry = 0 and $counter = 62 (ETIME): time ran out.
```

### `GpuI915.Store(_, base, temp, work, index, focus counter, slot, value, unit)`

*method*  ·  prepare `$base@Handle, $work@Value, $index@Offset`

```text
Store: the GPU writes a 32-bit number into an object.
$base = handle of the target, $work = number, $index = byte offset in the target (divisible by 4).
Flow: build a command batch (MI_STORE_DATA_IMM, MI_BATCH_BUFFER_END), create it as a second object, submit it, wait.
The address in the batch is filled in by the kernel itself (relocation): we do not know where the target lies in the card.
```

### `GpuI915.Begin(_, base, temp, work, index, focus counter, slot, value, unit)`

*method*

```text
Begin: starts a new batch.
```

### `GpuI915.Emit(_, base, temp, work, index, focus counter, slot, value, unit)`

*method*  ·  prepare `$base@Word`

```text
Emit: appends a 32-bit word ($base) to the batch. carry = 0 and $counter = 7 (E2BIG) if the batch is full.
```

### `GpuI915.Reloc(_, base, temp, work, index, focus counter, slot, value, unit)`

*method*  ·  prepare `$base@Handle, $temp@Offset, $work@Write`

```text
Reloc: appends a word that the kernel overwrites with the card address of an object.
$base = handle, $temp = byte offset in the object, $work = 1 if the GPU writes into the object, otherwise 0.
```

### `GpuI915.Submit(_, base, temp, work, index, focus counter, slot, value, unit)`

*method*  ·  prepare `$base@Ring`

```text
Submit: closes the batch, sends it to the ring $base (RING_RENDER or RING_BLITTER) and waits for the end.
carry = 0: $counter = errno (22 = the kernel rejected the batch, 62 = time ran out).
```

### `GpuI915.Fill(_, base, temp, work, index, focus counter, slot, value, unit)`

*method*  ·  prepare `$base@Handle, $work@Width, $index@Height, $slot@Pitch, $value@Color`

```text
Fill: the GPU fills a rectangle of 32-bit dots with a color (blitter, XY_COLOR_BLT).
$base = handle of the target, $work = width in dots, $index = height, $slot = row length in bytes (at least width times 4, below 32768), $value = color.
The rectangle begins at the start of the object. The object must have at least height times row length bytes.
```

### `GpuI915.Blit(_, base, temp, work, index, focus counter, slot, value, unit)`

*method*  ·  prepare `$base@Source, $temp@Target, $work@Width, $index@Height, $slot@Pitch, $value@Rop`

```text
Blit: the GPU combines an area of the source object with the target (blitter, XY_SRC_COPY_BLT).
$base = handle of the source, $temp = handle of the target, $work = width in dots, $index = height, $slot = row length in bytes
(the same for both), $value = ROP_COPY, ROP_XOR, ROP_AND or ROP_OR. Source and target may be the same object, the areas should then not overlap.
```

### `GpuI915.Compute(_, base, temp, work, index, focus counter, slot, value, unit)`

*method*  ·  prepare `$base@Output, $temp@Size, $work@Groups, $index@Stage`

```text
══════════════════════════════════════════════════════════════════════════════════════════════
Stage 6: computing on the execution units (EU) of the card
══════════════════════════════════════════════════════════════════════════════════════════════
Compute: starts a compute program (kernel) on the execution units and waits for the end.
$base = handle of the output buffer, $temp = its size in bytes (multiple of 32), $work = number of groups,
$index = level: 0 full kernel, 1 only build the pipeline (no walker), 2 walker with a kernel that only ends the thread.
Every group is one thread (SIMD8) and writes 32 bytes: eight times the number (group number + 1000) at byte (32 times group number).
Output buffer: at least 32 times the number of groups in bytes. The kernel (six EU instructions) is ready-encoded in the batch object.
carry = 0: $counter = errno (22 = the kernel rejected the batch, 62 = time ran out, the card hangs or computes wrongly).
```

### `GpuI915.Mix(_, base, temp, work, index, focus counter, slot, value, unit)`

*method*  ·  prepare `$base@Input, $temp@Output, $work@Count, $index@Rounds`

```text
══════════════════════════════════════════════════════════════════════════════════════════════
Stage 7: vector computing on the EU (read, compute, write)
══════════════════════════════════════════════════════════════════════════════════════════════
Mix: the GPU reads $work 32-bit numbers from the input object, mixes every number in $index rounds and writes them into the output object.
$base = handle of the input, $temp = handle of the output, $work = numbers (multiple of 8, at least 8), $index = rounds (1 to 16).
One round: x = x + 0x9E3779B9; x = x xor (x shl 13); x = x xor (x shr 17); x = x xor (x shl 5)  (32 bits, unsigned).
Every group is one thread (SIMD8) and handles eight numbers. Reading and writing through the data port (OWORD block).
Both objects must have at least 4 times $work bytes. carry = 0: $counter = 22 for wrong values, otherwise errno as in Submit.
```

## Example

Open the graphics, read the chip ID. Compiled; run here only up to the error message `no Intel graphics` (no Intel GPU in this environment).

```
import <Basic.ibyt>
import <Sys.ibyt>
import <GpuI915.ibyt>

Start{
    // open the Intel graphics and read the chip ID
    call GpuI915.Open(=)
    goto_flag not_carry Failed

    $base@Param: 4                                    // PARAM_CHIPSET_ID
    prepare $base@Param
    call GpuI915.Param(=)
    $base@Number: $counter@ChipId
    prepare $base@Number
    call Basic.PrintHex(keep base, item, admin)

    call GpuI915.Close(=)
    exit

    ->Failed->
        // $counter = errno (1/13 = no rights on the render node)
        $pBase@Text: "no Intel graphics\n"
        prepare $base@Text
        call Basic.Print(keep base, item, admin)
}
```

## Use in a program (let the GPU write a number and read it back)

The smallest real job: an object on the card, the GPU writes 12345 into it with `Store`, the CPU reads it back with `Read`. Everything that follows (blitter, compute, Mix) uses the same pattern: allocate, hand over, wait, read. Compiled; the GPU path was not run for this document (hardware tests: see Overview). Without an Intel GPU it prints `no Intel graphics or error`.

```
import <Basic.ibyt>
import <Sys.ibyt>
import <GpuI915.ibyt>

byte Back[16]                                      // the number comes back here

Start{
    call GpuI915.Open(_, base, temp, work, index, focus counter, slot, value, unit)
    goto_flag not_carry Failed↓

    prepare $base: 4096                              // an object of 4096 bytes on the card
    call GpuI915.Alloc(_, base, temp, work, index, focus counter, slot, value, unit)
    goto_flag not_carry Failed↓
    $peta: $counter                                  // the handle waits in peta (the GpuI915 methods do not list it)

    $base: $peta                                // the GPU writes 12345 at byte 8
    prepare $base, $work: 12345, $index: 8
    call GpuI915.Store(_, base, temp, work, index, focus counter, slot, value, unit)
    goto_flag not_carry Failed↓

    $base: $peta                                // read the object back to the CPU
    prepare $base, $pTemp: Back, $work: 4, $index: 8
    call GpuI915.Read(_, base, temp, work, index, focus counter, slot, value, unit)
    goto_flag not_carry Failed↓
    $pTemp: Back
    $base: int32 $pTemp[0]
    prepare $base
    call Basic.PrintInt(keep base, item, admin)      // 12345: the GPU wrote it

    $base: $peta
    prepare $base
    call GpuI915.Free(_, base, temp, work, index, focus counter, slot, value, unit)
    call GpuI915.Close(_, base, temp, work, index, focus counter, slot, value, unit)
    goto Stop↓
    ->Failed
    prepare $pBase: "no Intel graphics or error\n"
    call Basic.Print(keep base, item, admin)
    ->Stop
}
```

## Pitfall

`Alloc` rounds up to 4096 bytes; an output buffer that is smaller than the job needs (32 bytes per group for `Compute`, 4 bytes per number for `Mix`) is written beyond its end: the sizes are not checked everywhere.
Error 62 means the card hangs or computes wrongly: the kernel resets it after a few seconds, so start the next job only after that. Error 22 on `Submit` is the command checker of the kernel: a wrong field in a batch of your own.
Programs that should run on every computer use `Vulkan` instead; GpuI915 only runs on Haswell.



==================== Hda ====================
Hda

# Hda

**Intel HD Audio sound card: tones and sound data through the analog output (only with ibyt_bare and ibyt_app).**

## Include

```
import <Pci.ibyt>
import <Paging.ibyt>
import <Hda.ibyt>
import <Keyboard.ibyt>     (only for Hda.Update)
```

Call: `call Hda.Method(...)` (register lists and effects are given at the methods below). Pci and Paging must be imported as well (libraries do not import each other).

## Overview

```text

Purpose:    Sound driver for ibytBMS. Stage 2: mixer with 5 voices and volume (default 50). Finds an HD Audio controller with an analog output (speaker, headphones,
            line out), resets it, looks in the codec for the path from the output pin to the converter (DAC), switches everything on
            and plays tones (square wave) and ready-made sound data (16 bit, stereo, 48000 Hz), up to 5 at the same time.
Method:     The controller is operated through its register block in memory (MMIO, PCI BAR0). Commands to the codec go through
            the command ring CORB, the answers come in the response ring RIRB. The codec is a tree of building blocks (nodes):
            converters (DAC), mixers, selectors and connectors (pins). Init goes through all pins that are a speaker,
            headphones or line out and can be connected, looks for the path to a converter (at most 5 levels),
            switches on every block on this path (power, volume 0 dB, selection, output enabled) and lets all converters
            play data stream 1. The sound data runs through a ring buffer (64 KiB, two parts) that the controller itself
            reads (DMA). The program refills the ring while the controller reads (polling, no interrupt).
            If there are several controllers (for example mainboard and HDMI of the graphics card), Init takes the first one that has an
            analog output.
Usage:      import <Pci.ibyt>  import <Paging.ibyt>  import <Hda.ibyt>      (libraries do not import each other)
            prepare $base: room call Paging.MapAll(keep base, focus counter, item, admin)           once before: the register block is in the upper address space
            call Hda.Need(focus counter)                                      → $counter = bytes that the work area must have
            prepare $base: room call Hda.Init(keep base, keep work, keep temp, keep index, keep slot, keep value, keep unit, focus counter, item, admin)
                                                                              → Carry = 1: ready; Carry = 0: $counter = error code (see below)
            prepare $base: Hz, $temp: ms call Hda.Tone(_, keep base, keep temp, item, admin)     → square-wave tone, returns when it has been played (Hz = 0: pause)
            prepare $base: pointer, $work: bytes call Hda.Play(_, keep base, keep work, item, admin)   → plays sound data, returns when it has been played
            For games (nothing blocks): tones and sound data start as voices, one call per frame keeps everything running:
          prepare $base: Hz, $temp: ms call Hda.Beep(_, keep base, keep temp, focus counter, item, admin)   → tone as a voice, $counter = number 0 to 4
          prepare $base: pointer, $work: bytes call Hda.Sample(_, keep base, keep work, focus counter, item, admin)  → effect as a voice (the data must stay in place)
          prepare $base: pointer, $work: bytes call Hda.Music(_, keep base, keep work, focus counter, item, admin)   → like Sample, starts again from the beginning at the end
          prepare $base: number call Hda.StopVoice(keep base)                → ends a voice (255 = all)
          prepare $base: number, $work: 0 to 100 call Hda.VoiceVolume(keep base, keep work)   → volume of a voice (100 = default)
          prepare $base: 0 to 100 call Hda.Volume(keep base)                → total volume; Init sets 50 (gain grows with the square)
          call Hda.Update(_, keep base, keep temp, keep work, keep index, keep slot, keep value, keep unit, item, admin)
              → once per frame in the game loop: refills the sound and evaluates the + and - keys on the number pad (5 points per press,
                every 0.1 s while held). Needs import <Keyboard.ibyt> and Keyboard.TryKey in the same loop. Without keys: Hda.Pump.
          Five voices: for example music and four effects. If all are taken, a new one replaces the one with the shortest remaining time.
          All voices run at 48000 ticks per second; Hda.Tone and Hda.Play (blocking) use the same voices.
          prepare $base: number call Hda.Info(keep base, focus counter)                      → $counter = value (numbers see below)
            prepare $base: Node, $work: command call Hda.Verb(keep base, keep work, focus counter, item, admin)  → Carry = 1: $counter = answer of the codec (command 20 bits, for example 0xF0009 = capabilities)
            Room: 4096-aligned address below 4 GiB in mapped memory, Need() bytes free and reserved for the driver afterwards.
            Sound data: 16 bit signed, left, right, left, right ... (one tick = 4 bytes), 48000 ticks per second.
            The number of bytes is a multiple of 4 (otherwise it is rounded down).
Error codes: 1 no HD Audio controller found
            2 register block not mapped (call Paging.MapAll first)
            3 controller reset hangs (timeout)
            4 no codec reports in after the reset
            5 BAR0 unusable (I/O BAR, 0 or controller does not answer)
            6 room not 4096-aligned or above 4 GiB
            7 controller has no output stream
            8 command ring and response ring do not run (timeout)
            9 codec does not answer or has no audio function
            10 codec has no analog output (speaker, headphones, line out) with a path to a converter
Info:       0 vendor and device of the codec (vendor id << 16 | device id)   1 codec address at the controller (0 to 14)
            2 number of enabled output pins                      3 number of enabled converters
            4 PCI address of the controller (bus<<16 | device<<11 | function<<8) 5 base address of the register block
            6 node number of the audio function of the codec                         7 current total volume 0 to 100
            8 bytes played in total  9 bytes mixed in total  10 LPIB  11 stream control (byte 0) and state (byte 3)
            12 number of dropouts (ring ran empty)  13 largest gap between two Pump calls in ms  14 set counters 12 and 13 to zero
Notes:      The amplifiers in the codec are set to 0 dB; the volume is controlled by the mixer in software (total volume 0 to 100). On notebooks with
            special wiring (GPIO for the speaker amplifier) silence can result; a special case is missing there.
            Runs on real hardware (Lenovo ideapad 110) and in QEMU. No interrupt, everything is polling.
```

## Methods

### `Hda.Need(focus counter)`

*asm method*

```text
Need: size of the work area → $counter (r12) = bytes (rings and list 4 KiB, sound ring 64 KiB).
```

### `Hda.Init(keep base, keep work, keep temp, keep index, keep slot, keep value, keep unit, focus counter, item, admin)`

*asm method*

```text
Init: finds an HD Audio controller with an analog output, resets it and switches on the path to the output.
$base = room (4096-aligned, below 4 GiB). Carry = 1: ready. Carry = 0: $counter = error code.
Changes: rax, rcx, rdx, rsi, rdi, r11, r12.
```

### `Hda.Info(keep base, focus counter)`

*asm method*

```text
Info: $base = number → $counter (r12) = value (see header). Carry = 0: number unknown or Init did not run.
```

### `Hda.Beep(_, keep base, keep temp, focus counter, item, admin)`

*asm method*

```text
Beep: start a square-wave tone as a voice, returns at once. $base = Hz, $temp = duration in ms.
Carry = 1: $counter = number of the voice (0 to 4). Carry = 0: Init did not run or frequency 0.
If all five voices are taken, the one with the shortest remaining time is replaced.
```

### `Hda.Sample(_, keep base, keep work, focus counter, item, admin)`

*asm method*

```text
Sample: start sound data as a voice, returns at once. $base = pointer (16 bit, stereo, 48000 Hz), $work = bytes (multiple of 4).
Carry = 1: $counter = number of the voice. The data must stay in place until the end.
```

### `Hda.Music(_, keep base, keep work, focus counter, item, admin)`

*asm method*

```text
Music: like Sample, but the voice starts again from the beginning at the end (background music), until StopVoice ends it.
```

### `Hda.StopVoice(keep base)`

*asm method*

```text
StopVoice: ends a voice. $base = number 0 to 4; larger numbers (for example 255) end all.
```

### `Hda.VoiceVolume(keep base, keep work)`

*asm method*

```text
VoiceVolume: volume of a voice. $base = number 0 to 4, $work = 0 to 100 (100 = default). Acts in addition to the total volume.
```

### `Hda.Volume(keep base)`

*asm method*

```text
Volume: total volume. $base = 0 to 100 (Init sets 50). The gain grows with the square: 50 is medium, 25 quiet.
```

### `Hda.Update(_, keep base, keep temp, keep work, keep index, keep slot, keep value, keep unit, item, admin)`

*asm method*

```text
Update: once per frame in the game loop. Calls Pump and evaluates the + and - keys on the number pad
(5 points per press; when held after 0.4 s every 0.1 s). Needs import <Keyboard.ibyt> and Keyboard.TryKey in the loop.
Carry = 0: Init did not run. Changes: rax, rcx, rdx, rsi, rdi, r11.
```

### `Hda.Pump(_, keep base, keep temp, keep work, keep index, keep slot, keep value, keep unit, item, admin)`

*asm method*

```text
Pump: mixes the voices into the sound ring (85 ms ahead). Non-blocking; use instead of Update when there are no keys.
If the program stops pumping, the ring keeps running as silence. Changes: rax, rcx, rdx, rsi, rdi, r11.
```

### `Hda.Tone(_, keep base, keep temp, item, admin)`

*asm method*

```text
Tone (waits): square-wave tone. $base = frequency in Hz (0 = rest), $temp = duration in ms. Returns when the tone has been played.
Carry = 1: played, Carry = 0: Init did not run or the controller does not answer.
The sound stream keeps running as silence between the calls (no crackle, no cut-off).
```

### `Hda.Play(_, keep base, keep work, item, admin)`

*asm method*

```text
Play: play sound data. $base = pointer, $work = bytes (multiple of 4). Returns when everything has been played.
Format: 16 bit signed, left, right, left, right ..., 48000 ticks per second.
Carry = 1: played, Carry = 0: Init did not run or the controller does not answer.
```

### `Hda.Stop(_)`

*asm method*

```text
Stop: stops the sound stream (the next Tone or Play starts it again). Otherwise the stream keeps running as silence.
```

### `Hda.Verb(keep base, keep work, focus counter, item, admin)`

*asm method*

```text
Verb: sends any command to the codec (for investigation and special cases).
$base = node, $work = command (20 bits: command number and data, for example 0xF0009 reads the capabilities). Carry = 1: $counter = answer.
Carry = 0: Init did not run or the codec does not answer. Changes: rax, rcx, rdx, rsi, rdi, r11, r12.
```

## Example game loop

```
import <Keyboard.ibyt>
...
call Hda.Init(...)                     // volume 50
call Keyboard.Init(=)
$base@Data: Music  $work@Bytes: 96000
prepare $base@Data, $work@Bytes
call Hda.Music(_, keep base, keep work, focus counter, item, admin)
loop (...){
    call Keyboard.TryKey(=)
    call Hda.Update(_, keep base, keep temp, keep work, keep index, keep slot, keep value, keep unit, item, admin)
    ...                                // game; effect with Hda.Beep or Hda.Sample
}
```

## Example

```
ibyt_bare
import <BasicBare.ibyt>
import <Pci.ibyt>
import <Paging.ibyt>
import <Hda.ibyt>

Start{
    $base@Space: 0x800000
    prepare $base@Space
    call Paging.MapAll(keep base, focus counter, item, admin)

    $base@Space: 0x1400000                 // work area for the driver (Hda.Need() bytes)
    prepare $base@Space
    call Hda.Init(keep base, keep work, keep temp, keep index, keep slot, keep value, keep unit, focus counter, item, admin)
    goto_flag not_carry Failed

    $base@Hz: 440
    $temp@Ms: 500
    prepare $base@Hz, $temp@Ms
    call Hda.Tone(_, keep base, keep temp, item, admin)
    exit

    ->Failed
    prepare $pBase: "No sound card.\n" call BasicBare.Print(keep base, item)
    exit
}
```



==================== Heap ====================
Heap

# Heap

**Memory at run time (Linux, mmap/munmap, without libc)**

## Include

```
import <Heap.ibyt>
```

Call: `call Heap.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Tested with the ibyt compiler (see the example below).
All blocks are page-wise (rounded up to 4096 bytes) and zeroed by the kernel.
Carry = success. The size is given by the programmer when freeing (no header in the block).
r8, r9, r10 ($value, $unit, $slot) are preserved in Alloc.
```

## Methods

### `Heap.Alloc(_, focus base, item)`

*asm method*

```text
in: $base = bytes   out: $base = pointer (0 on error), Carry = success
```

### `Heap.Free(_, focus base, keep temp, item, admin)`

*asm method*

```text
in: $base = pointer, $temp = bytes   out: Carry = success, $base = 0 on success
```

### `Heap.AllocRsi(keep value, keep unit, item, admin)`

*asm method*

```text
Core for instructions generated by the compiler "heap Type Name[n]"
in: rsi = bytes   out: rax = pointer (0 on error), Carry = success
changes only rax, rcx, rdx, rsi, rdi, r11 (ibyt-internal)
```

### `Heap.FreeRdi(_, item)`

*asm method*

```text
Core for "free Name[n]"
in: rdi = pointer, rsi = bytes   out: Carry = success
```

## Example

```
import <Basic.ibyt>
import <Heap.ibyt>

Start{
    // get 100 bytes of memory (rounded up to 4096, zeroed by the kernel)
    $base@Bytes: 100
    prepare $base@Bytes
    call Heap.Alloc(_, focus base, item)
    goto_flag not_carry Failed↓
    $slot: $base                       // the block waits in slot (Alloc, Print and Free do not list it)

    $pBase: $slot
    $work: 65
    $pBase[0]: $work                   // write "A" at the start (the rest is 0: end of the text)
    prepare $base@Block: $slot
    call Basic.Print(keep base, item, admin)           // A

    // release: give pointer and size
    prepare $base@Pointer: $slot, $temp@Bytes: 100
    call Heap.Free(_, focus base, keep temp, item, admin)
    goto Stop↓

    ->Failed
    prepare $pBase: "no memory\n"
    call Basic.Print(keep base, item, admin)
    ->Stop
}
```



==================== Http ====================
Http

# Http

**HTTP/1.1 client and small server (Linux only, without libc, through Net and Dns).**

## Include

```
import <Http.ibyt>
```

Call: `call Http.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Include: import <Basic.ibyt>, <Sys.ibyt>, <Net.ibyt>, <Dns.ibyt>, <Http.ibyt> (in this order).
===== Client =====
Http.Get(_, keep base, keep temp, keep work, focus counter)
Http.Post(_, keep base, keep temp, keep work, focus counter)
  $base = URL (0-terminated), e.g. "http://example.org:8080/path?x=1". Without "http://", http is assumed.
  $temp = buffer for the response, $work = its size. The whole response (headers and body) must fit in (otherwise error 1005).
  carry = 1: $counter = status code (200, 404 ...). The buffer holds the response; chunked bodies are already reassembled.
    Http.httpPub64.HeadPtr/HeadLen: headers (first line = status line), Http.httpPub64.BodyPtr/BodyLen: the body, Http.httpPub64.Status: the status code.
    A 0 follows the body if there is still room in the buffer (handy for text).
  carry = 0: $counter = error number: system error (for example 111 refused, 11 timeout, 104 connection reset) or
    1001 invalid URL, 1002 "https" not supported yet, 1003 name not found (Http.httpPub64.DnsError = error of Dns.Resolve),
    1004 invalid response / connection closed too early, 1005 buffer too small, 1006 too many redirects, 1007 no client there (server).
Redirects (301, 302, 303, 307, 308 with Location) are followed: Http.httpPub64.Follow (1 = yes, default) and Http.httpPub64.MaxRedirects (default 5).
  For 301/302/303 a POST becomes a GET without body, for 307/308 it stays a POST. Http.httpPub64.Redirects counts the ones followed.
Http.SetBody(_, keep base, keep value, focus counter): body for Post ($base = pointer, $value = length; 0/0 = none).
Http.SetContentType(_, keep base, focus counter, item, admin): Content-Type for Post and for Respond (0 = default: form-urlencoded / text/plain).
Http.AddHeader(_, keep base, focus counter, item, admin): appends a header line ("Name: value", without line end), goes into every request and every response.
Http.ClearHeaders(_): deletes all header lines from AddHeader.
Http.GetHeader(_, keep base, focus counter, item, admin): looks up a header line of the last response/request (case does not matter, without colon).
  carry = 1: $counter = pointer to the value, Http.httpPub64.HeaderLen = length (the value is NOT 0-terminated). carry = 0: not there.
Http.ParseUrl(_, keep base, focus counter, item, admin): splits a URL into Http.UrlHost, Http.httpPub64.UrlPort, Http.UrlPath, Http.httpPub64.UrlTls (carry = 0: 1001).
The time limit applies per connect/send/receive: Net.netPub64.Timeout (default 10 s).
===== Server (one client after the other) =====
Net.TcpListen creates the server socket. Then, for each client:
Http.Accept(_, keep base, keep temp, keep work, focus counter, item, admin)
  $base = server socket, $temp = buffer for the request, $work = size. Waits for a client and reads the whole request (including the body).
  carry = 1: $counter = method (Http.httpPub64.ReqMethod: 1 GET, 2 POST, 3 HEAD, 4 PUT, 5 DELETE, 6 OPTIONS, 7 PATCH, 0 other).
    Http.httpPub64.PathPtr / PathLen: path with query (0-terminated), Http.httpPub64.BodyPtr / BodyLen: body, GetHeader reads the header lines,
    Http.Peer: address of the client (Addr buffer, Net.FormatIP).
  carry = 0: $counter = error (11 timeout, 1004 invalid, 1005 request larger than the buffer). The client is already closed then.
Http.Respond(_, keep base, keep value, keep work, focus counter, item, admin)
  answers with status $work, body $base (pointer) of length $value, Content-Type from SetContentType and the lines from AddHeader;
  then closes the client ("Connection: close"). For HEAD the body is not sent.
Http.DropClient(keep base, keep counter): closes the client without a response.
```

## Methods

### `Http.ParseUrl(_, keep base, focus counter, item, admin)`

*asm method*

```text
ParseUrl: splits the URL $base into UrlTls, UrlPort, UrlHost (without []), UrlHostText (with []), UrlPath (with query, without #part).
```

### `Http.Get(_, keep base, keep temp, keep work, focus counter)`

*asm method*

```text
Get: fetches the URL $base with GET. $temp = buffer for the response, $work = its size. Carry = 1: $counter = status code. Carry = 0: $counter = error number (see overview).
```

### `Http.Post(_, keep base, keep temp, keep work, focus counter)`

*asm method*

```text
Post: like Get, but sends the body from SetBody with POST.
```

### `Http.SetBody(_, keep base, keep value, focus counter)`

*asm method*

```text
SetBody: body for Post. $base = pointer, $value = length (0/0 = no body).
```

### `Http.SetContentType(_, keep base, focus counter, item, admin)`

*asm method*

```text
SetContentType: Content-Type for Post and Respond. $base = 0-terminated text, 0 = default (form-urlencoded for Post, text/plain for Respond).
```

### `Http.AddHeader(_, keep base, focus counter, item, admin)`

*asm method*

```text
AddHeader: appends the header line $base ("Name: value", without line end). It goes into every request and every response until ClearHeaders is called.
```

### `Http.ClearHeaders(_)`

*asm method*

```text
ClearHeaders: deletes all header lines from AddHeader.
```

### `Http.GetHeader(_, keep base, focus counter, item, admin)`

*asm method*

```text
GetHeader: looks up the header line $base (name only, case does not matter, without colon) in the last response/request.
Carry = 1: $counter = pointer to the value, Http.httpPub64.HeaderLen = length (not 0-terminated). Carry = 0: not there.
```

### `Http.DropClient(keep base, keep counter)`

*asm method*

```text
DropClient: closes the current client without a response.
```

### `Http.Accept(_, keep base, keep temp, keep work, focus counter, item, admin)`

*asm method*

```text
Accept: waits for a client at the server socket $base and reads the whole request into $temp ($work = size of the buffer).
Carry = 1: $counter = method (1 GET, 2 POST, 3 HEAD, 4 PUT, 5 DELETE, 6 OPTIONS, 7 PATCH, 0 other); path and body are in Http.httpPub64.PathPtr/PathLen and BodyPtr/BodyLen.
Carry = 0: $counter = error (11, 1004, 1005); the client is already closed then.
```

### `Http.Respond(_, keep base, keep value, keep work, focus counter, item, admin)`

*asm method*

```text
Respond: answers with status $work and the body ($base = pointer, $value = length), then closes the client. Content-Type from SetContentType, header lines from AddHeader.
```

## Example

Fetch a page (tested against a local server):

```
import <Basic.ibyt>
import <Sys.ibyt>
import <Net.ibyt>
import <Dns.ibyt>
import <Http.ibyt>

byte Answer[8192]

Start{
    // fetch a page; status code in $counter, body in Http.BodyPtr
    $pBase@Url: "http://127.0.0.1:8080/hello"
    $pTemp@Buffer: Answer
    $work@Size: 8192
    prepare $base@Url, $temp@Buffer, $work@Size
    call Http.Get(_, keep base, keep temp, keep work, focus counter)
    goto_flag not_carry Failed

    $base@Text: Http.httpPub64.BodyPtr          // the body is 0-terminated if there was still room in the buffer
    prepare $base@Text
    call Basic.Print(keep base, item, admin)
    exit

    ->Failed->
        $pBase@Text: "Abruf fehlgeschlagen\n"
        prepare $base@Text
        call Basic.Print(keep base, item, admin)
}
```



==================== IO ====================
IO

# IO

**Read and write files, collect text in a buffer (Linux, system calls)**

## Include

```
import <IO.ibyt>
```

Call: `call IO.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Purpose:    Open, read and close a file, create folders, examine path and file name.
            Plus output to a file: FPrint* write directly, AddBuf* collect text in a buffer,
            SetBuf writes the buffer to the open file.
Usage:  IO.ioPub64.FilePathAdr: pointer to the path   set IO.ioPub32.Flag / IO.ioPub32.Mode   call IO.Open(_, item, admin)
            IO.Source = content that was read (0-terminated, at most MAX_BYTES). Open, Read: Carry = 1 means error.
Notes:      MAX_BYTES is the largest file the compiler reads in as source text.
            The methods are asm methods: they change only their documented registers.
```

## Methods

### `IO.Open(_, item, admin)`

*asm method*

```text
Open: opens the file whose path is in IO.ioPub64.FilePathAdr, with the flags IO.ioPub32.Flag and the permissions IO.ioPub32.Mode (permissions only with O_CREAT).
Flags: 0 = read, 577 = write + create + truncate. Permissions: 420 = 0644. Carry = 1: error. Otherwise the fd is in IO.ioPub32.FileDescriptor.
```

### `IO.Open2(keep base, item, admin)`

*asm method*

```text
Open2: like Open, but the path (0-terminated) comes in $base instead of from FilePathAdr.
```

### `IO.Close(_, admin)`

*asm method*

```text
Close: closes the file opened with Open.
```

### `IO.Read(_, item, admin)`

*asm method*

```text
Read: reads the open file (at most MAX_BYTES) to IO.Source and appends a 0. IO.ioPub32.I32r = number of bytes read. Carry = 1: error.
```

### `IO.MakeDir(_, item, admin)`

*asm method*

```text
Prerequisite: IO.þFilePath points to the directory name
IO.þFilePath: "Debug"
   call IO.MakeDir(_, item, admin)          // create directory (if it does not exist)
```

### `IO.GetLength(_)`

*asm method*

```text
GetLength: counts the characters of the path in IO.ioPub64.FilePathAdr up to the 0 and stores the result in IO.ioPub8.FilePathLength.
```

### `IO.CheckEndsWith(_, keep base, unit)`

*asm method*

```text
CarryFlag if found: .ibyt, .mp3, .jpg
Endungen Interface: $þBase
The file must be read in beforehand
Or define þFilePath beforehand
```

### `IO.GetFileName(_, slot, value, unit)`

*asm method*

```text
GetFileName: splits the path in IO.ioPub64.FilePathAdr: the file name goes to IO.FileName (length in IO.ioPub8.FileNameLength), the folder part to IO.CleanPath.
```

### `IO.FPrint(keep base, item, admin)`

*asm method*

```text
r14 = pointer to text (null-terminated)
```

### `IO.FPrintInt(keep base, focus value, focus unit, item, admin)`

*asm method*

```text
r14 = number (int64, unsigned), is written as a decimal number
```

### `IO.FPrintChar(keep base, item, admin)`

*asm method*

```text
r14b = character
```

### `IO.AddBuf(keep base, item, admin)`

*asm method*

```text
r14 = pointer to text (null-terminated)
Copies to FileBuffer+position, up to the 0 byte.
Protection: if fewer than 1024 bytes are free, the buffer is written first (SetBuf).
So the buffer never overflows; a SetBuf at the end before Close remains mandatory.
```

### `IO.AddBufInt(keep base, focus unit, admin)`

*asm method*

```text
r14 = number (int64), is written as a decimal string into FileBuffer
```

### `IO.AddBufChar(keep base, item, admin)`

*asm method*

```text
AddBufChar: appends the character $base (lowest byte) to the file buffer. If it is full, it is written with SetBuf. $base is preserved.
```

### `IO.SetBuf(_, item, admin)`

*asm method*

```text
SetBuf: writes the collected text of the buffer to the open file and empties the buffer. Without content nothing happens.
```

## More methods

### `IO.CmpToTest(item, admin)`

*asm method*

```text
CmpToTest: turns the last written line "cmp REG, 0" into "test REG, REG" (same flags, shorter).
Only if the line is completely in the buffer and there is enough room; otherwise everything stays as it is.
```

## Example

Write a file and read it again (tested):

```
import <Basic.ibyt>
import <IO.ibyt>

Start{
    // write a file: flags 577 = O_WRONLY + O_CREAT + O_TRUNC, permissions 420 = 0644
    $pBase@Path: "/tmp/ibyt_demo.txt"
    IO.ioPub64.FilePathAdr: $base@Path
    IO.ioPub32.Flag: 577
    IO.ioPub32.Mode: 420
    call IO.Open(_, item, admin)
    goto_flag carry Failed

    $pBase@Text: "Hello file\n"
    prepare $base@Text
    call IO.FPrint(keep base, item, admin)
    call IO.Close(_, admin)

    // read a file: flag 0 = read only. The content is then in IO.Source, 0-terminated.
    $pBase@Path: "/tmp/ibyt_demo.txt"
    IO.ioPub64.FilePathAdr: $base@Path
    IO.ioPub32.Flag: 0
    IO.ioPub32.Mode: 0
    call IO.Open(_, item, admin)
    goto_flag carry Failed
    call IO.Read(_, item, admin)
    goto_flag carry Failed
    call IO.Close(_, admin)

    $pBase@Text: IO.Source
    prepare $base@Text
    call Basic.Print(keep base, item, admin)           // Hello file
    exit

    ->Failed->
        $pBase@Text: "Dateifehler\n"
        prepare $base@Text
        call Basic.Print(keep base, item, admin)
}
```



==================== IOBare ====================
IOBare

# IOBare

**Output for ibyt_bare (without an operating system)**

## Include

```
import <IOBare.ibyt>
```

Call: `call IOBare.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Like IO, but without files and syscalls. What remains is the output: FPrint, FPrintInt, FPrintChar
write directly to the screen (and COM1), AddBuf / AddBufInt / AddBufChar collect text
in a buffer, SetBuf outputs the buffer. The output itself is done by BasicBare.WriteBuf,
so use them together:   import <BasicBare.ibyt>   import <IOBare.ibyt>
Not included (they need an operating system): Open, Close, Read, MakeDir, GetLength, GetFileName, Source.
```

## Methods

### `IOBare.FPrint(keep base, item)`

*asm method*

```text
r14 = pointer to text (null-terminated)
```

### `IOBare.FPrintInt(keep base, focus value, focus unit, item)`

*asm method*

```text
r14 = number (int64, unsigned), is written as a decimal number
```

### `IOBare.FPrintChar(_)`

*asm method*

```text
r14b = character
```

### `IOBare.AddBuf(keep base, item, admin)`

*asm method*

```text
r14 = pointer to text (null-terminated)
Copies to FileBuffer+position, up to the 0 byte.
Protection: if fewer than 1024 bytes are free, the buffer is written first (SetBuf).
So the buffer never overflows; a SetBuf at the end before Close remains mandatory.
```

### `IOBare.AddBufInt(keep base, focus unit, admin)`

*asm method*

```text
r14 = number (int64), is written as a decimal string into FileBuffer
```

### `IOBare.AddBufChar(keep base, item, admin)`

*asm method*

```text
AddBufChar: appends the character $base (lowest byte) to the output buffer. $base is preserved.
```

### `IOBare.SetBuf(_, item)`

*asm method*

```text
SetBuf: outputs the collected text of the buffer and empties it. Without content nothing happens.
```

## Example

```
ibyt_bare
import <BasicBare.ibyt>
import <IOBare.ibyt>

Start{
    // collect text and number in the buffer, output them at the end with one call
    $pBase@Text: "Value: "
    prepare $base@Text
    call IOBare.AddBuf(keep base, item, admin)
    $base@Number: 1234
    prepare $base@Number
    call IOBare.AddBufInt(keep base, focus unit, admin)
    $base@Char: 10
    prepare $base@Char
    call IOBare.AddBufChar(keep base, item, admin)
    call IOBare.SetBuf(_, item)
}
```



==================== Input ====================
Input

# Input

**Key state for BareMetal games, independent of the frame rate (only ibyt_bare; needs Keyboard and Clock).**

## Include

```
import <BasicBare.ibyt>
import <Keyboard.ibyt>
import <Bios.ibyt>
import <Paging.ibyt>
import <Vbe.ibyt>
import <Gfx.ibyt>
import <Clock.ibyt>
import <Game.ibyt>
import <Input.ibyt>
```

Call: `call Input.Method(...)` (register lists and effects are given at the methods below). Input works together with Game (`Game.Tick`, `Game.Due`).

## Overview

```text
Purpose:    Games that poll the keys only once per frame react sluggishly or keep running old key sequences after the release.
            Input remembers for each game key the real state (pressed / released) and the time of the last change (Clock.Ms).
            The repeat characters of the keyboard do not count. A release takes effect at once. A short tap between two polls is not
            lost: it gives exactly one step.
Bits:       1 left, 2 right, 4 up, 8 down, 16 space bar, 32 Esc, 64 Enter, 128 P, 256 B or 0 (the same as Game.GK_).
Notes:      The PS/2 controller delivers each byte only about 1 ms after the previous one. While a key is held the keyboard sends about
            60 bytes per second (E0 4B per repeat), so a backlog builds up that runs on long after the release. Sample therefore waits up to about
            1.5 ms for the next byte after every byte; without keyboard traffic this costs nothing. Measured on a notebook (33 ms per frame):
            without this waiting time a paddle kept running for seconds after a long hold, with it it stops at once.
            Safeguard against a lost release: if the keyboard has demonstrably repeated and no character arrives for a held key for 150 ms
            (before the first repeat 1.1 s), the key counts as released (Stat number 6 counts how often that was necessary).
Limits:     The state comes from Keyboard.Down. Sample reads the raw byte ring (Keyboard.keyboardPri8+7) and therefore needs the current Keyboard.ibyt.
            Real interrupts (IRQ1 / USB-MSI) are not implemented yet; Sample polls.
Tested:     Brix in QEMU (hold, release, direction change, 3 taps = 3 steps) and on a notebook with a PS/2 keyboard (long hold, fast direction change).
```

## Methods

### `Input.Sample(base, item, admin)`

*asm method*

```text
Sample: empties the keyboard and updates the state and the time of the five game keys (left, right, up, down, space bar). Call it as often as possible,
also while waiting for the next frame. After every received byte it waits up to about 1.5 ms for the next one (see the notes). Changes: base and the scratch registers.
```

### `Input.Dir(focus base)`

*asm method*

```text
Dir: $base = -1 (left), 0 or +1 (right). Held or tapped; if both keys are down the newer one wins. Consumes the press memory of left/right.
```

### `Input.Take(focus base, focus counter)`

*asm method*

```text
Take: $base = events since the last Take (bits like Game.Poll: 4 up, 8 down, 16 space bar, 32 Esc, 64 Enter, 128 P, 256 B/0),
$counter = last character (0 = none). Left and right belong to Dir, they are not in Take.
```

### `Input.Held(focus base)`

*asm method*

```text
Held: $base = keys held right now (1 left, 2 right, 4 up, 8 down, 16 space bar).
```

### `Input.Clear(_)`

*asm method*

```text
Clear: forgets everything (for example after a menu).
```

### `Input.Stat(focus base)`

*asm method*  ·  prepare `$base@Number`

```text
Stat: measured values for a display. $base = number, the result comes back in $base:
0 characters, 1 presses, 2 releases, 3 largest batch per Sample, 4 current batch, 5 keyboard repeated, 6 safeguards (lost release replaced).
```

## Example

```
ibyt_bare
import <BasicBare.ibyt>
import <Keyboard.ibyt>
import <Bios.ibyt>
import <Paging.ibyt>
import <Vbe.ibyt>
import <Gfx.ibyt>
import <Clock.ibyt>
import <Game.ibyt>
import <Input.ibyt>

Start{
    $temp@Space: 0x800000
    prepare $temp@Space
    call Gfx.OpenBest(base, temp, work, counter, value, unit, item, admin)
    goto_flag not_carry NoMode

    $base@Buffer: 0x2000000
    prepare $base@Buffer
    call Game.Init(keep base)

    $base: 100                                       // the square (x in xmm2)
    $xmm2: $base

    ->Loop->
        call Input.Sample(_, base, item, admin)      // read the keyboard
        call Input.Take(_, focus base, focus counter)
        $base &: Game.GK_ESC                         // Esc ends the program
        compare ($base != 0) goto_true End

        call Input.Dir(_, focus base)                // -1, 0 or +1
        $base *: 8
        $temp: $xmm2
        $temp +: $base
        $xmm2: $temp

        $base@Rgb: 0x203060                          // background
        prepare $base@Rgb
        call Gfx.Color(keep counter)
        call Gfx.Clear(keep base, keep work, keep temp, keep value)

        $base@Rgb: 0xFFD000                          // square 32 x 32
        prepare $base@Rgb
        call Gfx.Color(keep counter)
        $base@X: $xmm2
        $work@Y: 100
        $temp@Width: 32
        $value@Height: 32
        prepare $base@X, $work@Y, $temp@Width, $value@Height
        call Gfx.Fill(keep base, keep work, keep temp, keep value, keep unit, keep counter, item, admin)

        $base@Fps: 60                                // show the image, do the waiting ourselves
        prepare $base@Fps
        call Game.Tick(keep base)
        ->Wait->
            call Input.Sample(_, base, item, admin)  // keep reading while we wait: no key is lost
            call Clock.Pump(keep base)
            call Game.Due(focus counter)
            compare ($counter = 0) goto_true Wait↑
        goto Loop↑

    ->End->
        call Gfx.Close(_)
        exit

    ->NoMode->
        $pBase@Text: "no graphics mode\n"
        prepare $base@Text
        call BasicBare.Print(keep base, item)
}
```

## Use in a program (steering without delay)

`Input` is for steering: `Dir` gives -1, 0 or +1 at once, a release stops the movement in the same frame, and a short tap is exactly one step. Use `Game.Poll` only for menu keys. The complete program with a wall and collision is in the section "Use in a program" of Game; the important lines are:

```text
call Input.Sample(_, base, item, admin)          // at the start of every frame ...
call Input.Dir(_, focus base)                    // ... -1 / 0 / +1
...
call Game.Tick(keep base)                        // show the frame, then wait in a loop:
->Wait   call Input.Sample(...)   call Clock.Pump(keep base)   call Game.Due(focus counter)   compare ($counter = 0) goto_true Wait↑
```

## Pitfall

Do not call `Input.Sample` only once per frame: the keyboard delivers its bytes over the whole frame time, so call it again and again while you wait for the next frame (see the example). Use `Input` for steering (`Dir`, `Held`) and `Game.Poll` only for menus.



==================== Instruction ====================
Instruction.ibyt — instructions: the dynamic inline assembler (read by the compiler when it is there)


==================== Keyboard ====================
Keyboard

# Keyboard

**PS/2 and USB keyboard without an operating system (ibyt_bare; also after Efi.Boot under ibyt_efi; use together with BasicBare).**

## Include

```
import <Keyboard.ibyt>
```

Call: `call Keyboard.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Reads the keyboard controller directly (ports 0x60 data, 0x64 status), without interrupts (polling).
Converts scancodes (set 1, as BIOS and QEMU deliver them) to characters: Shift, Caps Lock, AltGr, number pad.
Layouts: 0 = US (default), 1 = German. Character set like the VGA text mode (CP437): ä ö ü ß are at 0x84, 0x94, 0x81, 0xE1.
Characters are 1..255. Special keys (arrows, Home, End, Del, Page) return codes from 256, so that no printable character
is lost (for example § on code 21). Enter, backspace, Tab and Esc are the normal control characters 10, 8, 9, 27.
Usage:  import <BasicBare.ibyt>  import <Keyboard.ibyt>   call Keyboard.Init()   call Keyboard.GetKey()
```

## USB keyboard

After `Usb.KeyStart` (library Usb) `TryKey` and `GetKey` also return the keys of a USB keyboard: the USB driver puts scancodes into a ring at 0x4C60, `TryKey` reads it before the PS/2 port. Layout, Shift, AltGr and special keys apply the same way. Without a PS/2 controller (port 0x64 reads 0xFF) only USB remains.

## Key codes

| Key | Code | Define |
|---|---|---|
| Backspace, Tab, Enter, Esc | 8, 9, 10, 27 | `KB_BACKSPACE`, `KB_TAB`, `KB_ENTER`, `KB_ESC` |
| Arrow up, down, left, right | 256, 257, 258, 259 | `KB_UP`, `KB_DOWN`, `KB_LEFT`, `KB_RIGHT` |
| Home, End, Page up, Page down, Del | 260, 261, 262, 263, 264 | `KB_HOME`, `KB_END`, `KB_PGUP`, `KB_PGDOWN`, `KB_DELETE` |
| everything else | 1..255 | character in the PC character set (CP437), for example ä = 132, ö = 148, ü = 129, ß = 225 |

Modifier keys (Shift, Ctrl, Alt, Caps Lock) return no code themselves. Caps Lock affects a..z only.

## Example

Read a line (Enter ends it, Backspace deletes). Compiled and run in QEMU (BIOS): after `Al`, `ex`, two Backspaces and `xander` the screen shows `Your name: Alxander` and `Hello, Alxander!`.
Not yet run on real hardware with this exact program; the PS/2 keyboard itself works on a notebook (see Findings).

```
ibyt_bare
import <BasicBare.ibyt>
import <Keyboard.ibyt>

byte Name[32]                                      // the typed line, ends with a zero byte

// ReadLine - reads a line into Name: Enter ends it, Backspace deletes the last character, Esc empties the line
// $counter = number of characters
private methode ReadLine(_, focus counter, base, temp, index, item, admin, work, value, unit){
    $counter: 0
    ->Next
        call Keyboard.GetKey(_, focus base)
        compare($base > 255) goto_true Next↑           // arrows and so on: ignore
        compare($base = 10) goto_true Done↓
        compare($base = 8) goto_true Back↓
        compare($base < 32) goto_true Next↑            // other control characters
        compare($counter >= 31) goto_true Next↑        // line is full
        $pTemp: Name
        $pTemp[$counter]: $base
        $counter++
        prepare $base
        call BasicBare.PutChar(keep base, item, admin)
        goto Next↑
    ->Back
        compare($counter = 0) goto_true Next↑
        $counter--
        $base: 8
        prepare $base
        call BasicBare.PutChar(keep base, item, admin)
        goto Next↑
    ->Done
        $pTemp: Name
        $pTemp[$counter]: 0
}

Start{
    call Keyboard.Init(_, admin)
    prepare $pBase: "Your name: "
    call BasicBare.Print(keep base, item)
    call ReadLine(_, focus counter, base, temp, index, item, admin, work, value, unit)
    prepare $pBase: "\nHello, "
    call BasicBare.Print(keep base, item)
    prepare $pBase: Name
    call BasicBare.Print(keep base, item)
    prepare $pBase: "!\n"
    call BasicBare.Print(keep base, item)
    ->Stop
    goto Stop↑
}
```

`TryKey` does not wait: Carry = 1 means "key there", Carry = 0 "nothing pressed" (for loops that do something else on the side).

## Use in a program (a game loop that reads the keyboard)

A game does not wait for a key. Every frame it calls `TryKey` (which also keeps the state for `IsDown`), then asks the keys it needs with `IsDown`: arrow keys move, Space shoots, Esc ends. Menus and text input use `GetKey` as in the example above.

Compiled and run in QEMU: while the left arrow is held (`sendkey left 600`) the screen fills with `L`, after Esc `bye` appears. (The loop is very fast: add a delay or a frame timer in a real game.)

```
ibyt_bare
import <BasicBare.ibyt>
import <Keyboard.ibyt>

Start{
    call Keyboard.Init(_, admin)
    prepare $pBase: "Hold the left arrow, Esc ends.\n"
    call BasicBare.Print(keep base, item)
    ->Frame
        call Keyboard.TryKey(_, focus base, item, admin)     // refreshes the key state
        prepare $base: 203                                   // arrow left (75 + 128)
        call Keyboard.IsDown(keep base)
        goto_flag carry GoLeft↓
        goto Esc↓
        ->GoLeft
            $base: 76                                        // letter L
            prepare $base
            call BasicBare.PutChar(keep base, item, admin)
        ->Esc
        prepare $base: 1                                     // Esc
        call Keyboard.IsDown(keep base)
        goto_flag not_carry Frame↑
    prepare $pBase: "\nbye\n"
    call BasicBare.Print(keep base, item)
    ->Stop
    goto Stop↑
}
```

For several keys at the same time or while a key is held, use `Input.Sample` (see Findings from real hardware).

## Pitfall

`TryKey` and `GetKey` and `RawNext` empty the same buffer: never mix `RawNext` with them. `IsDown` is only right if `TryKey` (or `GetKey`, or `Game.Poll`) runs every frame; a loop that calls it rarely sees old states.
Special keys return codes from 256: `PutChar` with such a code prints rubbish, so test `$base > 255` first as in the example. Without `Keyboard.Init` the layout is US and the buffer may hold old bytes.

## Limits

- PS/2 (ports 0x60 and 0x64) and, after `Usb.KeyStart`, USB keyboards (see above). A USB keyboard on a computer without a PS/2 controller works only with the USB driver started; on BIOS computers "USB Legacy Support" in the BIOS setup mirrors a USB keyboard as PS/2 too.
- No interrupts, no keyboard buffer: whoever polls too rarely loses keys.
- The tables are in the source text (`db` lines at the end of `TryKey`) and are generated with `tools/gen_keytab.py`. More layouts: extend the script, insert the tables again, `imul eax, eax, 384` stays (3 × 128 bytes per layout).

## Methods

### `Keyboard.Init(_, admin)`

*asm method*

```text
Empties the keyboard buffer, switches the keyboard on and takes over the layout that ibytBMS (layout us|de) left at 0x4C11
(default US). Call once at the start of the program.
```

### `Keyboard.SetLayout(keep base)`

*asm method*  ·  prepare `$base@Layout`

```text
$base = 0 (US) or 1 (German): switches the keyboard layout. Other values are ignored.
```

### `Keyboard.Reboot(_)`

*asm method*

```text
Restart of the computer. Does not return. Three ways are tried one after the other, because not every computer responds to all of them:
1. reset line through the keyboard controller (port 0x64, command 0xFE; wait beforehand until the controller is ready),
2. reset register of the chipset (port 0xCF9: 0x02, then 0x06; modern notebooks and mainboards),
3. triple fault of the CPU (load an empty IDT and trigger an interrupt): this forces a reset.
```

### `Keyboard.TryKey(_, focus base, item, admin)`

*asm method*

```text
Gets a key without waiting.
Carry = 1: $base = character (1..255, CP437) or special key (from 256, KB_...). Carry = 0: nothing pressed.
Release, Shift, Ctrl, Alt and unknown keys return no character (the method keeps reading then).
Changes: rax, rcx, rdx, rsi, rdi, r11.
```

### `Keyboard.GetKey(_, focus base)`

*asm method*

```text
Waits for a key. $base = character (1..255) or special key (from 256, KB_...), Carry always 1.
Changes: rax, rcx, rdx, rsi, rdi, r11.
```



### `Keyboard.IsDown(keep base)`

*asm method*  ·  prepare `$base@Scancode`

```text
IsDown: $base = scancode → Carry = 1: the key is pressed right now. Extended keys (arrows, Home, End, ...) have +128:
arrow left 203, right 205, up 200, down 208. Space bar 57, Esc 1, Enter 28, P 25.
The state is maintained by TryKey (also for USB keyboards): the game loop must call TryKey (or Game.Poll) every frame. Changes: rax.
```

### `Keyboard.RawNext(_, focus base, focus counter)`

*asm method*

```text
Debugging: gets the next raw byte of the keyboard without any processing (no Shift, no character, no prefix handling).
Source like TryKey: first the USB ring, then the PS/2 controller. Carry = 1: $base = byte, $counter = 1 if it came from the mouse channel (touchpad), otherwise 0.
Carry = 0: nothing there. Do not use together with TryKey (both empty the same buffer). Used by apps/keylog.
```

### `Keyboard.Raw(_, focus base)`

*asm method*  ·  prepare `$base@Back`

```text
Debugging: $base = 0..7 returns the n-th last raw byte that TryKey read (0 = newest); $base = 8 the number of discarded mouse bytes.
For this TryKey keeps a ring of eight bytes (field RawPos in keyboardPri8, offset 7). Input.Sample reads this state to see whether more bytes are still arriving.
```

## Findings from real hardware (notebook, PS/2)

- The release arrives as a byte of its own (left: `E0 4B` press and repeat, `E0 CB` release). It is lost only if the controller is not emptied thoroughly.
- The controller delivers about one byte per ms. A read step that stops only when nothing is ready fetches only one or two bytes per frame; while a key is held (about 60 bytes per second) a backlog builds up that keeps running after the release. Games should use `Input.Sample`, which waits briefly for the next byte after every byte.



==================== Main ====================
ibytWriter 1.2 - writes an ibyt boot image (MyProgram.img) safely to a USB stick or into a file.

## More methods of Main (read from the source)

### Main.ErrText
call Main.ErrText(_, base@Text, temp, work, counter)
ErrText: writes the text in $base to the error output (stderr).

### Main.Die
call Main.Die(_, base@Message, temp, work, counter)
Die: prints "ibytwriter: error: <text>" and ends the program with exit code 1. $base = text.

### Main.Usage
call Main.Usage(base)
Usage: prints the help text (also shown when the image argument is missing).

### Main.ParseArgs
call Main.ParseArgs(_, base, temp, work, counter, value)
ParseArgs: splits the command line into the switches and the two paths (image, target).

### Main.OpenImage
call Main.OpenImage(_, base, temp, work, index, counter, value)
OpenImage: opens the image, checks that it is not empty and carries the boot signature (55 AA at byte 510).

### Main.CheckTarget
call Main.CheckTarget(_, base, temp, work, index, counter, value)
CheckTarget: decides drive or file and checks every safety condition.

### Main.NeedRoot
call Main.NeedRoot(_, base, temp, work, counter)
NeedRoot: writing to a drive and unmounting need root. Without root the program ends at once with a clear message.

### Main.WipeMiB
call Main.WipeMiB(_, base, temp, work, index, counter, value)
WipeMiB: writes 1 MiB of zeros (16 blocks of 64 KiB from BufB) at the current position of TargetFd.

### Main.WipeEnds
call Main.WipeEnds(_, base, temp, work, index, counter, value)
WipeEnds: overwrites the first and the last 1 MiB of a drive with zeros (never for files).
Removes old partition tables, file system signatures and the GPT backup at the end (leftovers of live sticks),
which confuse some BIOS versions. Drives under 4 MiB are not cleared. Skipped with --no-wipe.

### Main.HandleMounted
call Main.HandleMounted(_, base, temp, work, index, counter, value)
HandleMounted: the drive (or one of its partitions) is mounted. Shows the mount points, asks whether to unmount,
unmounts them (last mounted first) and checks again. With --yes nothing is ever unmounted.

### Main.Confirm
call Main.Confirm(_, base, keep temp, work, counter, value)
Confirm: shows the summary and asks for the confirmation (unless --yes).

### Main.WriteImage
call Main.WriteImage(_, base, temp, keep work, index, counter, value)
WriteImage: copies the image in 64 KiB chunks to the target (padded to full sectors) and secures it with fsync.

### Main.VerifyImage
call Main.VerifyImage(_, base, temp, work, index, counter, value)
VerifyImage: reads the target back and compares it byte by byte with the image.

### Main.ReadAnswer
call Main.ReadAnswer(_, base, temp, work, counter)
ReadAnswer: reads a line from the keyboard (Console.ReadLine) and trims spaces at both ends.
Result: $base = text, $counter = length. Without input (Ctrl+D, input closed) the program ends.

### Main.Aborted
call Main.Aborted(base)
Aborted: prints "nothing was written" and ends the program without error.

### Main.SelectDrive
call Main.SelectDrive(_, base, temp, work, index, counter, value)
SelectDrive: asks for the number of the drive. Result: TargetPath = name of the chosen drive (e.g. "sdb").

### Main.ConfirmWrite
call Main.ConfirmWrite(_, base, temp, work, counter)
ConfirmWrite: "Write <image> on <drive> ... y/n". Anything except y/Y aborts.


==================== Math ====================
Math

# Math

**Integer, bit and float math**

## Include

```
import <Math.ibyt>
```

Call: `call Math.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Passing (register contract):
  Integer  : input $work (rbx), $value (r8), $unit (r9)   result _ (rax)
  Float64  : input xmm0, xmm1 (also xmm2 for Clamp/Lerp)  result xmm0
  All methods change only their result and helper registers (rcx, rdx, rsi, rdi, r11, xmm0, xmm1).
  $work, $value, $unit, $base, $temp, $counter, $index, $slot are preserved.
  Integers are signed (int64), except where "unsigned" is written.
Namen:
  Integer: Abs Min Max Clamp Sign Pow Gcd SqrtInt Log2Int BitCount HighBit LowBit ShiftL ShiftR ShiftSar RotL RotR
  Constants: Pi Tau Euler (result xmm0)
  Float64 : Sqrt Floor Ceil Trunc Round RoundEven AbsFl MinFl MaxFl ClampFl SignFl Lerp ToInt ToFloat
            Sin Cos Tan Atan Atan2 Exp Exp2 Log Log2 Log10 PowFl
  Float32 follows later (suffix 32)
```

## Example

Absolute value and maximum (tested, result 7 and 30):

```
import <Basic.ibyt>
import <Math.ibyt>

Start{
    $work@Value: -7
    prepare $work@Value
    call Math.Abs(_, work)
    $base@Number: _
    prepare $base@Number
    call Basic.PrintInt(keep base, item, admin)          // 7

    $work@A: 12
    $value@B: 30
    prepare $work@A, $value@B
    call Math.Max(_, work, value)
    $base@Number: _
    prepare $base@Number
    call Basic.PrintInt(keep base, item, admin)          // 30
}
```

Integer methods get their values in `$work`, `$value`, `$unit` and return the result in `_`. Float64 methods use `xmm0`, `xmm1` (with `Clamp`/`Lerp` also `xmm2`) and return the result in `xmm0`.

## Methods

### `Math.Pi(_)`

*asm method*

```text
Constants as methods, result in xmm0 (assigning to a float variable: there are no float variables yet)
```

### `Math.Tau(_)`

*asm method*

```text
Tau: 2 * Pi as Float64 in xmm0.
```

### `Math.Euler(_)`

*asm method*

```text
Euler: Euler's number e as Float64 in xmm0.
```

### `Math.Abs(_, work)`

*asm method*

```text
Abs: |work|
```

### `Math.Min(_, work, value)`

*asm method*

```text
Min: the smaller of work and value (signed)
```

### `Math.Max(_, work, value)`

*asm method*

```text
Max: the larger of work and value (signed)
```

### `Math.Clamp(_, work, value, unit)`

*asm method*

```text
Clamp: work limited to value (minimum) up to unit (maximum), signed
```

### `Math.Sign(_, work)`

*asm method*

```text
Sign: -1, 0 or 1
```

### `Math.Pow(_, work, value)`

*asm method*

```text
Pow: work to the power of value (value >= 0), square and multiply
```

### `Math.Gcd(_, work, value)`

*asm method*

```text
Gcd: greatest common divisor of work and value (unsigned)
```

### `Math.SqrtInt(_, work, item)`

*asm method*

```text
SqrtInt: rounded-down square root of work (unsigned)
```

### `Math.Log2Int(_, work)`

*asm method*

```text
Log2Int: rounded-down base-2 logarithm of work (unsigned), 0 for work = 0
```

### `Math.BitCount(_, work)`

*asm method*

```text
BitCount: number of set bits of work
```

### `Math.HighBit(_, work)`

*asm method*

```text
HighBit: number of the highest set bit (0..63), 64 if work = 0
```

### `Math.LowBit(_, work)`

*asm method*

```text
LowBit: number of the lowest set bit (0..63), 64 if work = 0
```

### `Math.ShiftL(_, work, value)`

*asm method*

```text
Shifting and rotating by a variable amount (value); the language itself knows only fixed numbers
```

### `Math.ShiftR(_, work, value)`

*asm method*

```text
ShiftR: $work shifted logically right by $value bits (unsigned, zeros are filled in on the left). Result _.
```

### `Math.ShiftSar(_, work, value)`

*asm method*

```text
ShiftSar: arithmetically right (the sign stays)
```

### `Math.RotL(_, work, value)`

*asm method*

```text
RotL: $work rotated left by $value bits (bits shifted out come back in on the right). Result _.
```

### `Math.RotR(_, work, value)`

*asm method*

```text
RotR: $work rotated right by $value bits. Result _.
```

### `Math.Sqrt(_)`

*asm method*

```text
Sqrt: square root of xmm0 (Float64). Result xmm0.
```

### `Math.Floor(_)`

*asm method*

```text
Floor: round down (towards minus infinity)
```

### `Math.Ceil(_)`

*asm method*

```text
Ceil: aufrunden
```

### `Math.Trunc(_)`

*asm method*

```text
Trunc: cut off decimal places (towards 0)
```

### `Math.RoundEven(_)`

*asm method*

```text
RoundEven: to the nearest even number at .5 (IEEE standard)
```

### `Math.Round(_)`

*asm method*

```text
Round: commercial, .5 is rounded away from 0
```

### `Math.AbsFl(_)`

*asm method*

```text
AbsFl: absolute value of xmm0 (Float64). Result xmm0.
```

### `Math.MinFl(_)`

*asm method*

```text
MinFl: the smaller of xmm0 and xmm1 (Float64). Result xmm0.
```

### `Math.MaxFl(_)`

*asm method*

```text
MaxFl: the larger of xmm0 and xmm1 (Float64). Result xmm0.
```

### `Math.ClampFl(_)`

*asm method*

```text
ClampFl: xmm0 limited to xmm1 (minimum) up to xmm2 (maximum)
```

### `Math.SignFl(_)`

*asm method*

```text
SignFl: -1.0, 0.0 or 1.0
```

### `Math.Lerp(_)`

*asm method*

```text
Lerp: a + (b - a) * t   with a = xmm0, b = xmm1, t = xmm2   (xmm1 is changed)
```

### `Math.ToInt(_)`

*asm method*

```text
ToInt: xmm0 to _ (decimal places cut off)
```

### `Math.ToFloat(work)`

*asm method*

```text
ToFloat: work to xmm0
```

### `Math.Sin(_)`

*asm method*

```text
Sin: sine of xmm0 (radians, Float64, x87). Result xmm0.
```

### `Math.Cos(_)`

*asm method*

```text
Cos: cosine of xmm0 (radians, Float64, x87). Result xmm0.
```

### `Math.Tan(_)`

*asm method*

```text
Tan: tangent of xmm0 (radians, Float64, x87). Result xmm0.
```

### `Math.Atan(_)`

*asm method*

```text
Atan: arctangent of xmm0 (Float64, x87). Result xmm0 in radians.
```

### `Math.Atan2(_)`

*asm method*

```text
Atan2: angle of (x = xmm1, y = xmm0), result -PI .. PI
```

### `Math.Exp2(_)`

*asm method*

```text
Exp2: 2 to the power of xmm0
```

### `Math.Exp(_)`

*asm method*

```text
Exp: e to the power of xmm0
```

### `Math.Log(_)`

*asm method*

```text
Log: natural logarithm
```

### `Math.Log2(_)`

*asm method*

```text
Log2: base-2 logarithm of xmm0 (Float64, x87). Result xmm0.
```

### `Math.Log10(_)`

*asm method*

```text
Log10: base-10 logarithm of xmm0 (Float64, x87). Result xmm0.
```

### `Math.PowFl(_)`

*asm method*

```text
PowFl: xmm0 to the power of xmm1 (xmm0 must be > 0)
```




==================== Mem ====================
Mem

# Mem

**Memory blocks (binary data, 0 bytes belong to it; for strings there is String).**

## Include

```
import <Mem.ibyt>
```

Call: `call Mem.Method(...)` (register lists and effects are given at the methods below).

## Methods

### `Mem.Compare(keep base, keep temp, keep work, focus counter, item)`

*asm method*

```text
Compare: compares $work bytes from $base with $work bytes from $temp. SSE2, 16 bytes per step.
carry = 1: equal, $counter = $work.  carry = 0: different, $counter = index of the first differing byte.
Example:  prepare $pBase: A, $pTemp: B, $work: 4096 call Mem.Compare(keep base, keep temp, keep work, focus counter, item) goto_flag not_carry Different
```

## Example

```
import <Basic.ibyt>
import <Mem.ibyt>

byte A[16]: "Hello World"
byte B[16]: "Hello Wald"

Start{
    // compares the first 5 bytes: equal
    $pBase@First: A
    $pTemp@Second: B
    $work@Length: 5
    prepare $base@First, $temp@Second, $work@Length
    call Mem.Compare(keep base, keep temp, keep work, focus counter, item)
    goto_flag carry Equal
    $pBase@Text: "verschieden\n"
    prepare $base@Text
    call Basic.Print(keep base, item, admin)
    exit

    ->Equal->
        $pBase@Text: "equal\n"
        prepare $base@Text
        call Basic.Print(keep base, item, admin)
}
```



==================== Memmap ====================
Memmap

# Memmap

**read the memory map of the BIOS (only with ibyt_bare and ibyt_app).**

## Include

```
import <Memmap.ibyt>
```

Call: `call Memmap.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Purpose:    says which areas of the address space are real main memory and which the BIOS has reserved for itself or for
            devices. Without this map a program does not know how much RAM the computer has.
Method:     The BIOS knows the map, but only in 16-bit mode (INT 15h, E820h). The boot stage (BootBare.inc) fetches it
            once, still in real mode, and puts it at 0x4000. Memmap only reads this table, it does not call the BIOS
            any more. ibytBMS leaves the table in place, so programs (ibyt_app) see it too.
Table:      0x4000 "E820" (0x30323845), +4 count, +8 entry size (24), +12 flags (bit 0 = the BIOS can E820),
            from 0x4010 one entry of 24 bytes each: base (8), length (8), type (4), extended attributes (4).
            Type: 1 usable, 2 reserved, 3 ACPI tables (free after reading), 4 ACPI NVS, 5 defective, 6 disabled, 7 persistent.
            Up to 128 entries, empty entries are missing.
Usage:      call Memmap.Count(focus counter)                       → $counter = count (0: no map)
            prepare $base: number call Memmap.Entry(focus base)        → $pBase points to the entry, Carry = 0 if the number is too large
            prepare $base: number call Memmap.Get(base, focus counter, focus value, focus unit)          → $counter = base, $value = length, $unit = type; Carry as for Entry
            call Memmap.UsableBytes(focus counter)                → $counter = sum of all usable areas in bytes
            call Memmap.Top(focus counter)                        → $counter = highest address (exclusive) of a usable area
            prepare $base: address call Memmap.RegionEnd(keep base, focus counter)   → $counter = end (exclusive) of the usable area that contains the address
                                                       contains it, otherwise 0
            call Memmap.Claim(focus base, focus counter)          → $pBase = start, $counter = size of the free memory behind the program (Carry = 0: none)
            prepare $base: type call Memmap.TypeName(focus base)        → $pBase = name of the type (0-terminated)
Notes:      The entries are not sorted and can overlap with very old BIOS versions (sums are then too
            large). Programs at first see only the first GiB (identity mapping of ibytBMS); with Paging.MapAll the rest becomes reachable. Memory above that is reported but
            not reachable.
```

## Methods

### `Memmap.Count(focus counter)`

*asm method*

```text
Count: number of entries → $counter (r12). 0 if the BIOS delivered no map. Changes: r12 only.
```

### `Memmap.Entry(focus base)`

*asm method*  ·  prepare `$base@Index`

```text
Entry: $base = number (0-based) → $pBase = pointer to the entry (24 bytes). Carry = 1: ok, Carry = 0: no map or
number too large ($base stays unchanged then). Changes: rax.
```

### `Memmap.Get(base, focus counter, focus value, focus unit)`

*asm method*  ·  prepare `$base@Index`

```text
Get: $base = number (0-based) → $counter (r12) = base address, $value (r8) = length in bytes, $unit (r9) = type.
Carry = 1: ok, Carry = 0: no map or number too large. Changes: rax.
```

### `Memmap.UsableBytes(focus counter)`

*asm method*

```text
UsableBytes: sum of the lengths of all entries of type 1 → $counter (r12). Changes: rax, rcx, rdx.
```

### `Memmap.Top(focus counter)`

*asm method*

```text
Top: highest end address (exclusive) of a usable entry → $counter (r12), 0 without a map. Changes: rax, rcx, rdx.
```

### `Memmap.RegionEnd(keep base, focus counter)`

*asm method*  ·  prepare `$base@Address`

```text
RegionEnd: $base = address → $counter (r12) = end (exclusive) of the usable entry that contains the address; 0 if
none contains it. Changes: rax, rcx, rdx.
```

### `Memmap.Claim(focus base, focus counter)`

*asm method*

```text
Claim: the free memory behind the program, for the program alone. → $base = start (page aligned), $counter = size in
bytes. Carry = 1: set. Carry = 0: nothing free ($counter = 0). Changes: rax, rcx, rdx.
```

A program (`ibyt_app`) never picks a memory area itself: ibytBMS 0.40 and later put start and end into the cells 0x4C20
and 0x4C28 before the jump, `Claim` reads them. The area runs from the end of the program (including `.bss`, page
aligned) to the end of the usable region of the BIOS that holds the program, at most the end of the mapped memory
(0x4C18; `Paging.MapAll` raises it). The program divides the area itself (page tables for `Gfx.Open`, back buffer,
sound work area, heap) and owns all of it. An `ibyt_bare` image has no cells (they are 0): `Claim` then works the same
out from the end of the image, which gives the rest of the usable region that holds the image (below 640 KB).

```ibyt-frag
call Memmap.Claim(focus base, focus counter)
goto_flag not_carry NoMemory
// $pBase = start, $counter = size in bytes
```

### `Memmap.TypeName(focus base)`

*asm method*  ·  prepare `$base@Type`

```text
TypeName: $base = type → $pBase = pointer to the name (0-terminated). Changes: rax.
```

## Example

Print all areas of the memory map with start and size in KiB (tested in QEMU; not yet on real hardware):

```
ibyt_bare
import <BasicBare.ibyt>
import <Memmap.ibyt>

Start{
    call Memmap.Count(focus counter)
    compare($counter@Count = 0) goto_true NoMap

    $index: 0                                        // the number of the area (no call here lists index)
    ->Next->
        $base@Index: $index
        prepare $base@Index
        call Memmap.Get(base, focus counter, focus value, focus unit)
        goto_flag not_carry End
        $base@Number: $counter@Start
        $work@Digits: 12
        prepare $base@Number, $work@Digits
        call BasicBare.PrintHexFix(keep base, keep work, item)
        $base@Char: 10
        prepare $base@Char
        call BasicBare.PutChar(keep base, item, admin)
        $index++
        goto Next↑

    ->NoMap->
        $pBase@Text: "no memory map\n"
        prepare $base@Text
        call BasicBare.Print(keep base, item)

    ->End->
}
```

Note: the table is put at 0x4000 by the boot stage of ibyt_bare (see the header of the library). Anyone who overwrites the area 0x4000 to 0x4C0F destroys the map.

## Use in a program (how much memory do I own?)

A program never picks a memory area itself. `Claim` hands over the free memory behind the program; the program shares it out itself (page tables for `Gfx`, back buffer, heap).

```
ibyt_bare
import <BasicBare.ibyt>
import <Memmap.ibyt>

// How much free memory does the program own? Claim gives start and size (the program shares them out itself).
Start{
    call Memmap.Claim(focus base, focus counter)
    goto_flag not_carry NoMemory
    $base@Size: $counter
    $base /: 1024                                        // in KiB
    prepare $base@Kib
    call BasicBare.PrintInt(keep base, item)
    $pBase@Text: " KiB free\n"
    prepare $base@Text
    call BasicBare.Print(keep base, item)
    exit

    ->NoMemory
    $pBase@Text: "no free memory\n"
    prepare $base@Text
    call BasicBare.Print(keep base, item)
}
```

Tested in QEMU with 512 MB: `523136 KiB free`.



==================== Net ====================
Net

# Net

**Networking: TCP and UDP, client and server, IPv4 and IPv6 (Linux only, through the system calls, without libc).**

## Include

```
import <Sys.ibyt>
import <Net.ibyt>
```
(The order is important: Net calls Sys, whose modules must be imported first.)

Call: `call Net.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Addresses: a buffer "Addr" of 32 bytes (sockaddr). It is filled by ParseIP and can go straight into the calls.
    IPv4: bytes 0-1 = 2, bytes 2-3 = port (network order), bytes 4-7 = address.
    IPv6: bytes 0-1 = 10, bytes 2-3 = port, bytes 8-23 = address.
  The length the kernel needs is returned by AddrLen (16 or 28).
Names like "example.org" are resolved by the module Dns (Dns.Resolve fills the same Addr buffer).
Result: carry = 1 success, carry = 0: $counter = error number (errno, see Sys: 111 refused, 110 timed out, 11 timed out while reading, 98 port in use, 97 family not supported).
Time limit: Timeout (milliseconds, default 10000, 0 = unlimited) applies to new connections, send, receive and connect.
All registers except the listed ones (and rax, rcx, rdx, rsi, rdi, r11) are preserved.
```

## Methods

### `Net.ParseIP(_, keep base, keep temp, focus counter, item, admin)`

*asm method*

```text
ParseIP: reads an IP address from the text $base ("192.168.0.1", "::1", "2001:db8::ff00:42:8329", "::ffff:1.2.3.4")
and fills the Addr buffer $temp (32 bytes, cleared first). The port is 0.
Result: carry = 1: $counter = 2 (IPv4) or 10 (IPv6). carry = 0: not a valid text (for example a host name), $counter = 0.
```

### `Net.FormatIP(_, keep base, keep temp, focus counter, item, admin)`

*asm method*

```text
FormatIP: writes the address in the Addr buffer $base as text to $temp (at least 46 bytes, 0-terminated).
IPv6 is shortened according to RFC 5952 (shortest notation: the longest run of zero groups becomes "::").
Result: carry = 1: $counter = length of the text. carry = 0: unknown family.
```

### `Net.SetPort(_, keep base, keep value)`

*asm method*

```text
SetPort: writes the port $value (0..65535) into the Addr buffer $base.
```

### `Net.GetPort(_, keep base, focus counter)`

*asm method*

```text
GetPort: reads the port from the Addr buffer $base. Result: $counter.
```

### `Net.AddrLen(_, keep base, focus counter)`

*asm method*

```text
AddrLen: length of the address in the buffer $base, as the kernel needs it. Result: $counter = 16 (IPv4) or 28 (IPv6).
carry = 0: unknown family, $counter = 0.
```

### `Net.SetTimeout(_, keep base, keep value, focus counter, item)`

*asm method*

```text
SetTimeout: sets the time limit of the socket $base (fd) to $value milliseconds (0 = unlimited).
```

### `Net.TcpConnect(_, keep base, focus counter, item, admin)`

*asm method*

```text
TcpConnect: connects to the address in the Addr buffer $base (port set, IPv4 or IPv6). Result: $counter = fd.
```

### `Net.TcpListen(_, keep base, focus counter, item, admin)`

*asm method*

```text
TcpListen: creates a server socket: address in the Addr buffer $base (port set; "0.0.0.0" or "::" = all network cards).
The port may be reused immediately (SO_REUSEADDR). With IPv6 the socket also accepts IPv4 (V6ONLY off).
Result: $counter = fd.
```

### `Net.Accept(_, keep base, keep temp, focus counter)`

*asm method*

```text
Accept: waits for a connection at the server socket $base. Result: $counter = fd of the new connection (with time limit and NODELAY).
$temp = Addr buffer (at least 28 bytes) for the address of the peer, or 0.
```

### `Net.Send(_, keep base, keep temp, keep work, focus counter)`

*asm method*

```text
Send: sends exactly $work bytes from $temp over $base (fd), repeats on partial sends.
Result: $counter = $work. Errors: for example 32 EPIPE (peer has closed), 11 timed out.
```

### `Net.Recv(_, keep base, keep temp, keep work, focus counter)`

*asm method*

```text
Recv: receives at most $work bytes from $base (fd) to $temp. Result: $counter = bytes received (0 = peer has closed).
On timeout: carry = 0, $counter = 11.
```

### `Net.RecvFull(_, keep base, keep temp, keep work, focus counter)`

*asm method*

```text
RecvFull: receives exactly $work bytes (waits for the rest), aborts if the peer closes before that.
Result: carry = 1: $counter = $work. carry = 0: $counter = error number, or 0 if the peer closed too early (the data received until then is in the buffer, the caller does not know how much: use Recv for that).
```

### `Net.Close(_, keep base, focus counter)`

*asm method*

```text
Close: closes the socket $base (fd).
```

### `Net.Shutdown(_, keep base, keep value, focus counter, item)`

*asm method*

```text
Shutdown: ends sending ($value = 1) or receiving (0) or both (2) on the socket $base; the peer sees "end of data".
```

### `Net.UdpSocket(_, keep base, focus counter, item, admin)`

*asm method*

```text
UdpSocket: creates a UDP socket. $base = family (2 = IPv4, 10 = IPv6). Result: $counter = fd (with time limit).
```

### `Net.Bind(_, keep base, keep temp, focus counter)`

*asm method*

```text
Bind: binds the socket $base (UDP or TCP) to the address in the Addr buffer $temp (port set).
```

### `Net.Connect(_, keep base, keep temp, focus counter)`

*asm method*

```text
Connect: connects the socket $base to the address $temp. With UDP this only sets the default receiver (afterwards Send and Recv are enough).
```

### `Net.SendTo(_, keep base, keep temp, keep work, keep value, focus counter)`

*asm method*

```text
SendTo: sends $work bytes from $temp over the UDP socket $base to the address in the Addr buffer $value. Result: $counter = bytes sent.
```

### `Net.RecvFrom(_, keep base, keep temp, keep work, keep value, focus counter)`

*asm method*

```text
RecvFrom: receives at most $work bytes from the UDP socket $base to $temp; the address of the sender goes into the Addr buffer $value (at least 28 bytes, or 0).
Result: $counter = bytes received.
```

### `Net.Wait(_, keep base, keep value, focus counter, item)`

*asm method*

```text
Wait: waits up to $value milliseconds to see whether there is something to read at the socket $base (new connection, data or end).
carry = 1: yes. carry = 0: no ($counter = 0: time expired).
```

## Example

```
import <Basic.ibyt>
import <Sys.ibyt>
import <Net.ibyt>

byte Addr[32]
byte Buf[64]

Start{
    // 127.0.0.1:5599 as the address
    $pBase@Text: "127.0.0.1"
    $pTemp@Address: Addr
    prepare $base@Text, $temp@Address
    call Net.ParseIP(_, keep base, keep temp, focus counter, item, admin)
    goto_flag not_carry Failed
    $pBase@Address: Addr
    $value@Port: 5599
    prepare $base@Address, $value@Port
    call Net.SetPort(_, keep base, keep value)

    // server: listens; client: connects (the kernel puts the connection in the queue)
    $pBase@Address: Addr
    prepare $base@Address
    call Net.TcpListen(_, keep base, focus counter, item, admin)
    goto_flag not_carry Failed
    $slot: $counter@Fd                               // server socket: slot, client: unit, accepted: peta (the Net methods do not list them)
    $pBase@Address: Addr
    prepare $base@Address
    call Net.TcpConnect(_, keep base, focus counter, item, admin)
    goto_flag not_carry Failed
    $unit: $counter@Fd

    $base@Server: $slot
    $temp@Address: 0
    prepare $base@Server, $temp@Address
    call Net.Accept(_, keep base, keep temp, focus counter)
    goto_flag not_carry Failed
    $peta: $counter@Fd

    // the client sends 5 bytes, the server receives them and prints them
    $base@Fd: $unit
    $pTemp@Data: "Hello"
    $work@Count: 5
    prepare $base@Fd, $temp@Data, $work@Count
    call Net.Send(_, keep base, keep temp, keep work, focus counter)
    goto_flag not_carry Failed

    $base@Fd: $peta
    $pTemp@Buffer: Buf
    $work@Count: 5
    prepare $base@Fd, $temp@Buffer, $work@Count
    call Net.RecvFull(_, keep base, keep temp, keep work, focus counter)
    goto_flag not_carry Failed

    $pBase@Text: Buf
    prepare $base@Text
    call Basic.Print(keep base, item, admin)         // Hello

    $base@Fd: $peta
    prepare $base@Fd
    call Net.Close(_, keep base, focus counter)
    $base@Fd: $unit
    prepare $base@Fd
    call Net.Close(_, keep base, focus counter)
    $base@Fd: $slot
    prepare $base@Fd
    call Net.Close(_, keep base, focus counter)
    goto Stop↓

    ->Failed
        $pBase@Text: "network error\n"
        prepare $base@Text
        call Basic.Print(keep base, item, admin)
    ->Stop
}
```



==================== Ntfs ====================
Ntfs

# Ntfs

**Read files from NTFS drives (Windows format; with ibyt_bare and ibyt_app).**

## Include

```
import <Ntfs.ibyt>
```

Call: `call Ntfs.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Purpose:    reads directories and files from hard disks, SSDs and USB sticks formatted with NTFS (the Windows disk).
            Read only, nothing is written. The calls are the same as for Fat (Mount, DirOpen, DirNext, Name, Open, Read ...).
Structure:  Disk reads sectors (512 bytes). Ntfs attaches a partition (Mount: drive and start sector, which Fat.Part returns),
            reads the Master File Table (MFT) with its run list, finds directories through the index ($I30: root in the MFT record,
            the rest in index blocks) and reads files through their runs. Small files live in the MFT record itself (resident).
Usage:      import <Disk.ibyt> and import <Ntfs.ibyt> (libraries do not import each other). The partitions and their type
            (4 = NTFS) are found by Fat.Scan / Fat.Part, so Fat has to be imported as well.
            prepare $base: 0x81, $work: start sector call Ntfs.Mount(keep base, keep work, keep temp, focus counter)  → Carry = 1: ok. Carry = 0: $counter = error
            call Ntfs.Info(focus value, focus unit, focus counter)  → $counter = bytes per cluster, $value = bytes per MFT record, $unit = number of clusters
            call Ntfs.Label(focus base)                             → $pBase = name of the drive (0-terminated, may be empty)
            prepare $pBase: "/Users" call Ntfs.DirOpen(keep base, keep work, keep temp, focus counter)  → open a directory for iteration ("/" or "" = root)
            call Ntfs.DirNext(keep base, keep work, keep temp, focus value, focus unit, focus counter)
                   → Carry = 1: $counter = size, $value = MFT number, $unit = attributes (bit 4 = directory, bit 0 = read-only, 1 = hidden, 2 = system)
                     Carry = 0: end ($counter = 0) or error ($counter = number, see below)
            call Ntfs.Name(focus base)                              → $pBase = name of the last entry (0-terminated)
            call Ntfs.Stamp(focus counter)                          → $counter = time of the last change of the last entry (FILETIME: 100 ns since 1 Jan 1601)
            prepare $pBase: "/Windows/win.ini" call Ntfs.Open(keep base, keep work, keep temp, focus counter)  → Carry = 1: $counter = size in bytes
            prepare $pTemp: buffer, $work: count call Ntfs.Read(keep base, keep work, keep temp, focus counter)  → reads from the current position
                   $counter = bytes read (0 at the end of the file, fewer than asked only at the end)
            prepare $base: position call Ntfs.Seek(keep base, focus counter)  → $counter = new position (at most the size)
            call Ntfs.Size(focus counter)  /  call Ntfs.Pos(focus counter)  → size / current position of the open file
            call Ntfs.Unmount(_)  /  call Ntfs.BiosError(focus counter)
Errors:     1 read error (Ntfs.BiosError gives the code), 2 not NTFS, 3 layout not supported (sector not 512 bytes, unusual
            cluster size or record size), 4 MFT damaged, 5 not supported (attribute list for very fragmented files,
            compressed or encrypted, more than 128 runs), 6 not found (path), 7 wrong type (file instead of directory or
            the other way round), 8 nothing mounted or nothing open, 9 record or index damaged.
Paths:      separator / or \, upper and lower case do not matter (ASCII). Names are Unicode: characters above 255 become ?, the German
            umlauts and the ß are given in the PC character set CP437 (as in Fat). "." in the path means here, ".." is not understood.
            Exactly one partition is always mounted, with one file and one directory open.
```

## Example

Mount an NTFS drive, list the root and read a file (tested in QEMU with NTFS images, cluster 512 bytes to 64 KiB, with and without a partition table; not yet on real hardware):

```
ibyt_bare
import <BasicBare.ibyt>
import <Disk.ibyt>
import <Ntfs.ibyt>

byte Buf[4096]

Start{
    prepare $base: 0x81, $work: 0          // second drive, partition starts at sector 0
    call Ntfs.Mount(keep base, keep work, keep temp, focus counter)
    goto_flag not_carry Failed

    prepare $pBase: "/"
    call Ntfs.DirOpen(keep base, keep work, keep temp, focus counter)
    goto_flag not_carry Failed
    ->Next->
        call Ntfs.DirNext(keep base, keep work, keep temp, focus value, focus unit, focus counter)
        goto_flag not_carry Listed
        call Ntfs.Name(focus base)
        prepare $base
        call BasicBare.Print(keep base, item)
        prepare $pBase: "\n"
        call BasicBare.Print(keep base, item)
        goto Next↑

    ->Listed
        prepare $pBase: "/docs/readme.txt"
        call Ntfs.Open(keep base, keep work, keep temp, focus counter)
        goto_flag not_carry Failed
        prepare $pTemp: Buf, $work: 4000
        call Ntfs.Read(keep base, keep work, keep temp, focus counter)   // $counter bytes are in Buf
        exit

    ->Failed
        prepare $pBase: "Error\n"
        call BasicBare.Print(keep base, item)
        exit
}
```

The partition is found by `Fat.Scan` / `Fat.Part` (type 4 = NTFS, start sector in `$counter`). A whole drive without a partition table starts at sector 0.

## Notes

- The size in DirNext comes from the index of the directory and can be out of date for files that are currently open; Open and Size give the real size.
- Sparse files are read (holes are zeros).
- Not read are compressed and encrypted files (error 5), files whose runs are in an attribute list, and directories with index blocks in an attribute list.
- Sectors of 512 bytes only, MFT records of 1024 to 4096 bytes, index blocks up to 8192 bytes.
- An entry with a short DOS name (PROGRA~1) is not shown twice: DirNext returns only the long name.
- Buffers must be below 1 GiB.
- Ntfs calls Disk.SetDrive itself.
- The methods leave base, work and temp unchanged (except what the list names with focus); all other registers may change.

## Methods

### `Ntfs.Mount(keep base, keep work, keep temp, focus counter)`

*asm method*

```text
Mount: $base = BIOS drive, $work = start sector of the partition (Fat.Part) → attaches the NTFS drive.
Carry = 1: ok. Carry = 0: $counter (r12) = error (1 read error, 2 not NTFS, 3 layout not supported, 4 MFT damaged, 5 not supported).
```

### `Ntfs.Unmount(_)`

*asm method*

```text
Unmount: forgets the mounted partition, the open file and the open directory.
```

### `Ntfs.BiosError(focus counter)`

*asm method*

```text
BiosError: → $counter (r12) = BIOS error code of the last failed read.
```

### `Ntfs.Info(focus value, focus unit, focus counter)`

*asm method*

```text
Info: → Carry = 1: $counter = bytes per cluster, $value = bytes per MFT record, $unit = number of clusters. Carry = 0: nothing mounted.
```

### `Ntfs.Label(focus base)`

*asm method*

```text
Label: → $pBase (r14) = name of the drive (0-terminated, may be empty). Changes: only r14.
```

### `Ntfs.DirOpen(keep base, keep work, keep temp, focus counter)`

*asm method*

```text
DirOpen: $pBase = path (0-terminated) → opens the directory for walking through it ("/" or "" = root). Carry = 1: ok. Carry = 0: $counter (r12) = error.
```

### `Ntfs.DirNext(keep base, keep work, keep temp, focus value, focus unit, focus counter)`

*asm method*

```text
DirNext: → Carry = 1: next entry: $counter (r12) = size in bytes, $value (r8) = number of the MFT record, $unit (r9) = attributes
(bit 4 = directory, bit 0 = read-only, 1 = hidden, 2 = system); the name is then at Ntfs.Name.
Carry = 0: end ($counter = 0) or error ($counter = number) or nothing open (8).
```

### `Ntfs.Name(focus base)`

*asm method*

```text
Name: → $pBase (r14) = name of the last entry from DirNext (0-terminated). Changes: only r14.
```

### `Ntfs.Stamp(focus counter)`

*asm method*

```text
Stamp: → $counter (r12) = time of the last change of the last entry (FILETIME: 100 ns steps since 1 Jan 1601). Changes: r12 only.
```

### `Ntfs.Open(keep base, keep work, keep temp, focus counter)`

*asm method*

```text
Open: $pBase = path (0-terminated) → opens the file for reading (position 0). Carry = 1: $counter (r12) = size in bytes.
Carry = 0: $counter = error (6 not found, 7 is a directory, 5 not supported, 8 nothing mounted).
```

### `Ntfs.Read(keep base, keep work, keep temp, focus counter)`

*asm method*

```text
Read: $pTemp = target (below 1 GiB), $work = number of bytes → reads from the current position of the open file. Carry = 1: $counter (r12) = bytes
read (smaller than asked only at the end of the file, 0 = end). Carry = 0: $counter = error (1 read error, 8 no file open, 9 damaged).
$pTemp and $work stay unchanged.
```

### `Ntfs.Seek(keep base, focus counter)`

*asm method*

```text
Seek: $base = new position in the open file → $counter (r12) = the position (at most the size). Without an open file: 0.
```

### `Ntfs.Size(focus counter)`

*asm method*

```text
Size: → $counter (r12) = size of the open file (0 without an open file).
```

### `Ntfs.Pos(focus counter)`

*asm method*

```text
Pos: → $counter (r12) = current position in the open file (0 without an open file).
```



==================== Number ====================
Number

# Number

**Small number operations for element chains: Add, Sub, Mul, Min, Max (Number.ele).**

## Include

```
import <Number.ele>
```

For direct calls: `import <Number.ibyt>`. Call: `call Number.Method(...)` (register lists and effects are given at the methods below). `Number.ele` brings `Number.ibyt` along (`needs <Number.ibyt>`); do not import the module a second time next to the `.ele` file ("importing the same module twice").

## Overview

```text
Purpose:    The calculation links of an element chain: the flowing number is the first operand, the argument behind the element name is the second.
            `element 7 | Number.Add 5 | Number.Mul 3 | Console.PrintInt` prints 36.
Convention: First number in $base, second in $temp, result in $counter, the inputs stay. In a chain the compiler places the registers itself
            (the element number lives in $counter, so do not keep a value there across an element line).
Elements:   Add, Sub, Mul, Min, Max   (kind: number, number > number)
Limits:     Plain 64-bit register arithmetic; no division, no overflow check.
Notes:      Two Number links in one chain inside a method with a register list can give a false warning "register read before the methode sets it"
            (compiler 1.40, open point); the program is correct. Use one Number link per line if you want to avoid the warning.
```

## Methods

### `Number.Add(_, keep base, keep temp, focus counter)`

*method*  ·  prepare `$base@A, $temp@B`

```text
Add: $counter = $base + $temp. $base and $temp stay unchanged.
```

### `Number.Sub(_, keep base, keep temp, focus counter)`

*method*  ·  prepare `$base@A, $temp@B`

```text
Sub: $counter = $base - $temp. $base and $temp stay unchanged.
```

### `Number.Mul(_, keep base, keep temp, focus counter)`

*method*  ·  prepare `$base@A, $temp@B`

```text
Mul: $counter = $base * $temp. $base and $temp stay unchanged.
```

### `Number.Min(_, keep base, keep temp, focus counter)`

*method*  ·  prepare `$base@A, $temp@B`

```text
Min: $counter = the smaller of $base and $temp. $base and $temp stay unchanged.
```

### `Number.Max(_, keep base, keep temp, focus counter)`

*method*  ·  prepare `$base@A, $temp@B`

```text
Max: $counter = the larger of $base and $temp. $base and $temp stay unchanged.
```

## Example

```
import <Console.ele>
import <Number.ele>
import <Array.ele>

int32 Table[4]                                           // an array for Array.Get and Array.Set

Start{
    element 7 | Number.Add 5 | Console.PrintInt          // 12
    element 10 | Console.PrintChar
    element 7 | Number.Mul 3 | Console.PrintInt          // 21
    element 10 | Console.PrintChar
    element 9 | Number.Min 4 | Console.PrintInt          // 4
    element 10 | Console.PrintChar
    element 9 | Number.Max 4 | Console.PrintInt          // 9
    element 10 | Console.PrintChar
    element 42 | Array.Set Table 2                       // Table[2] = 42
    element 2 | Array.Get Table | Number.Sub 2 | Console.PrintInt   // Table[2] - 2 = 40
    element 10 | Console.PrintChar
}
```

Output: `12`, `21`, `4`, `9`, `40` (the last line uses `Array.Set` and `Array.Get`, see Array).

## Use in a program (calculate along a chain, or call directly)

An element line replaces the register work for a small calculation: the number flows from link to link, and each link takes the result of the one before.
For a calculation in the middle of a bigger method the direct call is just as short, and the registers are explicit:

```
import <Basic.ibyt>
import <Number.ibyt>

// The methods work without elements, too: the first number in $base, the second in $temp, the result in $counter.
Start{
    prepare $base@A: 7, $temp@B: 5
    call Number.Add(_, keep base, keep temp, focus counter)
    prepare $base@Number: $counter
    call Basic.PrintInt(keep base, item, admin)         // 12
    prepare $base@Char: 10
    call Basic.PrintChar(keep base, item, admin)

    prepare $base@A: 9, $temp@B: 4
    call Number.Max(_, keep base, keep temp, focus counter)
    prepare $base@Number: $counter
    call Basic.PrintInt(keep base, item, admin)         // 9
    prepare $base@Char: 10
    call Basic.PrintChar(keep base, item, admin)
}
```

Output: `12`, `9`.

## Pitfall

The element number lives in `$counter`: a value you keep there is overwritten by the next element line. Direct calls need `keep base` and `keep temp` in the list if you want the inputs
afterwards (the methods leave them unchanged, but the compiler only knows that from your list). `Number` has no division; write `$counter /: $temp` yourself.



==================== Nvme ====================
Nvme

# Nvme

**NVMe SSDs without firmware or operating system: drives 0xD0 to 0xD7 in Disk (ibyt_bare, ibyt_app and ibyt_efi, also after Efi.Boot).**

## Include

```
import <Pci.ibyt>
import <Paging.ibyt>
import <Disk.ibyt>
import <Nvme.ibyt>
import <Fat.ibyt>
```

Call: `call Nvme.Method(...)`. `Paging.MapAll` comes first, and for registers above the mapped memory `Paging.Pool` and `Paging.MapPci`.

## Overview

```text
Purpose:    Most notebooks and new PCs have their internal drive as an NVMe SSD. Nvme finds the controller on the PCI bus, starts it, lists the namespaces (the drives)
            and puts them into Disk as drives 0xD0 to 0xD7. Then Disk, Fat, FatWrite, ExFat and Ntfs work with them as with every other drive.
Method:     Registers of the controller (PCI BAR0, memory mapped), one admin queue and one I/O queue with 64 entries each, commands one at a time with polling
            (no interrupt). Data goes through a bounce buffer of 64 KiB (up to 128 sectors per command).
Room:       A 4096-aligned address in mapped memory with Need() bytes free (0x16000); it is reserved for the driver afterwards.
Errors:     1 no NVMe controller   2 registers not mapped (Paging.MapPci)   3 reset hangs   4 start hangs   5 BAR0 unusable   6 room not 4096-aligned
            7 queues could not be created   8 controller wants pages bigger than 4 KiB   9 no namespace with 512 bytes per sector.
            Read and Write errors: Carry = 0, $counter = 0x04 (behind the end of the drive) or 0xAA (the drive does not answer).
Limits:     Only the first working controller, at most 8 namespaces with 512-byte sectors (4Kn formats are skipped). One command at a time (no queues in parallel).
Tested:     QEMU (-device nvme): 81920 sectors found, FAT partition read, a sector written (checked from outside), 130 sectors (more than one command) written and read back: no difference.
            On a UEFI-only notebook (AMD) with an NVMe SSD: found automatically, size and FAT partition right.
WARNING:    Write overwrites data without asking.
```

## Methods

### `Nvme.Need(focus counter)`

*asm method*

```text
Need: $counter (r12) = bytes of the room. Queues 4 pages, answer buffer 1 page, list of pages 1 page, bounce buffer 16 pages.
```

### `Nvme.Init(base, work, temp, value, unit, index, focus counter, item, admin)`

*asm method*  ·  prepare `$base@Room`

```text
Init: finds the controller, starts it and enters the namespaces into Disk (0xD0 ...). $base = the room.
Carry = 1: $counter = number of drives (the first is 0xD0). Carry = 0: $counter = error code (see Errors).
```

## Example

```
ibyt_efi
import <Efi.ibyt>
import <Paging.ibyt>
import <Gfx.ibyt>
import <Memmap.ibyt>
import <Pci.ibyt>
import <Disk.ibyt>
import <Fat.ibyt>
import <Nvme.ibyt>
import <Keyboard.ibyt>
import <Bios.ibyt>

// UEFI program with its own NVMe driver: leaves the firmware, starts Nvme and reads /HELLO.TXT from the first NVMe drive (0xD0).
byte Buf[64]

// Show - writes the text in $pTemp at the left edge of the screen in line $work
prepare $pTemp@Text, $work@Line
private methode Show(base, work, keep counter, temp, keep unit, keep value){
    prepare $base@Rgb: 0xFFFFFF
    call Gfx.Color(keep counter)
    prepare $base@X: 20, $work@Y, $pTemp@Text
    call Gfx.Text(keep base, keep work, keep temp, keep value, keep unit)
}

Start{
    call Efi.Init(keep base, item, admin)
    call Efi.Gop(base, item, admin)                      // take over the screen of the firmware BEFORE Boot
    goto_flag not_carry Halt
    call Efi.Boot(base, work, temp, value, unit, counter, item, admin)    // from here on the firmware is gone
    goto_flag not_carry Halt

    call Memmap.Claim(focus base, focus counter)         // free memory for the drivers
    $temp: $base
    $temp +: 4095
    $temp &: -4096
    $peta: $temp                                         // the room waits in peta (no driver here lists it)
    prepare $base: $temp
    call Paging.MapAll(keep base, focus counter, item, admin)
    $base: $peta
    $base +: 0x100000
    prepare $base, $work: 0x10000
    call Paging.Pool(keep base, keep work)               // room for page tables above 1 GiB
    call Paging.MapPci(base, work, temp, value, unit, counter, item, admin)
    prepare $base: 0
    call Gfx.Init(keep base, keep counter)
    goto_flag not_carry Halt

    $base: $peta
    $base +: 0x120000                                    // room for the drivers (Nvme.Need bytes, 4096-aligned)
    prepare $base
    call Nvme.Init(base, work, temp, value, unit, index, focus counter, item, admin)   // Carry = 1: $counter = number of drives, the first is 0xD0
    goto_flag not_carry NoDrive

    prepare $base: 0xD0, $work: 0
    call Fat.Mount(keep base, keep work, keep temp, focus value, focus counter)
    goto_flag not_carry NoDrive
    prepare $pBase: "/HELLO.TXT"
    call Fat.Open(keep base, keep work, keep temp, focus counter, item)
    goto_flag not_carry NoDrive
    prepare $pTemp: Buf, $work: 40
    call Fat.Read(keep base, keep work, keep temp, keep value, keep unit, focus counter, item, admin)
    $index: $counter
    $pBase: Buf
    $value: 0
    $pBase[$index]: $value
    prepare $pTemp: Buf, $work: 40
    call Show(base, keep counter, temp, keep unit, keep value, work)
    exit

    ->NoDrive
    prepare $pTemp: "no NVMe drive or no HELLO.TXT", $work: 40
    call Show(base, keep counter, temp, keep unit, keep value, work)

    ->Halt
    exit
}
```

Tested in QEMU with OVMF and `-device nvme`: the text `Hello from the second drive` appears from `/HELLO.TXT` on the NVMe drive.

## Use in a program (read your own files from the internal SSD)

After `Efi.Boot` (or in a BIOS program) the internal SSD is reached only with this driver. The order is always the same: free memory from `Memmap.Claim`, `Paging.MapAll`, room for page tables with `Paging.Pool`, `Paging.MapPci` (maps the registers of the controller), then `Nvme.Init` with the room, `Fat.Mount 0xD0`.
A program that does not care whether the computer has NVMe or SATA uses `Storage.Init`.

## Pitfall

The registers of the controller often lie above 4 GiB: without `Paging.Pool` and `Paging.MapPci` you get error 2. The room must be 4096-aligned (error 6). `Disk.Write` on 0xD0 overwrites the real SSD: test with an image in QEMU first.



==================== Paging ====================
Paging

# Paging

**make all of main memory and the registers of PCI devices reachable (ibyt_bare, ibyt_app, and ibyt_efi after Efi.Boot).**

## Include

```
import <Paging.ibyt>
```

Call: `call Paging.Method(...)`; `MapPci` also needs `import <Pci.ibyt>` (register lists and effects are given at the methods below).

## Overview

```text
Purpose:    ibytBMS and ibyt_bare map only the first GiB at startup (identity mapping). Everything above is in RAM,
            but not reachable for the CPU. Paging builds new page tables from the memory map (Memmap) and switches
            over. Afterwards all addresses up to at least 4 GiB (or up to the topmost usable RAM, at most 64 GiB)
            can be read and written, every address stays the same (identity: virtual = physical).
Method:     2 MiB pages. A 2 MiB page is entered as normal memory (write-back, with cache) if it contains
            usable RAM (type 1) or ACPI tables (type 3). Everything else (devices, APIC, graphics memory, the
            hole below 4 GiB, reserved areas) is entered without cache, so that the CPU does not read stale device values.
            The first page (0 to 2 MiB: BIOS areas, VGA, stack, program) always stays normal.
            Each GiB needs one table page (4096 bytes). The upper levels (PML4, PDPT) are already at 0x1000 and
            0x2000; MapAll reads them through CR3 and enters only the new tables in the PDPT.
Beyond:     Devices (NVMe, AHCI, USB controllers, sound) have their registers in PCI areas (BARs) that often lie above the mapped memory, up to 64 bit addresses.
            Pool gives MapMmio and MapPci memory for more page tables; MapPci then maps all memory BARs of the PCI devices in one call.
Usage:      call Paging.Need(focus counter, item)                        → $counter = bytes that the room for the tables must have
            prepare $base: room call Paging.MapAll(keep base, focus counter, item, admin)         → Carry = 1: done, $counter = topmost mapped address (exclusive)
                                                        Carry = 0: nothing changed (room not 4096-aligned or
                                                        no memory map)
            Room: a 4096-aligned address in the first GiB (so already reachable), with Need() bytes free that neither
            the program nor stack nor data occupy. Example: 0x800000 (8 MiB) if the program is smaller.
Notes:      Call once at the start of the program. The room then belongs to the page tables and must not be
            written any more. A program is only safe if it uses only addresses that the memory map reports as
            usable (Memmap.RegionEnd). MapAll after Efi.Boot works on a UEFI notebook (Ibyt-195/196).
```

## Methods

### `Paging.Need(focus counter, item)`

*asm method*

```text
Need: how much room MapAll needs → $counter (r12) = bytes (4096 per GiB). Changes: rax, rcx, rdx, rsi.
```

### `Paging.MapAll(keep base, focus counter, item, admin)`

*asm method*  ·  prepare `$base@Space`

```text
MapAll: $base = room (4096-aligned, Need() bytes) → new page tables, switch over.
Carry = 1: ok, $counter (r12) = topmost mapped address (exclusive). Carry = 0: nothing changed.
Changes: rax, rcx, rdx, rsi, rdi, r11, CR3.
```

### `Paging.Pool(keep base, keep work)`

*asm method*  ·  prepare `$base@Room, $work@Bytes`

```text
Pool: $base = room (4096-aligned), $work = bytes (a multiple of 4096) → the page tables of MapMmio and MapPci are taken from there
(4096 bytes for each new table: one PDPT for each 512 GiB and one page directory for each GiB that is used; 64 KiB are plenty).
Changes: nothing.
```

### `Paging.MapMmio(keep base, keep work, item, admin)`

*asm method*  ·  prepare `$base@Address, $work@Bytes`

```text
MapMmio: $base = address, $work = length in bytes → the area is entered as 2 MiB pages without cache (identity). Areas that are mapped already stay as
they are. Carry = 1: done. Carry = 0: no pool (Pool) or it is used up, address beyond 2^48, or length 0. Changes: rax, rcx, rdx, rsi, rdi, r11, CR3 (reloaded).
```

### `Paging.MapPci(base, work, temp, value, unit, counter, item, admin)`

*asm method*

```text
MapPci: goes through all PCI devices and maps the first 4 MiB of every memory BAR that lies above the memory mapped so far (cell 0x4C18),
with MapMmio. Needs the library Pci (import <Pci.ibyt>) and a pool (Pool). Call it once after MapAll, before Usb.Init, Hda.Init, Nvme.Init, Ahci.Init and so on.
Carry = 1: done. Carry = 0: the pool was used up (what could be mapped is mapped). Changes: all registers except r10.
```

### `Paging.Wc(keep base, keep work, item, admin)`

*asm method*  ·  prepare `$base@Address, $work@Bytes`

```text
Wc: writing to graphics memory becomes much faster if the CPU collects writes (write-combining) instead of sending each one
separately. Wc switches the 2 MiB pages from address to address + length to it (PAT entry 4 = write-combining).
Call after Paging.MapAll or Gfx.Open, for the frame buffer: prepare $base: frame, $work: pitch * height call Paging.Wc(keep base, keep work, item, admin)
Carry = 1: switched. Carry = 0: the CPU has no PAT, nothing changed. Changes: rax, rcx, rdx, rsi, rdi, r11, CR3, MSR 0x277.
On real hardware use only with care: changes to the memory type take effect at once for the whole area.
Not run: Wc was not part of the tests for this document.
```

## Example

Make memory reachable, give MMIO a pool, map one address at 32 GiB and all PCI registers. Compiled and run in QEMU (`-m 1024`, BIOS): the screen shows `memory up to 0x100000000` (4 GiB; the hole below 4 GiB and RAM are mapped) and `MMIO and PCI mapped`.

```
ibyt_bare
import <BasicBare.ibyt>
import <Pci.ibyt>
import <Paging.ibyt>

Start{
    call Paging.Need(focus counter, item)                    // $counter = bytes of the room
    prepare $base: 0x800000                                  // room for the page tables
    call Paging.MapAll(keep base, focus counter, item, admin)
    goto_flag not_carry Failed↓
    prepare $pBase: "memory up to "
    call BasicBare.Print(keep base, item)
    $base: $counter
    prepare $base
    call BasicBare.PrintHex(keep base, item)

    prepare $base: 0x900000, $work: 0x10000                  // pool for MMIO tables: 64 KiB
    call Paging.Pool(keep base, keep work)
    prepare $base: 0x800000000, $work: 0x1000                // an address at 32 GiB
    call Paging.MapMmio(keep base, keep work, item, admin)
    goto_flag not_carry Failed↓
    call Paging.MapPci(base, work, temp, value, unit, counter, item, admin)
    goto_flag not_carry Failed↓
    prepare $pBase: "\nMMIO and PCI mapped\n"
    call BasicBare.Print(keep base, item)
    goto Stop↓
    ->Failed
    prepare $pBase: "\nError\n"
    call BasicBare.Print(keep base, item)
    ->Stop
    goto Stop↑
}
```

## Use in a program (reach the registers of a drive controller)

Whoever uses a driver for NVMe, SATA, USB or sound runs this block first: `Paging.MapAll`, `Paging.Pool` (64 KiB is enough), `Paging.MapPci`. Then `Usb.Init`, `Nvme.Init`, `Ahci.Init`, `Storage.Init` or `Hda.Init` find their registers mapped.
Under UEFI the same block follows `Efi.Boot` and `Memmap.Claim`; the complete order with the room taken from `Memmap.Claim` is shown in the Efi and Storage documents (tested in QEMU with OVMF).

## Pitfall

The room for `MapAll` and the pool must be 4096-aligned, in the first GiB and not used by anything else; they belong to the page tables afterwards and must never be written. A driver that returns "registers not mapped" (Nvme and Ahci error 2) is almost always missing `Pool` and `MapPci`.
`MapPci` maps only the first 4 MiB of each BAR: a device with a larger area needs `MapMmio` with its length. `Wc` changes the memory type of the whole area at once; try it on a computer where a mistake costs nothing first.



==================== Pci ====================
Pci

# Pci

**find PCI devices and read and write their configuration (only with ibyt_bare and ibyt_app).**

## Include

```
import <Pci.ibyt>
```

Call: `call Pci.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Purpose:    Almost all devices of a PC (USB controller, network, graphics, SATA) report through the PCI configuration space.
            Pci reads and writes it and searches for devices by their class. This is how drivers find their hardware.
Method:     Access mechanism 1: address to port 0xCF8, data through port 0xCFC. A device address is a number
            (bus << 16) | (device << 11) | (function << 8) | register; the register is a multiple of 4 (one dword).
            Find goes through buses 0 to 255, devices 0 to 31, functions 0 to 7.
Usage:      prepare $base: address call Pci.Read(keep base, focus counter)            → $counter = dword from the configuration space
            prepare $base: address, $work: value call Pci.Write(keep base, keep work)
            prepare $base: class, $work: number call Pci.Find(keep base, keep work, keep value, keep unit, focus counter, item, admin)   → Carry = 1: $counter = address (register 0) of the device
                                                         Carry = 0: there is no device with this number
            Class: (class code << 16) | (subclass << 8) | programming interface, for example 0x0C0330 for xHCI
            (USB 3). Number 0 is the first device, 1 the second and so on.
Notes:      Configuration space only, no interrupts. Not yet tested on real hardware.
```

## Methods

### `Pci.Read(keep base, focus counter)`

*asm method*

```text
Read: $base = address → $counter (r12) = dword. $base is preserved. Changes: rax, rdx, r12.
```

### `Pci.Write(keep base, keep work)`

*asm method*

```text
Write: $base = address, $work = value (dword). Changes: rax, rdx.
```

### `Pci.Find(keep base, keep work, keep value, keep unit, focus counter, item, admin)`

*asm method*

```text
Find: $base = class, $work = number → Carry = 1: $counter (r12) = address of the device. Carry = 0: none.
$base and $work are preserved. Changes: rax, rcx, rdx, rsi, rdi, r11, r12.
```

## Example

```
ibyt_bare
import <BasicBare.ibyt>
import <Pci.ibyt>

Start{
    // look for the first USB 3 device (xHCI, class 0x0C0330) and print its address
    $base@Class: 0x0C0330
    $work@Number: 0                    // 0 = the first device
    prepare $base@Class, $work@Number
    call Pci.Find(keep base, keep work, keep value, keep unit, focus counter, item, admin)
    goto_flag not_carry None

    $base@Number: $counter@Address
    $work@Digits: 8
    prepare $base@Number, $work@Digits
    call BasicBare.PrintHexFix(keep base, keep work, item)
    exit

    ->None->
        $pBase@Text: "no xHCI\n"
        prepare $base@Text
        call BasicBare.Print(keep base, item)
}
```



==================== Play ====================
Play

# Play

**Game management for tile games on BareMetal: key steering, game tick, smooth movement and drawing the map (changes only).**

## Include

```
import <Game.ibyt>
import <Play.ibyt>
```

Call: `call Play.Method(_, base, temp, work, index, counter, slot, value, unit)` (all methods have this register list; only the named registers are used).

## Flow

```text
Once:      prepare $pBase: map, $work: columns, $temp: rows call Play.Setup(_, base, temp, work, index, counter, slot, value, unit, admin)    map = one byte per field, 0 = empty, n = tile n-1
           prepare $base: x, $work: y, $temp: tile size call Play.Origin(_, base, temp, work, index, counter, slot, value, unit)     top left corner of the map
Per frame: call Game.Poll / Game.Held  → prepare $base: keys, $work: held call Play.Begin(_, base, temp, work, index, counter, slot, value, unit)
           prepare $base: 130 call Play.TickDue(_, base, temp, work, index, focus counter, slot, value, unit)    → $counter = 1: a new game tick begins
One tick:  call Play.MoveEnd(_, base, temp, work, index, counter, slot, value, unit)                        finish the movements of the last tick
           call Play.Dir(_, focus base, temp, work, index, counter, slot, value, unit)                            → $base = direction (GK_LEFT..GK_DOWN, only one) + GK_FIRE
           game rules; report each movement:  prepare $base: from, $work: to, $temp: tile call Play.MoveAdd(_, base, temp, work, index, counter, slot, value, unit)
           call Play.MoveMark(_, base, temp, work, index, counter, slot, value, unit)
Drawing:   call Play.Draw(base, temp, work, index, counter, slot, value, unit, item, admin)        changed fields (after display/panels, before Game.Frame)
           call Play.MoveDraw(base, temp, work, index, counter, slot, value, unit, item, admin)    draw moving figures smoothly (every frame)
More:      Play.Skin (value → other tile), Play.Dirty / Play.DirtyAll (redraw), Play.MoveClear (level change), Play.Now (ms)
```

## Sprites from text

Tiles are described as a pixel image in letters and brought to the tile size (pixels repeated, up to 32 x 32). So a game needs no assembler to draw its images.

```text
prepare $pBase: sheet, $work: tile size, $temp: count call Play.SheetBegin(_, base, temp, work, index, counter, slot, value, unit, admin)   clear the sheet (int32 per pixel, tiles side by side)
prepare $base: character, $work: 0xRRGGBB call Play.Pal(_, base, temp, work, index, counter, slot, value, unit)                            color of a letter (ASCII); without a color = transparent
call Play.SpriteBegin(_, base, temp, work, index, counter, slot, value, unit)
prepare $pTemp: "..aab.." call Play.SpriteRow(_, base, temp, work, index, counter, slot, value, unit, admin)                                      per row; as many rows as columns
prepare $base: tile call Play.SpriteEnd(_, base, temp, work, index, counter, slot, value, unit)
prepare $base: from, $work: to call Play.SpriteCopy(_, base, temp, work, index, counter, slot, value, unit)  /  Play.SpriteFlip(_, base, temp, work, index, counter, slot, value, unit)      copy / mirror left-right
```

Then `Game.Sheet` with the sheet (width = count * tile size). Example: `apps/cave/Main.ibyt`, method `Sprites`.

## Panels and text

```text
prepare $base: y, $work: height call Play.Panel(keep base, temp, work, index, counter, slot, value, unit, item, admin)                                         dark panel with frame, centered (at most 600 pixels wide)
prepare $base: y, $work: size, $pTemp: "text", $value: 0xRRGGBB call Play.TextCenter(_, base, temp, work, index, counter, slot, value, unit)  text centered
```

## Behavior of the keys

- A tap moves exactly one field; held keys start running after 3 ticks.
- With several directions the one pressed last applies.
- A held key counts only as long as the keyboard still repeats it (160 ms after the last signal, directly after the first press 600 ms tolerance). Stuck keys (lost release) thereby lose their effect.

## Grenzen

At most 64 x 32 fields, 256 movements per tick. Fields are given as row * columns + column. If the game changes a field without MoveAdd, Draw notices it by comparing with what was drawn last.

## More methods

### `Play.Keys(_, focus base, temp, work, index, counter, slot, value, unit)`

*method*

```text
Keys: → $base = all directions that apply in this tick (several at once, diagonals), with protection against stuck keys.
```

## Example

```
ibyt_bare
import <BasicBare.ibyt>
import <Keyboard.ibyt>
import <Bios.ibyt>
import <Paging.ibyt>
import <Vbe.ibyt>
import <Gfx.ibyt>
import <Clock.ibyt>
import <Game.ibyt>
import <Play.ibyt>

int32 Sheet[2048]                     // tile sheet: 2 tiles of 32 x 32 pixels
byte Map[96]                          // 12 x 8 fields: 0 = empty, 1 = wall (tile 0), 2 = figure (tile 1)

Start{
    $temp@Space: 0x800000
    prepare $temp@Space
    call Gfx.OpenBest(base, temp, work, counter, value, unit, item, admin)
    goto_flag not_carry NoMode
    $base@Buffer: 0x2000000
    prepare $base@Buffer
    call Game.Init(keep base)

    // Two tiles from text: letters are colors, "." is transparent
    $pBase@Sheet: Sheet
    $work@TileSize: 32
    $temp@Tiles: 2
    prepare $base@Sheet, $work@TileSize, $temp@Tiles
    call Play.SheetBegin(=)
    $base@Char: 'a'
    $work@Rgb: 0x808080
    prepare $base@Char, $work@Rgb
    call Play.Pal(=)
    $base@Char: 'b'
    $work@Rgb: 0xFFD000
    prepare $base@Char, $work@Rgb
    call Play.Pal(=)

    call Play.SpriteBegin(=)                          // tile 0: wall
    $pTemp@Row: "aaaa"
    prepare $temp@Row
    call Play.SpriteRow(=)
    $pTemp@Row: "aaaa"
    prepare $temp@Row
    call Play.SpriteRow(=)
    $pTemp@Row: "aaaa"
    prepare $temp@Row
    call Play.SpriteRow(=)
    $pTemp@Row: "aaaa"
    prepare $temp@Row
    call Play.SpriteRow(=)
    $base@Tile: 0
    prepare $base@Tile
    call Play.SpriteEnd(=)

    call Play.SpriteBegin(=)                          // tile 1: figure
    $pTemp@Row: ".bb."
    prepare $temp@Row
    call Play.SpriteRow(=)
    $pTemp@Row: "bbbb"
    prepare $temp@Row
    call Play.SpriteRow(=)
    $pTemp@Row: "bbbb"
    prepare $temp@Row
    call Play.SpriteRow(=)
    $pTemp@Row: ".bb."
    prepare $temp@Row
    call Play.SpriteRow(=)
    $base@Tile: 1
    prepare $base@Tile
    call Play.SpriteEnd(=)

    $pBase@Image: Sheet
    $work@SheetWidth: 64
    $temp@TileWidth: 32
    $value@TileHeight: 32
    prepare $base@Image, $work@SheetWidth, $temp@TileWidth, $value@TileHeight
    call Game.Sheet(keep base, keep work, keep temp, keep value)

    $base: 13                                        // the figure stands on field 13 (row * 12 + column), it waits in xmm2
    $xmm2: $base

    // map: wall at the edge, figure on field 13
    $index@Field: 0
    ->FillMap->
        $base@Row: $index@Field
        $base /: 12
        $work@Column: $index@Field
        $temp@Rest: $base
        $temp *: 12
        $work -: $temp
        $value@Value: 0
        compare ($base = 0) goto_true Wall
        compare ($base = 7) goto_true Wall
        compare ($work = 0) goto_true Wall
        compare ($work = 11) goto_true Wall
        goto Set

        ->Wall->
            $value: 1

        ->Set->
        Map[$index@Field]: $value@Value
        $index +: 1
        compare ($index < 96) goto_true FillMap↑
    Map[13]: 2

    $pBase@Map: Map
    $work@Cols: 12
    $temp@Rows: 8
    prepare $base@Map, $work@Cols, $temp@Rows
    call Play.Setup(=)
    $base@X: 100                                     // top left corner of the map, tile size 32
    $work@Y: 100
    $temp@TileSize: 32
    prepare $base@X, $work@Y, $temp@TileSize
    call Play.Origin(=)

    call Play.DirtyAll(=)                            // draw everything in the first frame

    ->Loop->
        call Game.Poll(focus base, focus counter)    // fetch keys and pass them on to Play
        $slot: $base@Keys                            // the pressed keys wait in slot (Held does not list it)
        call Game.Held(focus base)
        $work@Held: $base
        $base@Pressed: $slot
        prepare $base@Pressed, $work@Held
        call Play.Begin(=)

        $base@Ms: 130                                // a game tick begins every 130 ms
        prepare $base@Ms
        call Play.TickDue(=)
        compare ($counter@Due = 0) goto_true Draw

        call Play.MoveEnd(=)
        call Play.Dir(=)                             // $base = direction (GK_LEFT ... GK_DOWN)
        $work@Delta: 0
        compare ($base != GK_LEFT) goto_true NotLeft
        $work: -1

        ->NotLeft->
        compare ($base@Dir != GK_RIGHT) goto_true NotRight
        $work: 1

        ->NotRight->
        compare ($base@Dir != GK_UP) goto_true NotUp
        $work: -12

        ->NotUp->
        compare ($base@Dir != GK_DOWN) goto_true NotDown
        $work: 12

        ->NotDown->
        compare ($work@Delta = 0) goto_true Draw
        $temp@Old: $xmm2
        $work +: $temp
        $index@New: $work
        _: Map[$index@New]
        compare (_ != 0) goto_true Draw          // wall: stay where you are
        Map[$temp]: 0
        Map[$index]: 2
        $xmm2: $index
        $base@From: $temp
        $work@To: $index
        $temp@Tile: 1
        prepare $base@From, $work@To, $temp@Tile
        call Play.MoveAdd(=)
        call Play.MoveMark(=)

        ->Draw->
        call Play.Draw(=)                            // changed fields
        call Play.MoveDraw(=)                        // moving figures, smoothly
        $base@Fps: 60
        prepare $base@Fps
        call Game.Frame(keep base)
        goto Loop↑

    ->NoMode->
        $pBase@Text: "no graphics mode\n"
        prepare $base@Text
        call BasicBare.Print(keep base, item)
}
```


## More methods of Play (read from the source)

### Play.Skin
prepare $base@Value, $work@Tile
call Play.Skin(_, base, temp, work, index, counter, slot, value, unit)
Skin: $base = map value, $work = tile number that is drawn instead (default is value - 1). Have the affected fields redrawn afterwards with Dirty.

### Play.Dirty
prepare $base@Cell
call Play.Dirty(_, base, temp, work, index, counter, slot, value, unit)
Dirty: $base = field index: is redrawn at the next Draw.

### Play.MoveClear
call Play.MoveClear(_, base, temp, work, index, counter, slot, value, unit)
MoveClear: discard all reported movements (level change).

### Play.Now
call Play.Now(_, base, temp, work, index, counter, slot, value, unit)
Now: → $base = milliseconds since program start (as read at Play.Begin).


==================== README ====================
ibyt – Library

# ibyt – Library

Each module has its own description here (`Name.md`) with all public methods, register lists and notes. Include with `import <Name.ibyt>`.

| Module | Purpose | public methods |
|---|---|---|
| [Acpi](Acpi.md) | find and read the ACPI tables of the BIOS: number of processor cores (only with ibyt_bare and ibyt_app). | 3 |
| [Ahci](Ahci.md) | SATA disks through AHCI as drives 0xD8–0xDF in Disk, also after Efi.Boot (ibyt_bare, ibyt_app, ibyt_efi). | 2 |
| [Ai](Ai.md) | small self-learning decision maker (tabular Q-learning) with reward table, skill throttling and learning on/off; also on BareMetal. | 10 |
| [AiFile](AiFile.md) | save and load the brain of Ai as a file (Linux). | 2 |
| [Args](Args.md) | read the command line. | 2 |
| [Array](Array.md) | array access as elements: Array.Get, Array.Set (Array.ele, no module behind it). | 2 |
| [Ascii](Ascii.md) | standard ASCII characters (0–127) as defines | 0 |
| [Auth](Auth.md) | users, passwords and sessions for small web servers (salted PBKDF2 keys, users.dat, cookie sessions). | 6 |
| [Ball](Ball.md) | three bouncing balls for the terminal demo (elements Ball.Init, Ball.Update). | 2 |
| [Basic](Basic.md) | small helper methods. | 26 |
| [BasicBare](BasicBare.md) | like Basic, but for ibyt_bare (no operating system, no syscalls). | 30 |
| [Bios](Bios.md) | arbitrary BIOS calls (INT n) from 64-bit mode (only with ibyt_bare and ibyt_app). | 5 |
| [Bms](Bms.md) | files and information from ibytBMS for apps: read and write files without bringing the drivers along (only with ibyt_app, ibytBMS 0.41). | 14 |
| [Build](Build.md) | starts nasm and ld automatically | 2 |
| [Clock](Clock.md) | Time, speaker and randomness for BareMetal games, plus the CPU time stamp counter (only with ibyt_bare and ibyt_app). | 8 |
| [Console](Console.md) | the standard module for text in the terminal (Linux): clear screen, set cursor, colors, read lines, single keys without waiting. | 14 |
| [ConsoleGfx](ConsoleGfx.md) | console games: dot graphics (one dot = 2 characters wide), sprites, keyboard without waiting. | 20 |
| [Db](Db.md) | small database with tables and typed columns (flag, int, time, float, text), journal file data.db, CSV export and import (Linux). | 28 |
| [Disk](Disk.md) | read and write sectors, find drives (with ibyt_bare and ibyt_app). | 7 |
| [Dns](Dns.md) | resolve names: "example.org" -> IP address (Linux only, without libc, through Net). | 3 |
| [Efi](Efi.md) | text, keyboard, screen (GOP) and handover to the own drivers (Boot) for UEFI programs (only with ibyt_efi). | 8 |
| [EfiDisk](EfiDisk.md) | drives of the UEFI firmware as drives 0xC0–0xCF in Disk, only before Efi.Boot (only with ibyt_efi). | 1 |
| [ExFat](ExFat.md) | read files from exFAT drives (large USB sticks and SD cards; with ibyt_bare and ibyt_app). | 14 |
| [Fat](Fat.md) | read files from FAT drives (FAT12, FAT16, FAT32; with ibyt_bare and ibyt_app). | 17 |
| [FatWrite](FatWrite.md) | save files and folders to FAT drives: Save, Mkdir, Delete (FAT12, FAT16, FAT32; with ibyt_bare and ibyt_app). | 3 |
| [Float](Float.md) | floating-point numbers: check and normalize text | 1 |
| [Fs](Fs.md) | check, delete and rename files and directories (Linux only, builds on Sys). | 8 |
| [Game](Game.md) | building blocks for BareMetal games: frame clock, keys, tile sheet and sprites, tile map, collision (graphics only; ibyt_bare and ibyt_app). | 13 |
| [Gfx](Gfx.md) | drawing in graphics mode: pixels, rectangles, lines, text (only with ibyt_bare and ibyt_app; 32 bits per pixel). | 12 |
| [GpuI915](GpuI915.md) | Intel graphics (i915) through the kernel: memory objects, blitter, compute and Mix on the execution units (Linux only, Intel Haswell). | 17 |
| [Hda](Hda.md) | Intel HD Audio sound card: tones and sound data through the analog output (only with ibyt_bare and ibyt_app). | 15 |
| [Heap](Heap.md) | memory at run time (Linux, mmap/munmap, without libc) | 4 |
| [Http](Http.md) | HTTP/1.1 client and small server (Linux only, without libc, through Net and Dns). | 11 |
| [Input](Input.md) | key state for BareMetal games, independent of the frame rate (only ibyt_bare; needs Keyboard and Clock). | 6 |
| [IO](IO.md) | read and write files, collect text in a buffer (Linux, system calls) | 15 |
| [IOBare](IOBare.md) | output for ibyt_bare (without an operating system) | 7 |
| [Keyboard](Keyboard.md) | PS/2 and USB keyboard without an operating system (only with ibyt_bare, use together with BasicBare). | 5 |
| [Math](Math.md) | integer, bit and float math | 45 |
| [Mem](Mem.md) | memory blocks (binary data, 0 bytes belong to it; for strings there is String). | 1 |
| [Memmap](Memmap.md) | read the memory map of the BIOS (only with ibyt_bare and ibyt_app). | 7 |
| [Net](Net.md) | networking: TCP and UDP, client and server, IPv4 and IPv6 (Linux only, through the system calls, without libc). | 20 |
| [Ntfs](Ntfs.md) | read files from NTFS drives (Windows format; with ibyt_bare and ibyt_app). | 14 |
| [Number](Number.md) | small number operations for element chains: Add, Sub, Mul, Min, Max (Number.ele). | 5 |
| [Nvme](Nvme.md) | NVMe SSDs as drives 0xD0–0xD7 in Disk, also after Efi.Boot (ibyt_bare, ibyt_app, ibyt_efi). | 2 |
| [Paging](Paging.md) | make all of main memory and PCI registers reachable: MapAll, Pool, MapMmio, MapPci, Wc (ibyt_bare, ibyt_app, ibyt_efi after Efi.Boot). | 5 |
| [Pci](Pci.md) | find PCI devices and read and write their configuration (only with ibyt_bare and ibyt_app). | 3 |
| [Play](Play.md) | game management for tile games on BareMetal: key steering, game tick, smooth movement and drawing the map (changes only). | 25 |
| [Ram](Ram.md) | use all the RAM with heap: Ram.All (ibyt_bare and ibyt_app). | 1 |
| [Rtc](Rtc.md) | real time clock of the PC (CMOS) for BareMetal (only with ibyt_bare and ibyt_app). | 1 |
| [Sha256](Sha256.md) | SHA-256 fingerprints and password keys (PBKDF2-HMAC-SHA256). | 2 |
| [Sort](Sort.md) | sorting and searching (heapsort: always O(n log n), needs no extra memory). | 5 |
| [Sound](Sound.md) | simple tones and melodies (Linux, through the player aplay) | 4 |
| [Storage](Storage.md) | internal drives in one call: starts Nvme and Ahci, first drive, count (ibyt_bare, ibyt_app, ibyt_efi). | 4 |
| [String](String.md) | functions for 0-terminated byte strings (ASCII). | 25 |
| [Sys](Sys.md) | thin layer over the Linux system calls (Linux only, not for ibyt_bare). | 33 |
| [Table](Table.md) | small key-value table in memory: build, sort, search (heapsort + binary search). | 8 |
| [Time](Time.md) | Unix time, date, time of day, weekday and formatting. | 14 |
| [Timer](Timer.md) | time measurement: CPU ticks and nanoseconds | 3 |
| [Trap](Trap.md) | watchpoint: halts the computer when the program writes or reads a chosen variable (only with ibyt_bare and ibyt_trap). | 2 |
| [Usb](Usb.md) | find and start USB 3 controllers (xHCI), detect devices, use USB storage as drives and a USB keyboard (only with ibyt_bare and ibyt_app). | 11 |
| [Vbe](Vbe.md) | set the graphics mode of the graphics card (VESA BIOS Extensions; only with ibyt_bare and ibyt_app). | 13 |
| [Vulkan](Vulkan.md) | GPU computing through the system library libvulkan.so.1: devices, buffers, the Mix task (Linux, any card with a Vulkan driver). | 7 |
| [Web](Web.md) | a tiny web server: listen, accept visitors, answer with pages, read form fields and header lines (Linux only, without libc). | 5 |
| [World](World.md) | large tile map for BareMetal games: camera follows a point, only the visible section is drawn, obstacles can be queried. | 12 |



==================== Ram ====================
Ram

# Ram

**Use all the RAM with `heap` (ibyt_bare and ibyt_app).**

## Include

```
import <Memmap.ibyt>
import <Paging.ibyt>
import <Ram.ibyt>
```

Call: `call Ram.All(focus counter, item, admin)`. Memmap and Paging come before Ram in the imports (libraries do not import each other).

## Overview

```text
Purpose:    An ibyt_bare image owns the whole computer, and so does an ibyt_app program once ibytBMS has started it. heap and free start with the memory behind the image,
            up to the end of its BIOS area and the first GiB (the only part that is mapped at start). Ram.All gives the heap all the rest.
Method:     Ram.All makes the memory above the first GiB reachable (Paging.MapAll; the room for the page tables, 4096 bytes per GiB, comes from the heap and is never given back)
            and puts every usable area of the memory map behind the old end of the heap into the free list.
Rules:      Call it once at the start. The program needs at least one heap statement (the heap runtime is only written then).
            A block lies in one piece of RAM: the largest block is the largest area of the memory map. A hole that the hardware reserves (for example 2 MiB at 0x20000000
            on some laptops) cannot be crossed.
            Use heap and free, or Memmap.Claim with your own partitioning, not both. At most 64 free pieces in the heap; that is enough for a normal memory map.
Image/app:  The same program text runs as ibyt_bare image and as ibyt_app program under ibytBMS; only the directive changes. The app gets all RAM behind its own end
            (ibytBMS gives the start in the cell 0x4C20). What lies below the load address (BIOS and the areas of ibytBMS, 8 MiB at the moment) stays outside.
Tested:     QEMU: 512 MiB (510 MiB taken), 4 GiB (4094), 5 GiB (5118), and with a faked 2 MiB hole at 0x20000000 (4092 MiB, no block touches the hole);
            as app under ibytBMS 0.40: 511 MiB usable, 503 taken; 128 MiB: 119; 5 GiB: 5111 of 5119 MiB. No block overlaps another. Not yet on real hardware.
```

## Methods

### `Ram.All(focus counter, item, admin)`

*asm method*

```text
All: makes all usable RAM available to heap and free.
Carry = 1: $counter (r12) = bytes free in the heap now. Carry = 0: no memory map or no heap, nothing changed.
```

To find out the RAM before: `call Memmap.UsableBytes(focus counter)` gives the bytes that the BIOS reports as usable.

## Example

Show the RAM, take it all and use a block of 1.5 GB (more than the first GiB). Compiled and run in QEMU with `-m 2048`: `2047 MiB usable`, `2046 MiB in the heap`, `big block works`.

```
ibyt_bare
import <BasicBare.ibyt>
import <Memmap.ibyt>
import <Paging.ibyt>
import <Ram.ibyt>

Start{
    call Memmap.UsableBytes(focus counter)           // what the BIOS reports as usable
    $base: $counter
    $base >>: 20                                     // in MiB
    prepare $base
    call BasicBare.PrintInt(keep base, item)
    prepare $pBase: " MiB usable\n"
    call BasicBare.Print(keep base, item)

    call Ram.All(focus counter, item, admin)         // the heap gets all the rest
    goto_flag not_carry Failed↓
    $base: $counter
    $base >>: 20
    prepare $base
    call BasicBare.PrintInt(keep base, item)
    prepare $pBase: " MiB in the heap\n"
    call BasicBare.Print(keep base, item)

    heap byte Table[1500000000]                      // 1.5 GB: more than the first GiB
    $pBase: Table
    $base: 7
    $pBase[0]: $base
    $pBase: Table
    $base: 1400000000
    $temp: 9
    $pBase[$base]: $temp
    prepare $pBase: "big block works\n"
    call BasicBare.Print(keep base, item)
    goto Stop↓
    ->Failed
    prepare $pBase: "Error\n"
    call BasicBare.Print(keep base, item)
    ->Stop
    goto Stop↑
}
```

## Use in a program (a big table or a picture buffer)

A program that works with large data (a picture, a database in memory, a recorded sound) declares it as `heap byte Name[size]` after `Ram.All`; it does not need to know where the memory is. The example above does that with a block of 1.5 GB and writes into its first byte and into a byte far behind the first GiB.

## Pitfall

Without a `heap` statement the heap runtime is not written and `Ram.All` fails. Do not mix `heap` with `Memmap.Claim`: both would hand out the same memory. A block can never be larger than the largest area of the memory map, so a computer with 4 GiB of RAM does not give 4 GiB in one block.



==================== Rtc ====================
Rtc

# Rtc

**Real time clock of the PC (CMOS) for BareMetal (only with ibyt_bare and ibyt_app).**

## Include

```
import <Rtc.ibyt>
```

Call: `call Rtc.Read(focus counter)` (register list and effects are given at the method below).

## Overview

```text
Purpose:    Read returns the date and time of the battery-backed clock of the PC, packed into one number.
Method:     CMOS registers through the ports 0x70 and 0x71. Read waits while the clock updates (so that seconds and minutes do not jump during reading)
            and handles binary and BCD values as the clock reports them.
Data:       $counter = minute + 256 * hour + 65536 * day + 2^24 * month + 2^32 * year
            minute = $counter & 255, hour = ($counter >> 8) & 255, day = ($counter >> 16) & 255, month = ($counter >> 24) & 255, year = $counter >> 32 (four digits).
Limits:     No seconds, no weekday. The clock is only as good as the battery and the BIOS setting: usually local time, in QEMU UTC. Under UEFI the clock is the same CMOS clock; this was not tested.
Tested:     QEMU (BIOS): the value matches the host clock (UTC). Not yet on real hardware.
```

## Methods

### `Rtc.Read(focus counter)`

*asm method*

```text
Read: reads the real time clock -> $counter (r12) = minute + 256 * hour + 65536 * day + 2^24 * month + 2^32 * year
Waits while the clock updates. Reads binary or BCD values as the clock reports them. Changes: rax, rcx, rdx, r11, r12.
```

## Example

Show date and time. Compiled and run in QEMU: `2026-12-8 21:29` (the host clock was 22:29 local time, QEMU shows UTC).

```
ibyt_bare
import <BasicBare.ibyt>
import <Rtc.ibyt>

// ShowNum - prints $base as a number, then the character $work
prepare $base@Number, $work@After
private methode ShowNum(base, keep work, item, admin){
    prepare $base
    call BasicBare.PrintInt(keep base, item)
    prepare $base: $work
    call BasicBare.PutChar(keep base, item, admin)
}

Start{
    call Rtc.Read(focus counter)
    $slot: $counter                                  // the packed number waits in a free register

    $base: $slot
    $base >>: 32                                    // year
    prepare $base, $work: 45
    call ShowNum(base, keep work, item, admin)

    $base: $slot
    $base >>: 24
    $base &: 255                                    // month
    prepare $base, $work: 45
    call ShowNum(base, keep work, item, admin)

    $base: $slot
    $base >>: 16
    $base &: 255                                    // day
    prepare $base, $work: 32
    call ShowNum(base, keep work, item, admin)

    $base: $slot
    $base >>: 8
    $base &: 255                                    // hour
    prepare $base, $work: 58
    call ShowNum(base, keep work, item, admin)

    $base: $slot
    $base &: 255                                    // minute
    prepare $base, $work: 10
    call ShowNum(base, keep work, item, admin)
    ->Stop
    goto Stop↑
}
```

## Use in a program (a log with time stamps)

A tool that runs unattended (a copy job, a test, a driver check) writes the time in front of every line so that you can see afterwards when something happened. Compiled and run in QEMU: `[21:29] program started` and `[21:29] drive found`.

```
ibyt_bare
import <BasicBare.ibyt>
import <Rtc.ibyt>

// Two - prints $base (0..99) with two digits
prepare $base@Number
private methode Two(base, work, item, admin){
    compare ($base >= 10) goto_true Print↓
    $work: $base
    prepare $base: 48
    call BasicBare.PutChar(keep base, item, admin)
    $base: $work
    ->Print
    prepare $base
    call BasicBare.PrintInt(keep base, item)
}

// Log - writes "[HH:MM] text" ($pBase = the text, 0-terminated)
prepare $pBase@Text
private methode Log(base, temp, work, counter, slot, item, admin){
    $temp: $base
    call Rtc.Read(focus counter)
    $slot: $counter                                  // the packed number waits in a free register
    prepare $base: 91
    call BasicBare.PutChar(keep base, item, admin)
    $base: $slot
    $base >>: 8
    $base &: 255
    prepare $base
    call Two(base, work, item, admin)
    prepare $base: 58
    call BasicBare.PutChar(keep base, item, admin)
    $base: $slot
    $base &: 255
    prepare $base
    call Two(base, work, item, admin)
    prepare $pBase: "] "
    call BasicBare.Print(keep base, item)
    prepare $pBase: $pTemp
    call BasicBare.Print(keep base, item)
    prepare $base: 10
    call BasicBare.PutChar(keep base, item, admin)
}

Start{
    prepare $pBase: "program started"
    call Log(base, temp, work, counter, slot, item, admin)
    prepare $pBase: "drive found"
    call Log(base, temp, work, counter, slot, item, admin)
    ->Stop
    goto Stop↑
}
```

## Pitfall

The clock holds local time or UTC, depending on the BIOS setting: a program cannot know which. A computer without a battery shows a wrong date (often 2000 or 1980): check the year before you trust the value.
Read the clock once and take the parts from the saved number; two calls shortly one after the other can return different minutes.



==================== Sha256 ====================
Sha256

# Sha256

**SHA-256 fingerprints and password keys (PBKDF2-HMAC-SHA256); Linux and ibyt_bare.**

## Include

```
import <Sha256.ibyt>
```

Call: `call Sha256.Method(...)` (register lists and effects are given at the methods below). `Hkdf`, `P256`, `Tls` and `Auth` build on this module: import it first.

## Overview

```text
Purpose:    Hash turns any data into a fixed 32 byte fingerprint that cannot be turned back.
            Pbkdf2 turns a password into a key that is expensive to guess. Passwords are stored as such a key, never as plain text.
Method:     SHA-256 as in FIPS 180-4 (blocks of 64 bytes, 64 rounds). PBKDF2 (RFC 8018) repeats HMAC-SHA256; the inner and the
            outer state of the HMAC are computed only once, so one repetition costs just two blocks.
Data:       sha256Pub64.SaltLen   length of the salt, 1 to 51 bytes (start value 16)
            sha256Pub64.Iter      number of repetitions (start value 100000; Auth uses 120000, about 80 ms)
            Key[32]               result of Pbkdf2 (Sha256.Key)
Limits:     The salt can have at most 51 bytes. A password of any length is allowed (over 64 bytes it is hashed first).
Tested:     SHA-256("abc") = ba7816bf ...
```

## Methods

### `Sha256.Hash(_, keep base, keep temp, keep work, item, admin)`

*asm method*  ·  prepare `$base@Data, $temp@Out, $work@Length`

```text
Hash: $base = data (any bytes), $work = its length in bytes (0 is allowed), $temp = 32 bytes for the fingerprint.
Base, temp and work are preserved. Scratch: rax, rcx, rdx, rsi, rdi, r11.
```

### `Sha256.Pbkdf2(_, keep base, keep temp, keep work, item, admin)`

*asm method*  ·  prepare `$base@Password, $temp@Salt, $work@Length`

```text
Pbkdf2: $base = password, $work = its length, $temp = the salt (length in sha256Pub64.SaltLen, repetitions in sha256Pub64.Iter).
The 32 byte key stands in Sha256.Key afterwards. Use a new random salt for every user and store salt and key (not the password).
```

## Example

```
import <Basic.ibyt>
import <Sha256.ibyt>

byte Digest[32]

Start{
    prepare $pBase: "abc", $pTemp: Digest, $work: 3
    call Sha256.Hash(_, keep base, keep temp, keep work, item, admin)

    $index: 0
    loop ($index < 4){                                  // the first 4 bytes as hex: BA 78 16 BF
        $pTemp: Digest
        $value: $pTemp[$index]
        prepare $base: $value call Basic.PrintHex(keep base, item, admin)
        $index++
    }
    prepare $base: 10 call Basic.PrintChar(keep base, item, admin)
}
```

Output: `0xBA0x780x160xBF`.

## Use in a program (store and check a password)

A program never keeps the password. At registration it makes a key from password and a random salt and stores salt and key; at login it makes the key again from the typed password and the stored salt and compares the two keys.
Copy `Sha256.Key` at once: the next `Pbkdf2` overwrites it. (`Auth` does exactly this and also keeps users, sessions and the file.)

```
ibyt_regcheck
import <Basic.ibyt>
import <Mem.ibyt>
import <String.ibyt>
import <Sha256.ibyt>

byte Salt[16]                                           // demo salt; a real program takes 16 random bytes per user
byte Stored[32]                                         // what a user record keeps: salt and key, never the password

Start{
    Sha256.sha256Pub64.SaltLen: 16
    Sha256.sha256Pub64.Iter: 1000                       // the demo is fast; real programs use 100000 and more

    prepare $pBase: Salt, $pTemp: "0123456789abcdef"
    call String.StrCopy(keep base, keep temp, focus counter, item, admin)

    // register: compute the key and keep it
    prepare $pBase: "secret", $pTemp: Salt, $work: 6
    call Sha256.Pbkdf2(_, keep base, keep temp, keep work, item, admin)
    $pBase: Stored
    $pTemp: Sha256.Key
    $index: 0
    loop ($index < 32){                                 // keep a copy: Sha256.Key is overwritten by the next Pbkdf2
        $value: $pTemp[$index]
        $pBase[$index]: $value
        $index++
    }

    // login: the same password and salt must give the same key
    prepare $pBase: "secret", $pTemp: Salt, $work: 6
    call Sha256.Pbkdf2(_, keep base, keep temp, keep work, item, admin)
    prepare $pBase: Stored, $pTemp: Sha256.Key, $work: 32
    call Mem.Compare(keep base, keep temp, keep work, focus counter, item)
    goto_flag not_carry Wrong
    prepare $pBase: "password right\n"
    call Basic.Print(keep base, item, admin)
    exit

    ->Wrong
    prepare $pBase: "password wrong\n"
    call Basic.Print(keep base, item, admin)
}
```

Output: `password right` (with another password: `password wrong`).

## Pitfall

`Pbkdf2` takes its time on purpose (about 80 ms at 120000 repetitions). Call it once per login, not in a loop, and never in a path that attackers can trigger without limit (`Auth.Login` counts wrong attempts for that).



==================== Sort ====================
Sort

# Sort

**Sorting and searching (heapsort: always O(n log n), needs no extra memory).**

## Include

```
import <Sort.ibyt>
```

Call: `call Sort.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Numbers:  int64 arrays, signed, ascending.      $base = array, $work = count
Texts:    arrays of fixed record length, each record a 0-terminated string (for example 32 bytes per name).
          $base = array, $work = count, $value = record length in bytes. Sorted by byte values (like String.StrCompare).
Search:   only in arrays that are already sorted (binary search). carry = 1: found, $counter = index.
          carry = 0: not found, $counter = position where the value would have to be inserted.
All methods leave the register values unchanged except the listed ones (and the scratch registers).
```

## Example

Sort five numbers (tested, output `-3 0 17 40 99`):

```
import <Basic.ibyt>
import <Sort.ibyt>

public int64 Numbers[5]: {40, -3, 17, 99, 0}

Start{
    $pBase@Numbers: Numbers
    $work@Count: 5
    prepare $base@Numbers, $work@Count
    call Sort.Sort64(keep base, keep work, focus _, item, admin)     // Numbers = -3, 0, 17, 40, 99
}
```

Heapsort is not stable: equal texts can swap their order. `Search64` and `SearchRecords` search binarily only in arrays that are already sorted.

## Methods

### `Sort.Sort64(keep base, keep work, focus _, item, admin)`

*asm method*

```text
Sort64: sorts $work numbers from $base in ascending order (signed).
Example:  prepare $pBase: Numbers, $work: 100 call Sort.Sort64(keep base, keep work, focus _, item, admin)
```

### `Sort.Reverse64(keep base, keep work, focus _, item)`

*asm method*

```text
Reverse64: reverses the order of $work numbers from $base (together with Sort64 this gives descending).
```

### `Sort.Search64(keep base, keep work, keep value, focus counter, focus _, item)`

*asm method*

```text
Search64: binary search for the number $value in $work sorted numbers from $base.
carry = 1: found, $counter = index. carry = 0: not there, $counter = index where it would have to be inserted (0 to $work).
```

### `Sort.SortRecords(keep base, keep work, keep value, focus _, item, keep admin)`

*asm method*

```text
SortRecords: sorts $work records of $value bytes each from $base by the text at the start of the record (0-terminated, by byte values).
The record may carry any data behind the text; it moves along. The text must fit in the record length (including the 0 byte).
Example:  prepare $pBase: Names, $work: 12, $value: 32 call Sort.SortRecords(keep base, keep work, keep value, focus _, item, keep admin)
```

### `Sort.SearchRecords(keep base, keep temp, keep work, keep value, focus counter, focus _, admin)`

*asm method*

```text
SearchRecords: binary search for the text $temp in $work records of $value bytes each from $base, sorted by SortRecords.
carry = 1: found, $counter = index of the record. carry = 0: not there, $counter = position for insertion.
```




==================== Sound ====================
Sound

# Sound

**simple tones and melodies (Linux, through the player aplay)**

## Include

```
import <Sound.ibyt>
```

Call: `call Sound.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Purpose:    Square-wave tone and melodies on the sound card, 8000 Hz, 8 bit, mono. The sound goes through a pipe to the
            player process aplay, which the method Start starts.
Usage:      call Sound.Start(_, item, admin)   ...   call Sound.Beep(_, keep base, keep temp, item, admin) or call Sound.Play(keep base, keep _, item, admin)   ...   call Sound.Stop(_, item, admin)
            Play plays pairs (tone, length), the tempo is in Sound.soundPub32.Tempo. More at the methods below.
Notes:      Whether aplay exists you only notice when listening (Start only reports whether the process ran).
```

## Methods

### `Sound.Start(_, item, admin)`

*asm method*

```text
Starts the player. Carry = process started (whether aplay exists you only notice when listening).
```

### `Sound.Beep(_, keep base, keep temp, item, admin)`

*asm method*

```text
Square-wave tone. in: $base = frequency in Hz (0 = rest), $temp = duration in ms (max. 1000).
Returns at once, the sound keeps running in the player.
```

### `Sound.Stop(_, item, admin)`

*asm method*

```text
Ends the player and waits until everything has been played.
```

### `Sound.Play(keep base, keep _, item, admin)`

*asm method*

```text
Plays a melody. in: $pBase = pointer to pairs (Tone, Length), 1 byte each.
The melody ends at Length.End (0); Length.Repeat (1) jumps back to the start.
The tempo is in Sound.soundPub32.Tempo (quarter notes per minute). Sound.Halt not equal to 0 ends Play after the current note.
Each note sounds for 15/16, the last 1/16 is silence, so that equal tones one after the other sound separate.
Play returns only when everything has been written into the pipe (the pipe holds about 8 seconds). For background music
call it as a core method in a thread of its own. All registers are preserved.
```

## Example

```
import <Sys.ibyt>
import <Time.ibyt>
import <Sound.ibyt>

Start{
    call Sound.Start(_, item, admin)
    goto_flag not_carry Done

    // 440 Hz for 500 ms (returns at once, the tone keeps playing in the player)
    $base@Hz: 440
    $temp@Ms: 500
    prepare $base@Hz, $temp@Ms
    call Sound.Beep(_, keep base, keep temp, item, admin)

    $value@Milliseconds: 600
    prepare $value@Milliseconds
    call Time.SleepMs(_, keep value, item, admin)
    call Sound.Stop(_, item, admin)

    ->Done->
}
```



==================== Storage ====================
Storage

# Storage

**The internal drives of the computer in one call: NVMe (0xD0 to 0xD7) and SATA (0xD8 to 0xDF), whatever the computer has.**

## Include

```
import <Pci.ibyt>
import <Paging.ibyt>
import <Disk.ibyt>
import <Nvme.ibyt>
import <Ahci.ibyt>
import <Storage.ibyt>
import <Fat.ibyt>
```

Call: `call Storage.Method(...)`. `Paging.MapAll` comes first, and for registers above the mapped memory `Paging.Pool` and `Paging.MapPci` (see Nvme, Ahci).

## Overview

```text
Purpose:    A program should not have to know whether the computer has an NVMe SSD or a SATA disk. Storage starts both drivers (Nvme and Ahci), enters every drive it finds
            into Disk and tells how many there are. Then Disk, Fat, FatWrite, ExFat and Ntfs work with them.
Room:       A 4096-aligned address in mapped memory with Need() bytes free (0x2E000: Nvme and Ahci one after the other); reserved for the drivers afterwards.
Notes:      The drivers work after Efi.Boot too. If one of the two finds nothing, the other one still works.
Limits:     Only 512-byte sectors, at most 8 NVMe namespaces and 8 SATA disks, one command at a time. Intel computers in RAID mode (RST) show no disks (set "SATA mode" to AHCI).
Tested:     QEMU: NVMe alone, AHCI alone, both together (2 drives, both read HELLO.TXT), without a drive (Carry = 0, code 1).
            On a UEFI-only notebook (AMD) with an NVMe SSD: found automatically, size and FAT partition right. SATA only in QEMU.
WARNING:    Write overwrites data without asking.
```

## Methods

### `Storage.Need(focus counter)`

*asm method*

```text
Need: $counter (r12) = bytes of the room: Nvme and Ahci one after the other.
```

### `Storage.Init(base, work, temp, value, unit, index, focus counter, item, admin)`

*asm method*  ·  prepare `$base@Room`

```text
Init: starts Nvme and Ahci with the room in $base and enters every drive into Disk.
Carry = 1: $counter = number of drives (NVMe and SATA together). Carry = 0: nothing found, $counter = the larger error code of the two drivers (see Nvme and Ahci).
```

### `Storage.First(focus counter)`

*asm method*

```text
First: $counter (r12) = number of the first drive: 0xD0 (NVMe), else 0xD8 (SATA), else 0.
```

### `Storage.Count(keep base, focus counter)`

*asm method*  ·  prepare `$base@Kind`

```text
Count: $base = 0: $counter = number of NVMe drives; $base = 1: number of SATA disks.
```

## Example

```
ibyt_efi
import <Efi.ibyt>
import <Paging.ibyt>
import <Gfx.ibyt>
import <Memmap.ibyt>
import <Pci.ibyt>
import <Disk.ibyt>
import <Fat.ibyt>
import <Nvme.ibyt>
import <Ahci.ibyt>
import <Storage.ibyt>
import <Keyboard.ibyt>
import <Bios.ibyt>

// UEFI program with its own drivers for the internal drives: leaves the firmware, starts Storage and reads /HELLO.TXT from the first internal drive.
byte Buf[64]

// Show - writes the text in $pTemp at the left edge of the screen in line $work
prepare $pTemp@Text, $work@Line
private methode Show(base, work, keep counter, temp, keep unit, keep value){
    prepare $base@Rgb: 0xFFFFFF
    call Gfx.Color(keep counter)
    prepare $base@X: 20, $work@Y, $pTemp@Text
    call Gfx.Text(keep base, keep work, keep temp, keep value, keep unit)
}

Start{
    call Efi.Init(keep base, item, admin)
    call Efi.Gop(base, item, admin)                      // take over the screen of the firmware BEFORE Boot
    goto_flag not_carry Halt
    call Efi.Boot(base, work, temp, value, unit, counter, item, admin)    // from here on the firmware is gone
    goto_flag not_carry Halt

    call Memmap.Claim(focus base, focus counter)         // free memory for the drivers
    $temp: $base
    $temp +: 4095
    $temp &: -4096
    $peta: $temp                                         // the room waits in peta (no driver here lists it)
    prepare $base: $temp
    call Paging.MapAll(keep base, focus counter, item, admin)
    $base: $peta
    $base +: 0x100000
    prepare $base, $work: 0x10000
    call Paging.Pool(keep base, keep work)               // room for page tables above 1 GiB
    call Paging.MapPci(base, work, temp, value, unit, counter, item, admin)
    prepare $base: 0
    call Gfx.Init(keep base, keep counter)
    goto_flag not_carry Halt

    $base: $peta
    $base +: 0x120000                                    // room for the drivers (Storage.Need bytes, 4096-aligned)
    prepare $base
    call Storage.Init(base, work, temp, value, unit, index, focus counter, item, admin)
    goto_flag not_carry NoDrive

    call Storage.First(focus counter)                    // 0xD0 = first NVMe drive, 0xD8 = first SATA disk
    prepare $base: $counter, $work: 0
    call Fat.Mount(keep base, keep work, keep temp, focus value, focus counter)
    goto_flag not_carry NoDrive
    prepare $pBase: "/HELLO.TXT"
    call Fat.Open(keep base, keep work, keep temp, focus counter, item)
    goto_flag not_carry NoDrive
    prepare $pTemp: Buf, $work: 40
    call Fat.Read(keep base, keep work, keep temp, keep value, keep unit, focus counter, item, admin)
    $index: $counter
    $pBase: Buf
    $value: 0
    $pBase[$index]: $value
    prepare $pTemp: Buf, $work: 40
    call Show(base, keep counter, temp, keep unit, keep value, work)
    exit

    ->NoDrive
    prepare $pTemp: "no internal drive or no HELLO.TXT", $work: 40
    call Show(base, keep counter, temp, keep unit, keep value, work)

    ->Halt
    exit
}
```

Tested in QEMU with OVMF and `-device nvme`, and with `-device ahci`: in both cases `Hello from the second drive` appears from `/HELLO.TXT` on the internal drive.

## Use in a program (one start for every computer)

An installer, a rescue tool or a game that saves on the internal disk calls `Storage.Init`, reads `Storage.First` for the first drive, and mounts it with `Fat.Mount`; `Storage.Count` tells how many NVMe and SATA drives there are, for a choice by the user.
The example above is the complete order: `Efi.Gop` and `Efi.Boot` (only for UEFI; a BIOS program starts at `Memmap.Claim`), `Paging`, `Gfx.Init`, `Storage.Init`, `Fat`.

## Pitfall

`Storage.Init` fails (Carry = 0) when neither driver finds a drive: the code is the larger of the two error codes, for example 2 when the registers are not mapped (forgot `Paging.MapPci`). Show the code, it tells the cause.
Never write to a drive that you did not choose yourself: `Disk.Write` overwrites without asking.



==================== String ====================
String

# String

**Functions for 0-terminated byte strings (ASCII).**

## Include

```
import <String.ibyt>
```

Call: `call String.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Conventions (as in the compiler):
  - No variables, everything goes through registers.
  - $base = first string or target, $temp = second string or source.
  - Extra values (character, maximum count) come through prepare into rcx.
  - Result: $counter. Hit/success additionally as carry (call: ... goto_flag carry target).
  - Scratch: rcx, rdx, rsi, rdi, r11 and xmm0/xmm1. All other registers stay untouched.
  - Reading happens only inside the string or in aligned 16-byte blocks that touch it:
    never beyond a page boundary. Writing happens only to the target.
  - Methods that write need writable memory (no "text" literal).
  - Every method is self-contained (no jump into other methods), so that it is compiled on its own.
Overview:  StrLen · StrCopy · StrCopyN · StrCat · StrCompare · StrEqual · StrStarts · StrCompareX · StrEqualX · StrStartsX
            StrFindChar · StrFindCharLast · StrFind · StrCount · StrUpper · StrLower · StrReverse
            StrSkipSpace · StrTrimEnd · CharUpper · CharLower · IsDigit · IsAlpha · IsAlnum
            IsUpper · IsLower · IsSpace · IsHex
```

## Example

Length of a text (tested, result 10):

```
import <Basic.ibyt>
import <String.ibyt>

Start{
    $pBase: "Hello Iron"
    prepare $base@Text
    call String.StrLen(keep base, focus counter, admin)
    $base@Number: $counter@Length
    prepare $base@Number
    call Basic.PrintInt(keep base, item, admin)
}
```

All methods work with 0-terminated texts. `$base` is the first text or the target, `$temp` the second text or the source.

## Methods

### `String.StrLen(keep base, focus counter, admin)`

*asm method*

```text
StrLen: length of a 0-terminated string without the 0.
$pBase = pointer to the string, return _ = length. base is kept.
Reads 16 bytes per step at aligned addresses (no access beyond a page boundary).
Changes xmm0/xmm1 (library working registers), rcx/rdi are scratch.
Example:  prepare $pBase: "Hello" call String.StrLen(keep base, focus counter, admin)
```

### `String.StrCopy(keep base, keep temp, focus counter, item, admin)`

*asm method*

```text
StrCopy: copies the string $temp (source) including the 0 to $base (target).
Return $counter = length without the 0. Source and target must not overlap,
the target must hold length + 1 bytes (with a limited target: StrCopyN).
Length via SSE2, copying in 16-byte blocks (short strings with 8/4/2/1 bytes, without a loop).
Example:  prepare $pBase: target, $pTemp: "Hello" call String.StrCopy(keep base, keep temp, focus counter, item, admin)   // counter = 5
```

### `String.StrCopyN(keep base, keep temp, focus counter, item, admin)`

*asm method*  ·  Preparation: `prepare rcx`

```text
StrCopyN: like StrCopy, but the target holds at most rcx bytes (including the 0).
prepare rcx = size of the target buffer. At most rcx - 1 characters are copied, then always a 0
(with rcx = 0 nothing is written). $counter = number of characters copied without the 0.
carry = 1: the whole string fitted, carry = 0: truncated (or rcx = 0).
The source may be longer than the buffer (and may even end without a 0, as long as at least rcx bytes are readable):
reading goes only to the end of the aligned 16-byte block that contains byte rcx - 1. No overlap.
Example:  $pBase: target  $pTemp: "Hello World"  prepare 6  call String.StrCopyN(keep base, keep temp, focus counter, item, admin)
           // target = "Hello", counter = 5, carry = 0
```

### `String.StrCat(keep base, keep temp, focus counter, item, admin)`

*asm method*

```text
StrCat: appends the string $temp to the end of $base (including the 0).
Return $counter = new total length of $base. The target must be big enough, no overlap.
Example:  prepare $pBase: buffer ("Hello"), $pTemp: " World" call String.StrCat(keep base, keep temp, focus counter, item, admin)   // counter = 11
```

### `String.StrCompare(keep base, keep temp, focus counter, item)`

*asm method*

```text
StrCompare: compares $base with $temp byte by byte (unsigned, like strcmp).
$counter = 0 if equal, otherwise byte from $base minus byte from $temp at the first difference
(signed: negative = $base comes first). carry = 1 if equal.
Example:  call String.StrCompare(keep base, keep temp, focus counter, item) goto_flag carry Equal
```

### `String.StrEqual(keep base, keep temp, focus counter, item)`

*asm method*

```text
StrEqual: equality check. $counter = 1 if equal, otherwise 0. carry = 1 if equal.
Example:  call String.StrEqual(keep base, keep temp, focus counter, item) goto_flag carry Equal
```

### `String.StrStarts(keep base, keep temp, focus counter)`

*asm method*

```text
StrStarts: checks whether $base begins with the string $temp (prefix). An empty prefix always matches.
carry = 1 on a hit. $counter = number of matching characters (on a hit the length of the prefix).
Example:  prepare $pBase: "Hello World", $pTemp: "Hello" call String.StrStarts(keep base, keep temp, focus counter) goto_flag carry Yes
```

### `String.StrCompareX(keep base, keep temp, focus counter, item, admin)`

*asm method*

```text
StrCompareX: like StrCompare. $counter = 0 if equal, otherwise byte($base) - byte($temp) at the first difference. carry = 1 if equal.
Example:  call String.StrCompareX(keep base, keep temp, focus counter, item, admin) goto_flag carry Equal
```

### `String.StrEqualX(keep base, keep temp, focus counter, item, admin)`

*asm method*

```text
StrEqualX: like StrEqual. $counter = 1 if equal, otherwise 0. carry = 1 if equal.
Example:  call String.StrEqualX(keep base, keep temp, focus counter, item, admin) goto_flag carry Equal
```

### `String.StrStartsX(keep base, keep temp, focus counter, item, admin)`

*asm method*

```text
StrStartsX: like StrStarts. carry = 1 if $base begins with $temp; $counter = number of matching characters.
Example:  call String.StrStartsX(keep base, keep temp, focus counter, item, admin) goto_flag carry Yes
```

**SIMD variants (X):** The three X methods return the same as the methods without X, but compare 16 bytes per step (SSE2: `movdqu`, `pcmpeqb`, `pmovmskb`). They read only blocks that lie in the same 4 KiB page (otherwise byte by byte), so never across a page boundary. A block may reach past the end of the string within the same page. The register list additionally contains `admin` (rdi). Measured (20 million calls, same strings): length 4: 2 times faster, 12: 3 times, 32: 3 times, 64: 3.6 times, 200: 5.6 times. If the strings differ at the very first character, the X variant is about 1 ns per call slower.

### `String.StrFindChar(keep base, focus counter, item, admin)`

*asm method*  ·  Preparation: `prepare rcx`

```text
StrFindChar: looks for the first occurrence of a character in $base.
prepare rcx = character (lowest byte). $counter = index of the hit (0 = first character), carry = 1.
Without a hit: carry = 0 and $counter = length of the string. The character 0 finds the end of the string (carry = 1).
SSE2, 16 bytes per step at aligned addresses.
Example:  $pBase: "Hello"  prepare 'l'  call String.StrFindChar(keep base, focus counter, item, admin) goto_flag carry Found   // counter = 2
```

### `String.StrFindCharLast(keep base, focus counter, item)`

*asm method*  ·  Preparation: `prepare rcx`

```text
StrFindCharLast: looks for the last occurrence of a character in $base.
prepare rcx = character (lowest byte). $counter = index of the last hit, carry = 1.
Without a hit: carry = 0 and $counter = length of the string. The character 0 returns the end of the string (carry = 1).
Example:  $pBase: "a/b/c"  prepare '/'  call String.StrFindCharLast(keep base, focus counter, item)   // counter = 3
```

### `String.StrFind(keep base, keep temp, focus counter, item, admin)`

*asm method*

```text
StrFind: looks for the string $temp (needle) in $base (haystack), first occurrence.
$counter = index of the hit, carry = 1. Without a hit: carry = 0 and $counter = length of $base.
An empty needle matches at index 0. The first character of the needle is searched with SSE2 (16 bytes per step),
the rest is compared byte by byte.
Example:  prepare $pBase: "Hello World", $pTemp: "World" call String.StrFind(keep base, keep temp, focus counter, item, admin)   // counter = 6
```

### `String.StrCount(keep base, focus counter, item, admin)`

*asm method*  ·  Preparation: `prepare rcx`

```text
StrCount: counts how often a character occurs in $base (the terminating 0 does not count).
prepare rcx = character (lowest byte). $counter = count.
Example:  $pBase: "Hello"  prepare 'l'  call String.StrCount(keep base, focus counter, item, admin)   // counter = 2
```

### `String.StrUpper(keep base, focus counter, item)`

*asm method*

```text
StrUpper: converts the ASCII letters a-z in $base to A-Z (in place, all other bytes stay).
$counter = length of the string. The memory must be writable; only changed bytes are written.
Example:  call String.StrUpper(keep base, focus counter, item)
```

### `String.StrLower(keep base, focus counter, item)`

*asm method*

```text
StrLower: converts the ASCII letters A-Z in $base to a-z (in place, all other bytes stay).
$counter = length of the string. The memory must be writable; only changed bytes are written.
Example:  call String.StrLower(keep base, focus counter, item)
```

### `String.StrReverse(keep base, focus counter, item, admin)`

*asm method*

```text
StrReverse: reverses $base in place (without the 0). $counter = length.
Example:  prepare $pBase: buffer ("abc") call String.StrReverse(keep base, focus counter, item, admin)   // buffer = "cba", counter = 3
```

### `String.StrSkipSpace(focus base, focus counter, item)`

*asm method*

```text
StrSkipSpace: sets $base to the first character that is not whitespace (space, tab, line break,
\v, \f, \r). $counter = number of characters skipped. The string itself is not changed.
Example:  prepare $pBase: "  Hello" call String.StrSkipSpace(focus base, focus counter, item)   // base points to "Hello", counter = 2
```

### `String.StrTrimEnd(keep base, focus counter, item, admin)`

*asm method*

```text
StrTrimEnd: cuts off the whitespace at the end of $base (writes the 0 in front of the whitespace).
$counter = new length. If nothing changes, nothing is written. The memory must be writable.
Together with StrSkipSpace this gives a complete trim.
Example:  prepare $pBase: buffer ("Hello  ") call String.StrTrimEnd(keep base, focus counter, item, admin)   // buffer = "Hello", counter = 5
```

### `String.CharUpper(keep base, focus counter)`

*asm method*

```text
CharUpper: $counter = the character in $base (lowest byte) as an uppercase letter (a-z -> A-Z), otherwise unchanged.
Example:  prepare $base: 'q' call String.CharUpper(keep base, focus counter)   // counter = 'Q'
```

### `String.CharLower(keep base, focus counter)`

*asm method*

```text
CharLower: $counter = the character in $base (lowest byte) as a lowercase letter (A-Z -> a-z), otherwise unchanged.
Example:  prepare $base: 'Q' call String.CharLower(keep base, focus counter)   // counter = 'q'
```

### `String.IsDigit(keep base)`

*asm method*

```text
IsDigit: '0'-'9'
```

### `String.IsAlpha(keep base)`

*asm method*

```text
IsAlpha: 'A'-'Z' and 'a'-'z'
```

### `String.IsAlnum(keep base)`

*asm method*

```text
IsAlnum: letter or digit
```

### `String.IsUpper(keep base)`

*asm method*

```text
IsUpper: 'A'-'Z'
```

### `String.IsLower(keep base)`

*asm method*

```text
IsLower: 'a'-'z'
```

### `String.IsSpace(keep base)`

*asm method*

```text
IsSpace: space, tab, line break, \v, \f, \r (9-13 and 32)
```

### `String.IsHex(keep base)`

*asm method*

```text
IsHex: '0'-'9', 'A'-'F', 'a'-'f'
```




==================== Sys ====================
Sys

# Sys

**thin layer over the Linux system calls (Linux only, not for ibyt_bare).**

## Include

```
import <Sys.ibyt>
```

Call: `call Sys.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Conventions:
  - The values for the system call come through prepare, in the order of the line before the method:
    fd or path into rdi, buffer into rsi, count into rdx. Example: prepare $work, $base, $temp  call Sys.Read(_, focus counter)
    (Open is the exception: the path is in $base, prepare gives flags and permissions.)
  - Result in $counter. carry = 1: success, $counter = result (fd, byte count, position).
                          carry = 0: error,  $counter = error number (errno, positive, e.g. 2 = ENOENT, 13 = EACCES).
  - rax is changed by the system call and therefore appears as `_` in the list.
    Scratch: rcx, rdx, rsi, rdi, r11. All other registers stay untouched (Linux preserves them across a system call).
```

## Methods

### `Sys.Open(_, focus counter)`

*asm method*  ·  Preparation: `prepare rsi, rdx, rdi`

```text
Open: opens a file or a directory.
rdi = path (0-terminated), prepare rsi = flags (O_*), rdx = access permissions (only with O_CREAT, e.g. 420 = 0644)
Result: $counter = fd
```

### `Sys.Close(_, focus counter)`

*asm method*  ·  Preparation: `prepare rdi`

```text
Close: closes the file rdi (fd). Result: carry.
```

### `Sys.Umount(_, focus counter)`

*asm method*  ·  Preparation: `prepare rsi, rdi`

```text
Umount: unmounts the file system at the path rdi (umount2). prepare rsi = flags (0 = normal).
Result: carry = 1 ok, carry = 0: $counter = error number (16 = EBUSY: still in use, 22 = not mounted).
```

### `Sys.Read(_, focus counter)`

*asm method*  ·  Preparation: `prepare rdx, rdi, rsi`

```text
Read: reads at most rdx bytes from the file rdi (fd) into the buffer rsi
prepare rdx = count. Result: $counter = bytes read (0 = end of file).
```

### `Sys.Read_Inline(_, focus counter)`

*asm-Codeblock*  ·  Preparation: `prepare rdx, rdi, rsi`

```text
See above
```

### `Sys.Write(_, focus counter)`

*asm method*  ·  Preparation: `prepare rdx, rdi, rsi`

```text
Write: writes rdx bytes from the buffer rsi to the file rdi (fd).
prepare rdx = count. Result: $counter = bytes written (can be smaller than rdx).
```

### `Sys.Seek(_, focus counter)`

*asm method*  ·  Preparation: `prepare rsi, rdx, rdi`

```text
Seek: sets the position of the file rdi (fd). prepare rsi = offset, rdx = SEEK_SET/SEEK_CUR/SEEK_END.
Result: $counter = new position (with SEEK_END and offset 0: the file size).
```

### `Sys.Ioctl(_, focus counter)`

*asm method*  ·  Preparation: `prepare rsi, rdi, rdx`

```text
Ioctl: prepare rsi = request, rdx = pointer to the argument. $base = fd.
```

### `Sys.Fsync(_, focus counter)`

*asm method*  ·  Preparation: `prepare rdi`

```text
Fsync: forces the file rdi (fd) to be written to the storage device.
```

### `Sys.GetEuid(_, focus counter)`

*asm method*

```text
GetEuid: effective user number of the program. 0 = root. Result: $counter.
```

### `Sys.Access(_, focus counter)`

*asm method*  ·  Preparation: `prepare rsi, rdi`

```text
Access: checks whether the path rdi is reachable. prepare rsi = mode (0 = exists, 4 = readable, 2 = writable, 1 = executable).
Result: carry = 1 yes, carry = 0: $counter = error number (2 = ENOENT: does not exist, 13 = EACCES).
```

### `Sys.Stat(_, focus counter)`

*asm method*  ·  Preparation: `prepare rdi, rsi`

```text
Stat: reads the properties of the file rdi into the buffer rsi (at least 144 bytes, struct stat).
st_mode is at byte 24 (4 bytes, type = bits 12 to 15: 4 = directory, 8 = file), st_size at byte 48 (8 bytes). Result: carry.
```

### `Sys.Unlink(_, focus counter)`

*asm method*  ·  Preparation: `prepare rdi`

```text
Unlink: deletes the file rdi (no directories). Result: carry, on error $counter = error number (2 = does not exist, 21 = is a directory).
```

### `Sys.Rmdir(_, focus counter)`

*asm method*  ·  Preparation: `prepare rdi`

```text
Rmdir: deletes the empty directory rdi. Result: carry, on error $counter = error number (39 = not empty, 20 = not a directory).
```

### `Sys.Mkdir(_, focus counter)`

*asm method*  ·  Preparation: `prepare rsi, rdi`

```text
Mkdir: creates the directory rdi. prepare rsi = access permissions (493 = 0755). Result: carry, on error $counter = error number (17 = already exists).
```

### `Sys.Rename(_, focus counter)`

*asm method*  ·  Preparation: `prepare rdi, rsi`

```text
Rename: renames rdi to $temp (or moves, within the same file system). If rsi already exists as a file, it is replaced.
Result: carry, on error $counter = error number (18 = other file system).
```

### `Sys.GetDents(_, focus counter)`

*asm method*  ·  Preparation: `prepare rdx, rdi, rsi`

```text
GetDents: reads directory entries (linux_dirent64) of the file rdi (fd) into the buffer rsi.
prepare rdx = buffer size. Result: $counter = bytes in the buffer (0 = no more entries).
Entry: d_ino 8 bytes, d_off 8 bytes, d_reclen 2 bytes (from offset 16), d_type 1 byte, then the name (0-terminated, from offset 19).
```

### `Sys.Socket(_, focus counter)`

*asm method*  ·  Preparation: `prepare rdi, rsi, rdx`

```text
Socket: creates a socket. prepare rdi = family (2 = IPv4, 10 = IPv6), rsi = type (1 = TCP, 2 = UDP), rdx = protocol (0).
Result: $counter = fd
```

### `Sys.Connect(_, focus counter)`

*asm method*  ·  Preparation: `prepare rdx, rdi, rsi`

```text
Connect: connects the socket rdi to the address rsi (sockaddr). prepare rdx = length of the address (16 or 28).
```

### `Sys.Bind(_, focus counter)`

*asm method*  ·  Preparation: `prepare rdx, rdi, rsi`

```text
Bind: binds the socket rdi to the address rsi. prepare rdx = length of the address.
```

### `Sys.Listen(_, focus counter)`

*asm method*  ·  Preparation: `prepare rsi, rdi`

```text
Listen: the socket rdi accepts connections. prepare rsi = queue (for example 128).
```

### `Sys.Accept(_, focus counter, item)`

*asm method*  ·  Preparation: `prepare rdi, rsi`

```text
Accept: waits for a connection at the listen socket rdi. Result: $counter = new fd.
rsi = buffer (at least 28 bytes) for the address of the peer, or 0. The connection is created with SOCK_CLOEXEC.
```

### `Sys.Send(_, focus counter)`

*asm method*  ·  Preparation: `prepare rdx, rdi, rsi`

```text
Send: sends rdx bytes from the buffer rsi over the socket rdi (no SIGPIPE: if the peer has closed, EPIPE comes).
prepare rdx = count. Result: $counter = bytes sent (can be smaller).
```

### `Sys.Recv(_, focus counter)`

*asm method*  ·  Preparation: `prepare rdx, rdi, rsi`

```text
Recv: receives at most rdx bytes from the socket rdi into the buffer rsi.
prepare rdx = count. Result: $counter = bytes received (0 = peer has closed).
```

### `Sys.SendTo(_, keep value, focus counter)`

*asm method*  ·  Preparation: `prepare rdx, rdi, rsi`

```text
SendTo: sends rdx bytes from rsi over the (UDP) socket rdi to the address that $value points to.
prepare rdx = count. The length of the address follows from the family (2 = 16 bytes, 10 = 28 bytes).
```

### `Sys.RecvFrom(_, keep value, focus counter)`

*asm method*  ·  Preparation: `prepare rdx, rdi, rsi`

```text
RecvFrom: receives at most rdx bytes from the (UDP) socket rdi into rsi; the sender address goes to $value (at least 28 bytes, or 0).
prepare rdx = count. Result: $counter = bytes received.
```

### `Sys.SetSockOpt(_, keep base, focus counter, item)`

*asm method*  ·  Preparation: `prepare rsi, rdx, rdi`

```text
SetSockOpt: sets an option on the socket rdi. base points to the value (4 bytes; for option 20/21 SO_RCVTIMEO/SO_SNDTIMEO a 16-byte timeval).
prepare rsi = Ebene (1 = SOL_SOCKET, 6 = TCP, 41 = IPv6), rdx = Option (2 SO_REUSEADDR, 20 SO_RCVTIMEO, 21 SO_SNDTIMEO, TCP 1 = TCP_NODELAY, IPv6 26 = V6ONLY).
```

### `Sys.GetSockName(_, focus counter)`

*asm method*  ·  Preparation: `prepare rdi, rsi`

```text
GetSockName: writes the own address of the socket rdi to rsi (at least 28 bytes). Result: $counter = length of the address.
```

### `Sys.Shutdown(_, focus counter)`

*asm method*  ·  Preparation: `prepare rsi, rdi`

```text
Shutdown: closes one direction of the socket rdi. prepare rsi = 0 read, 1 write, 2 both.
```

### `Sys.Poll(_, focus counter)`

*asm method*  ·  Preparation: `prepare rsi, rdx, rdi`

```text
Poll: waits for events. rdi points to an array of pollfd (8 bytes each: fd int32, events int16, revents int16).
prepare rsi = number of entries, rdx = waiting time in milliseconds (-1 = forever). Result: $counter = number of entries with an event (0 = time expired).
```

### `Sys.Exit(keep base, admin)`

*asm method*

```text
Exit: ends the program with the return value $base (0 = ok). The ibyt word `exit` always returns 0.
```

### `Sys.ReadFile(_, base, temp, work, focus counter)`

*method*

```text
ReadFile: reads a whole small file.
$base = path, $temp = buffer, $work = buffer size (at least 2; the end gets a 0, at most work - 1 bytes are read).
Result: carry = 1: $counter = bytes read, buffer 0-terminated.  carry = 0: $counter = errno.
```

### `Sys.ReadFull(_, base, temp, work, index, focus counter)`

*method*

```text
ReadFull: reads up to $work bytes from $base (fd) into the buffer $temp; repeats until everything is there or the file ends.
Result: carry = 1: $counter = bytes read (smaller than $work only at the end of the file).  carry = 0: $counter = errno.
```

### `Sys.ReadFull_Inline(_, base, temp, work, index, counter)`

*Codeblock*

```text
ReadFull_Inline: like ReadFull (reads exactly $work bytes from $base into $temp, repeats on partial reads), but as an inline block without call/ret.
Carry = 1: $counter = count. Carry = 0: error or end of file too early.
```

### `Sys.WriteFull(_, base, temp, work, index, counter)`

*method*

```text
WriteFull: writes exactly $work bytes from the buffer $temp to $base (fd).
Result: carry = 1: $counter = $work.  carry = 0: $counter = errno (5 = EIO, if the storage device accepts nothing more).
```

## Example

```
import <Sys.ibyt>

Start{
    // write 6 bytes to standard output (fd 1): rdx = count, rdi = fd, rsi = buffer
    $pBase@Text: "Hello\n"
    $work@Count: 6
    prepare $work@Count, 1, $pBase@Text
    call Sys.Write(_, focus counter)
    goto_flag not_carry Failed
    exit

    ->Failed->
        // $counter = error number (errno)
}
```



==================== Table ====================
Table

# Table

**Small key-value table in memory: build, sort, search (heapsort + binary search).**

## Include

```
import <Table.ibyt>
```

Call: `call Table.Method(...)`. Needs no heap and no operating system, the module also runs on BareMetal.

## Overview

```text
Row:      16 bytes = key (int64, signed) + value (int64: a number or a pointer to a text).
Memory:   belongs to the programmer, an int64 array with  6 + 2 * rows + text / 8  entries (100 rows, 800 bytes of text: public int64 Names[306]).
          The first 6 entries (48 bytes) are the head (count, reserve, sorted flag, text used, text reserve), then the rows, then the text block.
Search:   binary if the table is sorted, otherwise linear. Add in ascending key order keeps it sorted,
          otherwise Sort catches up. Duplicate keys are allowed, Find then returns any one of them.
Carry:    1 = success / found, 0 = full / not there.
All methods leave the register values unchanged except the listed ones (and the scratch registers).
```

## Example

Look up PCI vendors (tested):

```
import <Basic.ibyt>
import <Table.ibyt>

public int64 Names[30]          // 6 + 2 * 8 rows + 64 / 8 text

Start{
    $pBase: Namen
    $work: 8
    $value: 64
    prepare $base, $work, $value
    call Table.Init(keep base, keep work, keep value)

    $pTemp: "8086 Intel\n10DE NVIDIA\n1002 AMD/ATI\n"
    prepare $base, $temp
    call Table.LoadText(keep base, keep temp, focus _, item, admin)

    prepare $base
    call Table.Sort(keep base, focus _, item, admin)

    $temp: 0x10DE
    prepare $base, $temp
    call Table.Lookup(keep base, keep temp, focus counter, focus value, focus _, item)
    // carry = 1: $value points to "NVIDIA"
}
```

## Methods

### `Table.Init(keep base, keep work, keep value)`
*asm method.* Turns the array starting at `$base` into an empty table with room for `$work` rows and `$value` bytes of text (for `LoadText`, otherwise 0).

### `Table.Clear(keep base)`
*asm method.* Empties the table, the reserve stays.

### `Table.Count(keep base, focus counter)`
*asm method.* `$counter` = number of rows.

### `Table.Add(keep base, keep temp, keep value, focus _, item)`
*asm method.* Appends the row (`$temp` = key, `$value` = value). carry = 1: ok. carry = 0: the table is full.
If the key is not greater than the last one, the table is unsorted afterwards.

### `Table.LoadText(keep base, keep temp, focus _, item, admin)`
*asm method.* Reads rows of the form `8086 Intel` from the 0-terminated text `$temp` and appends them.
Key = hex number (without `0x`, without sign), a space, then the name up to the line end (`\n`) or the end of the text.
The names are copied into the text block of the table, the value of the row points there. Empty lines are allowed.
carry = 1: everything read. carry = 0: a line is invalid or the rows or the text block are full (the rows before it stay).
Several calls in a row are possible, because a text in ibyt has at most 253 characters. A line must not span two texts.
This way a long fixed list (PCI vendors, device names) is stored as data instead of code.

### `Table.Sort(keep base, focus _, item, admin)`
*asm method.* Sorts by key in ascending order (heapsort, without extra memory, not stable). Nothing happens if the table is already sorted.

### `Table.Find(keep base, keep temp, focus counter, focus _, item)`
*asm method.* Searches for the key `$temp`. carry = 1: found, `$counter` = row number (from 0).
carry = 0: not there, `$counter` = position to insert at (sorted) or the number of rows (unsorted).

### `Table.At(keep base, keep counter, focus temp, focus value, focus _)`
*asm method.* Reads row no. `$counter`. carry = 1: `$temp` = key, `$value` = value. carry = 0: the row does not exist.

### `Table.Lookup(keep base, keep temp, focus counter, focus value, focus _, item)`
*asm method.* Find and fetch the value right away. carry = 1: `$value` = value, `$counter` = row number. carry = 0: not there.



==================== Time ====================
Time

# Time

**Unix time, date, time of day, weekday and formatting.**

## Include

```
import <Time.ibyt>
```

Call: `call Time.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
A date lives in an int16 array with 8 entries (e.g.  public int16 Date[8]):
  [0] year   [1] month 1..12   [2] day 1..31   [3] hour   [4] minute   [5] second
  [6] weekday 0 = Monday .. 6 = Sunday      [7] day of the year, 0 = 1 January
Valid for years 1 to 9999. Seconds before 1970 (negative values) are not intended.
```

## Methods

### `Time.Now(_, item, admin)`

*asm method*

```text
Now: seconds since 1970-01-01 UTC. out: _ = seconds.
```

### `Time.NowMs(_, item, admin)`

*asm method*

```text
NowMs: milliseconds since 1970-01-01 UTC. out: _ = ms.
```

### `Time.Monotonic(_, item, admin)`

*asm method*

```text
Monotonic: milliseconds of a clock that never jumps back (time measurement, frames). out: _ = ms since a fixed point.
```

### `Time.SleepMs(_, keep value, item, admin)`

*asm method*

```text
SleepMs: waits $value milliseconds.
```

### `Time.ToDate(_, keep base, keep value)`

*asm method*

```text
ToDate: splits Unix seconds. in: $value = seconds, $pBase = int16 array[8]. Fills all 8 entries.
```

### `Time.FromDate(_, keep base)`

*asm method*

```text
FromDate: counterpart to ToDate. in: $pBase = int16 array[8] (year, month, day, hour, minute, second). out: _ = Unix seconds.
```

### `Time.IsLeap(_, keep work)`

*asm method*

```text
IsLeap: Carry = $work (year) is a leap year.
```

### `Time.DaysInMonth(_, keep work, keep index)`

*asm method*

```text
DaysInMonth: in: $work = year, $index = month 1..12. out: _ = number of days (0 for an invalid month).
```

### `Time.DayName(_, keep work)`

*asm method*

```text
DayName: in: $work = weekday 0 (Monday) .. 6. out: _ = pointer to the name (0-terminated, "?" if invalid). The names are German (Montag, Dienstag, ...).
```

### `Time.DayNameShort(_, keep work)`

*asm method*

```text
DayNameShort: like DayName, two letters (German: Mo, Di, ...).
```

### `Time.MonthName(_, keep work)`

*asm method*

```text
MonthName: in: $work = month 1..12. out: _ = pointer to the name ("?" if invalid). The names are German (Januar, Februar, ...).
```

### `Time.MonthNameShort(_, keep work)`

*asm method*

```text
MonthNameShort: like MonthName, three letters (German: Jan, Feb, Mär, ...).
```

### `Time.Format(_, keep base, keep temp, keep work, admin)`

*asm method*

```text
Format: writes a date as text. in: $pBase = target buffer (at least 20 bytes), $pTemp = int16 array[8], $work = Time.Fmt.xxx.
out: _ = length without the terminating 0. With an invalid format: empty text.
```

### `Time.FormatDuration(_, keep base, keep value, item, admin)`

*asm method*

```text
FormatDuration: duration as H:MM:SS (hours without an upper limit). in: $pBase = target buffer (at least 28 bytes), $value = seconds.
out: _ = length without the terminating 0.
```

## Example

```
import <Basic.ibyt>
import <Time.ibyt>

public int16 Date[8]

Start{
    // 2000-03-01 00:00:00 UTC = 951868800 seconds
    $pBase@Fields: Date
    $value@Seconds: 951868800
    prepare $base@Fields, $value@Seconds
    call Time.ToDate(_, keep base, keep value)

    $base@Number: Date[0]              // year
    prepare $base@Number
    call Basic.PrintInt(keep base, item, admin)         // 2000

    $work@Year: 2000
    prepare $work@Year
    call Time.IsLeap(_, keep work)
    goto_flag not_carry KeinSchaltjahr
    $pBase@Text: " leap year\n"
    prepare $base@Text
    call Basic.Print(keep base, item, admin)

    ->KeinSchaltjahr->
}
```



==================== Timer ====================
Timer

# Timer

**Time measurement: CPU ticks and nanoseconds**

## Include

```
import <Timer.ibyt>
```

Call: `call Timer.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Purpose:    Ticks returns the CPU clock counter (no system call). Start and Stop measure time in CPU clock ticks (TSC, rdtsc; not in nanoseconds - divided by the clock frequency in GHz it gives nanoseconds):
            Stop writes the duration since Start to Timer.Result.
Usage:  call Timer.Start(_)   ...   call Timer.Stop(_)   prepare $base: Timer.Result call Basic.PrintInt(keep base, item, admin)
```

## Methods

### `Timer.Ticks(_, peta)`

*asm method*

```text
============================================================
 Ticks — CPU clock counter (no syscall, extremely fast)
============================================================
```

### `Timer.Start(_)`

*asm method*

```text
============================================================
 Start — remember the start time (ticks)
============================================================
```

### `Timer.Stop(_)`

*asm method*

```text
============================================================
 Stop — output the difference since Start() (ticks)
============================================================
```


### `Timer.Nano(_, item, admin)`

*asm method*

```text
Nano: nanoseconds since a fixed point in time (CLOCK_MONOTONIC, one system call). Result: _ (rax).
Time measurement: call twice and take the difference. Example:  call Timer.Nano(_, item, admin)  ...  call Timer.Nano(_, item, admin)
```

## Example

```
import <Basic.ibyt>
import <Timer.ibyt>

Start{
    // Two points in time in nanoseconds, the difference is the duration in between
    call Timer.Nano(_, item, admin)
    $slot: _                                         // the first point waits in slot

    call Timer.Nano(_, item, admin)
    _ -: $slot
    $base@Nanoseconds: _
    prepare $base@Nanoseconds
    call Basic.PrintInt(keep base, item, admin)
}
```



==================== Trap ====================
Trap

# Trap

**Watchpoint: halts the computer the moment the program writes (or reads) a chosen variable (only with ibyt_bare and the directive `ibyt_trap`).**

## Include

```
ibyt_bare
ibyt_trap
import <BasicBare.ibyt>
import <Trap.ibyt>
```

Call: `call Trap.Method(...)` (register lists and effects are given at the methods below). The directive `ibyt_trap` gives the program an exception handler (`TrapBare.inc`); `Trap` adds the watchpoints on top of it.

## Overview

```text
Purpose:    Finds in one step who destroys a variable. The processor has four debug registers (DR0 to DR3). Each can watch one address
            and halt as soon as the program writes there (or reads). This costs no run time.
Method:     The halt comes as exception 1. The handler (ibyt_trap) shows RIP (the instruction AFTER the access), DR6 (bit 0 to 3 = which
            watchpoint), the watched address and all registers, first on COM1, then on the screen. Then the computer stands still and the
            watchpoints are off. Look up RIP in MyProgram.asm: the line before it is the culprit.
Limits:     Four watchpoints at the same time. Size 1, 2, 4 or 8 bytes, the address must be divisible by the size.
            A broken stack gives a double fault, which is not caught (it would need a TSS with IST).
            Only ibyt_bare. Without ibyt_trap nothing happens: Watch returns Carry = 0 and the program runs on.
Status:     With compiler 1.45 the directive `ibyt_trap` is rejected (the message wrongly says "missing Start block", open point N-035).
            Everything below was tested without the directive: the program compiles and runs, Watch reports Carry = 0.
```

## Methods

### `Trap.Watch(keep base, keep work, keep temp, item)`

*asm method*  ·  prepare `$base@Address, $work@Size, $temp@Mode`

```text
Watch: $base = address of the variable, $work = size (1, 2, 4 or 8 bytes), $temp = mode: 1 = halt on write, 3 = halt on write or read.
Carry = 1: watchpoint set. Carry = 0: wrong input, all four taken, or compiled without ibyt_trap.
Changes: rax, rcx, rdx, rsi, r11, DR0 to DR3, DR6, DR7.
```

### `Trap.Clear(_)`

*asm method*

```text
Clear: all watchpoints off. Changes: rax.
```

## Example

```
ibyt_bare
import <BasicBare.ibyt>
import <Trap.ibyt>

int64 Score{ Points: 0 }                                 // somebody destroys this value, but who?

// Bug - a method that writes into Score.Points although it should not
private methode Bug(_, base){
    $base: 999
    Score.Points: $base
}

Start{
    prepare $pBase@Variable: Score.Points, $work@Size: 8, $temp@Mode: 1    // Mode 1 = halt on write, 3 = halt on write or read
    call Trap.Watch(keep base, keep work, keep temp, item)
    goto_flag not_carry NoWatch

    call Bug(_, base)                                    // the computer stops here and shows RIP, DR6 and the registers
    call Trap.Clear(_)
    exit

    ->NoWatch
    $pBase@Text: "no watchpoint\n"
    prepare $base@Text
    call BasicBare.Print(keep base, item)
}
```

Output without `ibyt_trap`: `no watchpoint` (tested in QEMU). With `ibyt_trap` the computer stops inside `Bug` and shows the report with RIP and DR6.

## Use in a program (who destroys my variable?)

A value changes and nobody knows why. Put a watchpoint on it at the start: `Trap.Watch` with the address, size 8 and mode 1. The program runs at full speed until some instruction writes the variable; then the report shows RIP. Search this address in `MyProgram.asm`: the instruction before it is the writer. Mode 3 also halts on reading, to find who looks at a value that should be private. When the culprit is found, remove the watchpoint (`Trap.Clear`) or the whole call.

## Pitfall

`Trap.Watch` needs the address as a pointer: `prepare $pBase: Variable`, not `$base: Variable` (that would watch the address that the variable's value points to). Size and address must fit: an 8 byte watch on an address that is not divisible by 8 returns Carry = 0. Check the carry, otherwise you wait in vain for a halt.



==================== Usb ====================
Usb

# Usb

**Find and start USB 3 controllers (xHCI), detect devices, use USB storage as drives and a USB keyboard (only with ibyt_bare and ibyt_app).**

## Include

```
import <Usb.ibyt>
```

Call: `call Usb.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Purpose:    USB driver for ibytBMS. Stage 1: finds the xHCI controller on the PCI bus, takes it over from the BIOS, resets it,
            switches the ports on and returns data of the controller and the state of each port.
            Stage 2: starts the controller (command and event ring), resets the ports that have devices, assigns
            addresses and reads the descriptions (descriptors) of the devices: vendor, product, class, endpoints.
            Following stages: USB storage (mass storage), USB keyboard (HID).
Method:     The controller is operated through its register block in memory (MMIO, base address = PCI BAR0). Init
            switches on memory access and bus master in the PCI command register, reads the capability registers (version,
            number of slots and ports), takes the controller over from the BIOS (USB legacy support: BIOS semaphore gone, SMI off),
            halts it, resets it (HCRST) and switches on the power of the ports. No interrupt, everything is polling.
            Waiting is done with counting loops over register reads and with the TSC (about 20 ms to 80 ms for powering on).
Usage:      import <Pci.ibyt>  import <Paging.ibyt>  import <Usb.ibyt>      (libraries do not import each other)
            prepare $base: room call Paging.MapAll(keep base, focus counter, item, admin)                  once before: the register block is in the upper address space
            call Usb.Init(keep base, keep work, keep value, keep unit, focus counter, item, admin)                                    → Carry = 1: $counter = number of ports
                                                                 Carry = 0: $counter = error code (see below)
            prepare $base: number call Usb.Info(keep base, focus counter)                      → Carry = 1: $counter = value (numbers see below)
            prepare $base: port call Usb.PortStatus(keep base, focus counter)             → Carry = 1: $counter = PORTSC (port 1 to number of ports)
            call Usb.Need(focus counter)                                    → $counter = bytes that the work area must have for Start
            prepare $base: room call Usb.Start(keep base, keep work, keep temp, keep value, keep unit, focus counter, item, admin)                      → Carry = 1: controller runs; Carry = 0: $counter = error code
            call Usb.Scan(keep work, keep temp, keep value, keep unit, focus counter, admin)                                    → Carry = 1: $counter = number of devices detected (at most 4)
            prepare $base: device, $work: field call Usb.DevInfo(keep base, keep work, focus counter)        → Carry = 1: $counter = value (fields see below)
            Room: 4096-aligned address below 4 GiB in mapped memory, Need() bytes free and reserved for the
            reserved for the driver (example: 0x1000000, if Paging.MapAll is at 0x800000).
Error codes: 1 no xHCI controller found
            2 register block not mapped (call Paging.MapAll first)
            3 controller cannot be halted (timeout)
            4 controller reset hangs (timeout)
            5 BAR0 unusable (I/O BAR, 0 or controller does not answer)
            6 Start: Init did not run or room wrong (not 4096-aligned or above 4 GiB)
            7 Start: page size of the controller not 4 KiB or too many scratchpad buffers
            8 Start: controller does not start
            9 Start: the first command (no-op) is not answered
Info:       0 HCIVERSION (BCD, 0x0100 = 1.0)       4 base address of the register block
            1 slots (highest number of devices)          5 size of a context (32 or 64 bytes)
            2 ports                            6 PCI address of the controller (bus<<16 | device<<11 | function<<8)
            3 PCI vendor | device << 16          7 64-bit addressing (0 or 1)
            8 number of devices detected (after Scan)
DevInfo:    0 port (1..)   1 speed (as PORTSC)   2 vendor ID   3 product ID   6 slot number
            4 device: class | subclass << 8 | protocol << 16 (class 0 = given in the interface, 9 = hub)
            5 interface: class | subclass << 8 | protocol << 16 (08 06 50 = storage, 03 01 01 = keyboard)
            7 endpoint addresses: bulk-in | bulk-out << 8 | interrupt-in << 16 (0 = none)
            8 packet sizes bulk: In | Out << 16   9 interrupt: packet size | interval << 16
            10 Schnittstellennummer | Konfigurationsnummer << 8
PORTSC:     bit 0 device connected (CCS), bit 1 port enabled (PED), bit 4 in reset, bits 5 to 8 state (PLS),
            bit 9 power on (PP), bits 10 to 13 speed (1 full 12 Mbit/s, 2 low 1.5 Mbit/s, 3 high 480 Mbit/s,
            4 super 5 Gbit/s, 5 super+ 10 Gbit/s), bit 17 port change (CSC)
Notes:      After Init the controller is halted (R/S = 0) and reset; Start starts it. A hub is detected (class 9),
            but not served: devices behind a hub do not appear. At most 4 devices on the main ports.
            The controller must be in a mapped area, otherwise error 2. Not yet tested on real hardware.
```

## Methods

### `Usb.Init(keep base, keep work, keep value, keep unit, focus counter, item, admin)`

*asm method*

```text
Init: finds the first xHCI controller, takes it over, resets it and switches the ports on.
Carry = 1: $counter (r12) = number of ports. Carry = 0: $counter = error code. Changes: rax, rcx, rdx, rsi, rdi, r11, r12.
```

### `Usb.Info(keep base, focus counter)`

*asm method*

```text
Info: $base = number (0 to 7, see above) → Carry = 1: $counter (r12) = value. Carry = 0: no controller (Init did not run)
or wrong number. Changes: rax, r12.
```

### `Usb.PortStatus(keep base, focus counter)`

*asm method*

```text
PortStatus: $base = port (1 to number of ports) → Carry = 1: $counter (r12) = PORTSC. Carry = 0: wrong number
or Init did not run. Changes: rax, rcx, r12.
```

### `Usb.Need(focus counter)`

*asm method*

```text
Need: size of the work area for Start → Carry = 1: $counter (r12) = bytes. Carry = 0: Init did not run.
Changes: rax, rcx, r12.
```

### `Usb.Start(keep base, keep work, keep temp, keep value, keep unit, focus counter, item, admin)`

*asm method*

```text
Start: $base = room (see above) → Carry = 1: controller runs. Carry = 0: $counter (r12) = error code (2, 6, 7, 8, 9).
Changes: rax, rcx, rdx, rsi, rdi, r11, r12.
```

### `Usb.Scan(keep work, keep temp, keep value, keep unit, focus counter, admin)`

*asm method*

```text
Scan: goes through all ports that have a device and detects the devices. Carry = 1: $counter (r12) = number of devices (0 to 4).
Carry = 0: $counter = 6 (Start did not run). If Scan is called again, it begins from the start (slots are assigned anew).
Changes: rax, rcx, rdx, rsi, rdi, r11, r12.
```

### `Usb.DevInfo(keep base, keep work, focus counter)`

*asm method*

```text
DevInfo: $base = device (0 to number-1), $work = field (0 to 10, see above) → Carry = 1: $counter (r12) = value.
Carry = 0: wrong device or field. Changes: rax, rcx, r12.
```

### `Usb.Mount(keep work, keep temp, keep value, keep unit, focus counter)`

*asm method*

```text
Mount: sets up all detected USB storage devices (interface 08 06 50, sector size 512) as drives: 0xE0, 0xE1, ...
Carry = 1: $counter (r12) = number of drives (0 to 4). Carry = 0: $counter = 6 (Scan did not run).
After that Disk.SetDrive(keep base), Disk.Read, Disk.Write and Disk.Info work on the stick (import the Disk library).
Changes: rax, rcx, rdx, rsi, rdi, r11, r12.
```

### `Usb.Read(_)`, `Usb.Write`

*asm methods*

```text
Read/Write: $index = drive (0 = first), $base = sector, $pTemp = buffer, $work = number of sectors.
Carry = 1: done, $counter = 0. Carry = 0: $counter = 0xAA (no such drive), 0x04 (beyond the end)
or 0x100 + status or completion code of the USB transfer. Write overwrites without asking.
```

### `Usb.DiskSize(_)`

*asm method*

```text
DiskSize: $index = drive → Carry = 1: $counter (r12) = number of sectors, $value (r8) = 512. Carry = 0: no such drive.
```

### `Usb.KeyStart(keep work, keep value, keep unit, focus counter)`

*asm method*

```text
KeyStart: sets up the first USB keyboard (interface 03 01 01, boot protocol). After that Keyboard.TryKey/GetKey also return its keys
(import library Keyboard; layout, Shift and AltGr as with PS/2). Call after Scan.
Carry = 1: $counter (r12) = number of the device. Carry = 0: $counter = 6 (Scan did not run), 10 (no keyboard), 11 (setup failed).
There is no key repeat, and a second keyboard is not served. Changes: rax, rcx, rdx, rsi, rdi, r11, r12.
```

How it fits together: `KeyStart` registers a polling routine at 0x4CA0. `Keyboard.TryKey` calls it when no scancode is ready; it reads finished key reports, converts the changes into scancodes (set 1) and puts them into a ring at 0x4C60, from which `TryKey` reads them like PS/2 bytes. If a program runs under ibytBMS, which has already started USB, the USB keyboard therefore works there too without any Usb code of its own.

## Example

Start the controller, detect devices and print them (the finished program is available as `apps/usbinfo`; tested in QEMU with `-device qemu-xhci -device usb-kbd -device usb-storage`, not yet on real hardware):

```
ibyt_bare
import <BasicBare.ibyt>
import <Paging.ibyt>
import <Pci.ibyt>
import <Usb.ibyt>

Start{
    $base@Space: 0x800000
    prepare $base@Space
    call Paging.MapAll(keep base, focus counter, item, admin)    // the register block of the controller lies above 1 GiB
    call Usb.Init(keep base, keep work, keep value, keep unit, focus counter, item, admin)
    goto_flag not_carry Failed
    call Usb.Need(focus counter)
    $base@Space: 0x1000000                                       // work area: rings, contexts, buffers
    prepare $base@Space
    call Usb.Start(keep base, keep work, keep temp, keep value, keep unit, focus counter, item, admin)
    goto_flag not_carry Failed
    call Usb.Scan(keep work, keep temp, keep value, keep unit, focus counter, admin)
    goto_flag not_carry Failed
    $base@Number: $counter@Devices
    prepare $base@Number
    call BasicBare.PrintInt(keep base, item)                     // number of devices
    exit

    ->Failed->
        $pBase@Text: "no USB\n"
        prepare $base@Text
        call BasicBare.Print(keep base, item)
        exit
}
```

## Notes

- Stage 4 (keyboard): The finished example is available as `apps/usbkey`. Tested in QEMU (`-machine pc,i8042=off -device qemu-xhci -device usb-kbd`). Without a PS/2 controller, port 0x64 constantly reads 0xFF; Keyboard now detects that. Not yet tested on real hardware; some keyboards only report correctly in boot protocol (SET_PROTOCOL is sent).
- After Init the controller belongs to the driver: the BIOS can no longer read USB sticks (INT 13h). If the system runs from a USB stick, note the starts of the BIOS drives beforehand and redirect to the USB drives afterwards with Disk.Redirect (ibytBMS does this at startup).

- Stage 3 (storage): The finished example is available as `apps/usbdisk` (mount, size, read a sector, write a test sector and compare; **writes to the drive**, only with a test stick). Sector size 512 and 32-bit LBA only; a stick that does not answer is not reset again (no stall/reset recovery). Tested in QEMU with `-device qemu-xhci -device usb-storage`, not yet on real hardware.

- Only controllers with an xHCI interface (class 0C0330), the first one found. Computers with only EHCI/UHCI (before about 2012) are left out.
- On computers with EHCI **and** xHCI (like many laptops around 2013) some ports are initially attached to the EHCI controller and are switched over to the xHCI only by the BIOS or the driver. Init then shows ports without a device. On Intel controllers `Init` now switches over by itself (like Linux: PCI register USB3PRM 0xDC → USB3_PSSEN 0xD8 and XUSB2PRM 0xD4 → XUSB2PR 0xD0, followed by a wait of about 100 ms). Not yet tested on real hardware; without the Intel registers you read 0 and nothing changes. Computers with only EHCI (no xHCI) are still left out.
- The waiting times are counting loops over register accesses or TSC ticks, not fixed milliseconds. Commands and transfers wait 1 to 2.5 seconds for an answer.
- The register block of the controller is read with dword accesses only (QEMU returns nonsense for byte and word accesses to capability and port registers). Exception: setting the operating system semaphore during the BIOS handoff writes a single byte, as Linux does.
- Scratchpad buffers (many real controllers require them, QEMU none) are built in, but not yet checked on real hardware.
- All devices must be attached directly to the controller; a hub is detected (class 9), but its ports are not served.
- QEMU with `-machine q35` does not start an ibyt_bare image so far (not even Hello World); testing was done with the default machine `pc`.


## More methods of Usb (read from the source)

### Usb.Write (asm)
prepare $index@Drive, $base@Sector, $temp@Source, $work@Count
call Usb.Write(_)
Write: schreibt wie Disk.Write auf das USB-Laufwerk $index. ACHTUNG: überschreibt Daten ohne Rückfrage. Sonst wie Read.


==================== Vbe ====================
Vbe

# Vbe

**Set the graphics mode of the graphics card (VESA BIOS Extensions; only with ibyt_bare and ibyt_app).**

## Include

```
import <Vbe.ibyt>
```

Call: `call Vbe.Method(...)` (register lists and effects are given at the methods below).

## Overview

```text
Purpose:    List modes, find and switch on a mode with a linear frame buffer (framebuffer), go back to
            text mode. Afterwards drawing is done with the library Gfx (or yourself: pixel = address Frame + y * Pitch + x * 4).
Method:     The BIOS of the graphics card knows the modes, but only in 16-bit mode. Vbe calls it through Bios (INT 10h, AX=4F00h to 4F02h).
            The frame buffer is usually above 1 GiB (for example 0xFD000000); to make it reachable,
            Paging.MapAll must have been called (Gfx.Open does that itself).
Usage:      call Vbe.Detect(keep work, focus counter, item, admin)                      → Carry = 1: VBE there, $counter = version (0x0200 = 2.0, 0x0300 = 3.0)
            prepare $base: no. call Vbe.ListMode(keep base, focus counter)          → Carry = 1: $counter = mode number no. (0-based). Carry = 0: list at its end
            prepare $base: mode call Vbe.ModeInfo(keep base, keep work, focus value, focus unit, focus counter, admin)       → Carry = 1: graphics mode with linear frame buffer; $counter = width,
                                                     $value = height, $unit = bits per pixel. Carry = 0: no such mode
            prepare $base: width, $work: height, $temp: bits call Vbe.FindMode(keep base, keep work, keep temp, keep value, keep unit, focus counter)
                                                   → Carry = 1: $counter = mode number; 0: there is no such mode
            prepare $base: mode call Vbe.SetMode(keep base, keep work, admin)        → Carry = 1: mode is on. Afterwards Frame, Pitch, Width, Height, Bpp, Shifts return the values
            call Vbe.Frame(focus counter)                       → $counter = address of the frame buffer
            call Vbe.Pitch(focus counter)  /  Width()  /  Height()  /  Bpp()      → $counter
            call Vbe.Shifts(focus value, focus unit, focus counter)                      → $counter = bit position red, $value = green, $unit = blue
            call Vbe.Font(keep work, focus counter, admin)                        → $counter = address of the BIOS 8x16 font (256 * 16 bytes), 0 = none
            call Vbe.TextMode(keep work, admin)                    → back to text mode 80x25 (clears the screen)
            prepare $base@Block call Vbe.Adopt(keep base, keep work, admin)   → takes over a screen that the loader switched on (UEFI)
Notes:      A program must call Vbe.TextMode before it ends, otherwise the screen stays in graphics mode and the
            final message cannot be seen. Modern computers with UEFI without BIOS compatibility (CSM) have no VBE:
            there Efi.Gop switches the screen on and Vbe.Adopt takes the values over.
            Vbe uses the first 1024 bytes of the exchange buffer of Bios (0x70000): answer block 0x70000, mode info
            0x70200, copy of the mode list 0x70400. A mode counts as usable only with bit 0 (supported), bit 4 (graphics), bit 7 (linear
            frame buffer) and, with more than 8 bits per pixel, with the memory model "direct color".
```

## Methods

### `Vbe.Detect(keep work, focus counter, item, admin)`

*asm method*

```text
Detect: asks the graphics card for VBE → Carry = 1: there, $counter (r12) = version. Copies the mode list to 0x70400.
```

### `Vbe.ListMode(keep base, focus counter)`

*asm method*  ·  prepare `$base@Number`

```text
ListMode: $base = no. (0-based) → Carry = 1: $counter (r12) = mode number. Carry = 0: list at its end (or Detect missing).
Changes: rax, r12.
```

### `Vbe.ModeInfo(keep base, keep work, focus value, focus unit, focus counter, admin)`

*asm method*  ·  prepare `$base@Mode`

```text
ModeInfo: $base = mode → Carry = 1: usable graphics mode; $counter (r12) = width, $value (r8) = height, $unit (r9) = bits
per pixel. Carry = 0: not usable. Afterwards the mode info is at 0x70200. Changes: rax, rcx, rdx, rsi, rdi, r11, r8, r9, r12.
```

### `Vbe.FindMode(keep base, keep work, keep temp, keep value, keep unit, focus counter)`

*asm method*  ·  prepare `$base@Width, $work@Height, $temp@Bits`

```text
FindMode: $base = width, $work = height, $temp = bits per pixel → Carry = 1: $counter (r12) = mode number.
Carry = 0: no mode with exactly these values (after Detect). Changes: rax, rcx, rdx, rsi, rdi, r11, r8, r9, r12.
```

### `Vbe.SetMode(keep base, keep work, admin)`

*asm method*  ·  prepare `$base@Mode`

```text
SetMode: $base = mode → switches on the mode with a linear frame buffer. Carry = 1: on, the values are ready (Frame, Pitch,
Width, Height, Bpp, Shifts). Carry = 0: not usable or rejected by the card; the screen stays in the old mode.
Changes: rax, rcx, rdx, rsi, rdi, r11, r8, r9, r12.
```

### `Vbe.TextMode(keep work, admin)`

*asm method*

```text
TextMode: back to text mode 80x25 (BIOS mode 3). The screen is cleared. Changes: rax, rcx, rdx, rsi, rdi, r11.
```

### `Vbe.Font(keep work, focus counter, admin)`

*asm method*

```text
Font: asks the BIOS for the built-in 8x16 font → $counter (r12) = address of the 256 characters of 16 bytes each (one byte per
row, bit 7 = left pixel), 0 if the BIOS does not deliver it. The table is in ROM below 1 MiB. Changes: rax, rcx, rdx, rsi, rdi, r11, r12.
```

### `Vbe.Adopt(keep base, keep work, admin)`

*asm method*  ·  prepare `$base@Block`

```text
Adopt: for a loader that has already switched the screen on (UEFI: Efi.Gop). $base = address of 8 int64 numbers: frame buffer, bytes per row,
width, height, bits per pixel, bit position red, green, blue (the same order as the values of Frame, Pitch, Width, Height, Bpp, Shifts).
The numbers are taken over; Gfx then works as after SetMode, without BIOS and without Paging.MapAll (the firmware has mapped the frame buffer).
The BIOS font is not there under UEFI: Efi.Gop therefore stores the address of its own font (256 * 16 bytes) after the call; Vbe.Font returns it, and 0 means "ask the BIOS".
You normally do not call Adopt yourself, Efi.Gop does it.
Changes: rax, rcx, rsi, rdi.
```

### `Vbe.Frame(focus counter)`

*asm method*

```text
Frame: → $counter (r12) = address of the frame buffer (0: no graphics mode). Changes: r12 only.
```

### `Vbe.Pitch(focus counter)`

*asm method*

```text
Pitch: → $counter (r12) = bytes per screen row. Changes: r12 only.
```

### `Vbe.Width(focus counter)`

*asm method*

```text
Width: → $counter (r12) = width in pixels. Changes: r12 only.
```

### `Vbe.Height(focus counter)`

*asm method*

```text
Height: → $counter (r12) = height in pixels. Changes: r12 only.
```

### `Vbe.Bpp(focus counter)`

*asm method*

```text
Bpp: → $counter (r12) = bits per pixel. Changes: r12 only.
```

### `Vbe.Shifts(focus value, focus unit, focus counter)`

*asm method*

```text
Shifts: → $counter (r12) = bit position of red, $value (r8) = green, $unit (r9) = blue in the pixel. Changes: r8, r9, r12.
```

## Example

```
ibyt_bare
import <BasicBare.ibyt>
import <Bios.ibyt>
import <Vbe.ibyt>

Start{
    call Vbe.Detect(keep work, focus counter, item, admin)
    goto_flag not_carry NoVbe

    // Is there a mode 1024 x 768 with 32 bits per pixel? Output: its number
    $base@Width: 1024
    $work@Height: 768
    $temp@Bits: 32
    prepare $base@Width, $work@Height, $temp@Bits
    call Vbe.FindMode(keep base, keep work, keep temp, keep value, keep unit, focus counter)
    goto_flag not_carry NoMode

    $base@Number: $counter@Mode
    prepare $base@Number
    call BasicBare.PrintHex(keep base, item)
    exit

    ->NoMode->
        $pBase@Text: "no mode 1024x768\n"
        prepare $base@Text
        call BasicBare.Print(keep base, item)
        exit

    ->NoVbe->
        $pBase@Text: "no VBE\n"
        prepare $base@Text
        call BasicBare.Print(keep base, item)
}
```

## Use in a program (choose a mode with a fallback)

`FindMode` asks for exactly one size, so a program lists its wishes in order of preference and takes the first one that exists. `SetMode` switches it on, `Gfx.Init` takes it over, `Vbe.Width` and its friends tell the real size.

```
ibyt_bare
import <BasicBare.ibyt>
import <Keyboard.ibyt>
import <Bios.ibyt>
import <Paging.ibyt>
import <Vbe.ibyt>
import <Gfx.ibyt>

// Choose your own mode: try 1280 x 1024 first, then 1024 x 768 (both with 32 bits per pixel)
Start{
    call Vbe.Detect(keep work, focus counter, item, admin)
    goto_flag not_carry NoVbe

    prepare $base: 1280, $work: 1024, $temp: 32
    call Vbe.FindMode(keep base, keep work, keep temp, keep value, keep unit, focus counter)
    goto_flag carry Found
    prepare $base: 1024, $work: 768, $temp: 32
    call Vbe.FindMode(keep base, keep work, keep temp, keep value, keep unit, focus counter)
    goto_flag not_carry NoMode

    ->Found
    $base@Mode: $counter                                 // FindMode delivers the mode number in $counter
    prepare $base@Mode
    call Vbe.SetMode(keep base, keep work, admin)
    goto_flag not_carry NoMode

    prepare $base@Space: 0x800000                        // room for the page tables, as with Gfx.Open
    call Gfx.Init(keep base, keep counter)
    goto_flag not_carry Leave

    prepare $base@Rgb: 0x2060A0
    call Gfx.Color(keep counter)
    call Gfx.Clear(keep base, keep work, keep temp, keep value)
    prepare $base@Rgb: 0xFFFFFF
    call Gfx.Color(keep counter)
    call Vbe.Width(focus counter)                        // the real size of the screen
    $base@X: $counter
    $base /: 2                                           // a white square in the middle
    $work@Y: 300
    $temp@Width: 40
    $value@Height: 40
    prepare $base@X, $work@Y, $temp@Width, $value@Height
    call Gfx.Fill(keep base, keep work, keep temp, keep value, keep unit, keep counter, item, admin)

    call Keyboard.Init(_, admin)
    ->Wait->
        call Keyboard.GetKey(_, focus base)
        compare ($base@Key = 0) goto_true Wait↑

    ->Leave
    call Gfx.Close(_)                                    // always back to text mode before the end
    exit

    ->NoMode
    ->NoVbe
    $pBase@Text: "no suitable graphics mode\n"
    prepare $base@Text
    call BasicBare.Print(keep base, item)
}
```

Tested in QEMU (1280 x 1024).

## Pitfall

Without BIOS compatibility (all UEFI-only computers) `Vbe.Detect` finds nothing and the other methods have nothing to work on. Check the carry of `Detect` and call `Efi.Gop` there, it hands the screen to `Vbe.Adopt`. `Vbe.TextMode` belongs before every exit of the program.



==================== Vulkan ====================
Vulkan

# Vulkan

**GPU computing through the system library `libvulkan.so.1` (Linux; every card with a Vulkan driver, also software such as `llvmpipe`).**

## Include

```
import <Basic.ibyt>
import <Vulkan.ibyt>
```

`extern "libvulkan.so.1"` is already in the library; the program does not have to write anything else. The program is linked dynamically and needs `libvulkan1` and the driver of the card on the computer (Ubuntu: `sudo apt install libvulkan1 mesa-vulkan-drivers`).

## Overview

```text
Purpose:    Let the graphics card (or a software renderer) calculate many numbers at once. In contrast to GpuI915 (kernel directly, Intel Haswell only), Vulkan talks to the loader,
            so every card with a Vulkan driver can be reached (Intel, AMD, NVIDIA, llvmpipe).
Flow:       Init (load Vulkan, count the devices) -> DeviceInfo (name and type of a device) -> Select (choose a device) -> Alloc (buffers) -> Pointer (address for the CPU)
            -> fill the input -> Mix (the GPU calculates, waits for the end) -> Pointer of the result buffer -> read -> Close.
Task:       Mix is the only task today: for each number x, per round: x = x + 0x9E3779B9; x ^= x << 13; x ^= x >> 17; x ^= x << 5 (32 bit). The same as GpuI915.Mix.
            Numbers: 1 to 4 194 240 (at most 65535 groups of 64), rounds 1 to 16.
Buffers:    visible to CPU and GPU and coherent: the CPU reads and writes through the address of Pointer, without a copy. At most 8 buffers.
Errors:     Carry = 0, $counter = error number: 1 to 255 is the Vulkan result without sign (9 = VK_ERROR_INCOMPATIBLE_DRIVER, 3 = out of memory, ...);
            1000 no Vulkan device, 1001 invalid device number, 1002 no compute queue, 1003 no visible memory, 1004 too many buffers (at most 8), 1005 wrong handles or values.
Type:       DeviceInfo gives $counter: 1 integrated GPU, 2 discrete GPU, 3 virtual GPU, 4 CPU/software.
Tested:     Linux (Ubuntu 24.04) with the software driver lavapipe (llvmpipe, Mesa 25.2): 1 device, 1024 numbers, 1 round: all 1024 results equal the calculation on the CPU.
            Earlier: Intel HD 4600 (Haswell, driver hasvk), 2026-11-01, correct result, 1 round 1838 us, 16 rounds 7207 us (see ibyt-67).
```

## Methods

### `Vulkan.Init(_, base, temp, work, index, focus counter, slot, value, unit, item, admin, keep peta)`

*method*

```text
Init: loads Vulkan, creates an instance and counts the devices. Result: $counter = number (1 to 8).
```

### `Vulkan.DeviceInfo(_, base, focus temp, focus work, index, focus counter, slot, item, admin, keep peta)`

*method*  ·  prepare `$base@Number`

```text
DeviceInfo: $base = device number (0 to number-1). Result: $counter = type (1 integrated, 2 discrete, 3 virtual, 4 CPU),
$work = vendor ID, $temp = pointer to the name (null-terminated, valid until the next DeviceInfo).
```

### `Vulkan.Select(_, base, temp, work, index, counter, slot, value, unit, item, admin, keep peta)`

*method*  ·  prepare `$base@Number`

```text
Select: chooses the device $base, creates device, queue, shader, pipeline and command buffer.
```

### `Vulkan.Alloc(_, base, temp, work, index, focus counter, slot, value, unit, item, admin, keep peta)`

*method*  ·  prepare `$base@Bytes`

```text
Alloc: creates a buffer with $base bytes, visible for CPU and GPU (and mapped in by the CPU). Result: $counter = handle (1 to 8).
```

### `Vulkan.Pointer(_, base, temp, work, index, focus counter, slot, value, unit)`

*method*  ·  prepare `$base@Handle`

```text
Pointer: $base = handle. Result: $counter = address of the buffer in the memory of the CPU.
```

### `Vulkan.Mix(_, base, temp, work, index, counter, slot, value, unit, item, admin, keep peta)`

*method*  ·  prepare `$base@Input, $temp@Output, $work@Count, $index@Rounds`

```text
Mix: mixes $work numbers from buffer $base into buffer $temp, $index rounds (1 to 16). Waits for the end.
Numbers: 1 to 4194240 (upper limit 65535 groups of 64). The buffers need at least 4 bytes per number (not checked).
```

### `Vulkan.Close(_, base, item, admin, keep peta)`

*method*

```text
Close: releases the Vulkan instance (the objects below it are cleaned up by the operating system at exit).
```

## How it is built
- `LoadFns` fetches the functions through `vkGetInstanceProcAddr` into a table; `Cf` calls them with the arguments from the field `Arg` (C calling convention, stack aligned; six arguments in registers, two on the stack). Only one `extern` is needed in the source text.
- The Vulkan structures are built in the work field `Sc` with `Poke32`/`Poke64`/`PokeP`; the byte offsets are in the comments (Vulkan specification 1.0, x86-64).
- The compute shader (SPIR-V, 511 words) is in `LoadShader` as assignments; source `tools/vulkan/mix.comp`, generated with `glslangValidator`.
- Only the instance is cleaned up (`Close`); buffers, pipeline and devices are freed by the operating system on exit.

## Limits
- At most 8 devices, 8 buffers, one task (`Mix`). Custom shaders are not planned yet (the field `Spirv` is fixed).
- No check of the buffer lengths against the amount of numbers.
- The Haswell driver `hasvk` (Mesa) reports "Haswell Vulkan support is incomplete". Compute ran anyway: hardware test on Intel HD 4600 (2026-11-01) with the correct result, 1 round 1838 µs, 16 rounds 7207 µs (see ibyt-67).
- On systems without Vulkan the program does not start (loader: "cannot open shared object file").


## Example

A larger test with timing is `apps/vkvec/Main.ibyt` (device list, then 1 048 576 numbers with 1 and 16 rounds: GPU against CPU scalar and SSE2, with time and comparison; not run for this document).

Load Vulkan, show the devices, let the GPU mix 1024 numbers and show the result for the number 5. Compiled and run on Linux with lavapipe: `1 device(s): llvmpipe (LLVM 20.1.2, 256 bits)` and `0x5110A6FE`, the same value as the calculation on the CPU.

```
import <Basic.ibyt>
import <Vulkan.ibyt>

define N: 1024                                     // numbers for the GPU

Start{
    call Vulkan.Init(_, base, temp, work, index, focus counter, slot, value, unit, item, admin, keep peta)
    goto_flag not_carry NoVulkan↓
    $base: $counter
    prepare $base
    call Basic.PrintInt(keep base, item, admin)      // number of devices
    prepare $pBase: " device(s): "
    call Basic.Print(keep base, item, admin)

    prepare $base: 0                                 // device 0: show its name
    call Vulkan.DeviceInfo(_, base, focus temp, focus work, index, focus counter, slot, item, admin, keep peta)
    goto_flag not_carry NoVulkan↓
    $base: $temp                                     // the name of the device
    prepare $base
    call Basic.Print(keep base, item, admin)
    prepare $base: 10
    call Basic.PrintChar(keep base, item, admin)

    prepare $base: 0                                 // use device 0
    call Vulkan.Select(_, base, temp, work, index, counter, slot, value, unit, item, admin, keep peta)
    goto_flag not_carry Failed↓
    prepare $base: 4096                              // buffer for the input: 1024 numbers
    call Vulkan.Alloc(_, base, temp, work, index, focus counter, slot, value, unit, item, admin, keep peta)
    goto_flag not_carry Failed↓
    $peta: $counter                                  // input handle waits in peta (Vulkan calls keep it, the driver changes all others)
    prepare $base: 4096                              // buffer for the result
    call Vulkan.Alloc(_, base, temp, work, index, focus counter, slot, value, unit, item, admin, keep peta)
    goto_flag not_carry Failed↓
    $counter <<: 8                                   // output handle in the next byte of peta
    $peta |: $counter

    $base: $peta
    $base &: 255
    prepare $base
    call Vulkan.Pointer(_, base, focus counter, index, slot, temp, unit, value, work)
    $pBase: $counter
    $index: 0
    ->Fill
        int32 $pBase[$index]: $index
        $index++
        compare ($index < N) goto_true Fill↑

    $base: $peta
    $base &: 255
    $temp: $peta
    $temp >>: 8
    prepare $base, $temp, $work: N, $index: 1        // the GPU mixes every number in 1 round
    call Vulkan.Mix(_, base, temp, work, index, counter, slot, value, unit, item, admin, keep peta)
    goto_flag not_carry Failed↓

    $base: $peta
    $base >>: 8
    prepare $base
    call Vulkan.Pointer(_, base, focus counter, index, slot, temp, unit, value, work)
    $pBase: $counter
    $index: 5                                        // result for the number 5
    $counter: int32 $pBase[$index]
    $base: $counter
    prepare $base
    call Basic.PrintHex(keep base, item, admin)
    prepare $pBase: "\n"
    call Basic.Print(keep base, item, admin)

    call Vulkan.Close(_, base, item, admin, keep peta)
    goto Stop↓
    ->NoVulkan
    ->Failed
    prepare $pBase: "Error\n"
    call Basic.Print(keep base, item, admin)
    ->Stop
}
```

## Use in a program (calculate on the GPU and check on the CPU)

A program that hands a big calculation to the GPU checks the first run against the same calculation on the CPU, as a test of the driver and the card. Compiled and run with lavapipe: `0 of 1024 results differ`. (The device name and number are the same as above.)

```
import <Basic.ibyt>
import <Vulkan.ibyt>

define N: 1024                                     // numbers for the GPU

Start{
    call Vulkan.Init(_, base, temp, work, index, focus counter, slot, value, unit, item, admin, keep peta)
    goto_flag not_carry NoVulkan↓
    $base: $counter
    prepare $base
    call Basic.PrintInt(keep base, item, admin)      // number of devices
    prepare $pBase: " device(s): "
    call Basic.Print(keep base, item, admin)

    prepare $base: 0                                 // device 0: show its name
    call Vulkan.DeviceInfo(_, base, focus temp, focus work, index, focus counter, slot, item, admin, keep peta)
    goto_flag not_carry NoVulkan↓
    $base: $temp                                     // the name of the device
    prepare $base
    call Basic.Print(keep base, item, admin)
    prepare $base: 10
    call Basic.PrintChar(keep base, item, admin)

    prepare $base: 0                                 // use device 0
    call Vulkan.Select(_, base, temp, work, index, counter, slot, value, unit, item, admin, keep peta)
    goto_flag not_carry Failed↓
    prepare $base: 4096                              // buffer for the input: 1024 numbers
    call Vulkan.Alloc(_, base, temp, work, index, focus counter, slot, value, unit, item, admin, keep peta)
    goto_flag not_carry Failed↓
    $peta: $counter                                  // input handle waits in peta (Vulkan calls keep it, the driver changes all others)
    prepare $base: 4096                              // buffer for the result
    call Vulkan.Alloc(_, base, temp, work, index, focus counter, slot, value, unit, item, admin, keep peta)
    goto_flag not_carry Failed↓
    $counter <<: 8                                   // output handle in the next byte of peta
    $peta |: $counter

    $base: $peta
    $base &: 255
    prepare $base
    call Vulkan.Pointer(_, base, focus counter, index, slot, temp, unit, value, work)
    $pBase: $counter
    $index: 0
    ->Fill
        int32 $pBase[$index]: $index
        $index++
        compare ($index < N) goto_true Fill↑

    $base: $peta
    $base &: 255
    $temp: $peta
    $temp >>: 8
    prepare $base, $temp, $work: N, $index: 1        // the GPU mixes every number in 1 round
    call Vulkan.Mix(_, base, temp, work, index, counter, slot, value, unit, item, admin, keep peta)
    goto_flag not_carry Failed↓

    $base: $peta
    $base >>: 8
    prepare $base
    call Vulkan.Pointer(_, base, focus counter, index, slot, temp, unit, value, work)
    $pTemp: $counter
    $index: 0
    $unit: 0                                         // number of wrong results
    ->Check
        $base: $index                                // x = number + 0x9E3779B9
        $base +: 0x9E3779B9
        $base &: 0xFFFFFFFF
        $work: $base                                 // x ^= x << 13
        $work <<: 13
        $work &: 0xFFFFFFFF
        $base ^: $work
        $work: $base                                 // x ^= x >> 17
        $work >>: 17
        $base ^: $work
        $work: $base                                 // x ^= x << 5
        $work <<: 5
        $work &: 0xFFFFFFFF
        $base ^: $work
        $value: int32 $pTemp[$index]                 // the result of the GPU
        compare ($value = $base) goto_true Same
        $unit++
        ->Same
        $index++
        compare ($index < N) goto_true Check↑
    $base: $unit
    prepare $base
    call Basic.PrintInt(keep base, item, admin)
    prepare $pBase: " of 1024 results differ\n"
    call Basic.Print(keep base, item, admin)

    call Vulkan.Close(_, base, item, admin, keep peta)
    goto Stop↓
    ->NoVulkan
    ->Failed
    prepare $pBase: "Error\n"
    call Basic.Print(keep base, item, admin)
    ->Stop
}
```

## Pitfall

On a computer without Vulkan the program does not start at all (the loader says "cannot open shared object file"); with the library but without a driver `Init` fails with 1000. The buffers must hold at least 4 bytes per number: this is not checked, a buffer that is too small is overwritten.
`Close` only frees the instance; call `Alloc` for all buffers before `Mix` and keep the handles packed in `peta` (the Vulkan calls keep it; every other register, xmm included, is changed by the driver). The name from `DeviceInfo` is valid only until the next `DeviceInfo`: print it at once.



==================== Web ====================
Web

# Web

**A tiny web server: listen on a port, wait for a visitor, answer with a page (only Linux, no libc, builds on Sys).**

## Include

```
import <Basic.ibyt>
import <Sys.ibyt>
import <String.ibyt>
import <Web.ibyt>
```

Call: `call Web.Method(...)` (register lists and effects are given at the methods below). Web needs `Sys`, `String` and `Basic` (import them yourself, modules do not import each other).

## Overview

```text
Purpose:    Makes a computer an HTTP server in a few lines: Listen, Accept, Reply.
Flow:       Listen opens the port on all network cards. Accept waits until one visitor has sent his whole request (method, path, header and the
            body of a POST). Reply sends the answer (status, type, page) and closes the connection ("Connection: close").
Visitors:   Up to 1023 visitors can be connected at the same time (poll): a slow or silent one does not hold up the others.
            A visitor that stays silent is dropped after 3 seconds. The answers are sent one after the other.
Data:       webPub64.Method     1 GET, 2 POST, 3 HEAD, 0 other
            webPub64.PathPtr    the path of the request, e.g. "/" (0 terminated)
            webPub64.TypePtr    content type for the next Reply (0 = text/html; charset=utf-8); is reset after every Reply
            webPub64.ExtraPtr   extra header lines for the next Reply (each line ends with CR LF, 0 = none; Set-Cookie, Location ...); is reset after every Reply
            webPub64.BodyPtr, BodyLen   the content of a POST (0 terminated)
            webPub64.FieldLen   length of the last FormGet result;  Web.Field[640] = the value found by FormGet
            webPub64.ReqPtr, ReqLen     the header of the request;  ValuePtr, ValueLen = the result of HeaderGet
            webPub64.BindLocal  set to 1 before Listen: only this computer (127.0.0.1) can reach the server, for example behind a TLS proxy (https)
Limits:     Only HTTP (no HTTPS), only IPv4. The whole request has to fit into 8 KB; a POST body of more than about 4 KB is refused (the visitor is dropped).
            Ports below 1024 need root rights (80 is the usual port, 8080 works for everybody).
Safety:     Reply sets "X-Content-Type-Options: nosniff". The program decides what it hands out: check paths (for example refuse ".."
            and "\\") before it opens a file for a visitor.
Status:     200, 303, 400, 401, 404, 405 and 429 get their text, any other number is sent as 500.
```

## Methods

### `Web.Listen(base, work, index, counter, slot, value, item)`

*method*  ·  prepare `$value@Port`

```text
Listen: opens the port in $value for visitors. Carry = 1: ok. Carry = 0: the port could not be opened (taken, or no right for a port below 1024).
Set webPub64.BindLocal: 1 before the call to listen only on 127.0.0.1.
```

### `Web.Accept(base, temp, work, index, counter, slot, value, unit, item, admin)`

*method*

```text
Accept: waits up to one second for visitors and collects what they send. Carry = 1: one visitor has sent his whole request,
webPub64.Method, PathPtr (and for a POST BodyPtr, BodyLen) are set; answer him with Reply before the next Accept.
Carry = 0: nothing usable came yet, simply call Accept again. Silent visitors are dropped in the meantime.
```

### `Web.Reply(base, temp, work, counter, slot, value, unit, item, admin)`

*method*  ·  prepare `$base@Page, $value@Length, $work@Status`

```text
Reply: answers the visitor of the last Accept and closes the connection. $base = pointer to the page, $value = its length in bytes,
$work = status (200, 404, 405 ...). For HEAD only the header is sent. TypePtr and ExtraPtr are cleared afterwards.
```

### `Web.FormGet(_, keep base, focus counter, item, admin)`

*asm method*  ·  prepare `$base@Name`

```text
FormGet: finds a field of a submitted form (the content of a POST: name1=value1&name2=value2) and decodes it (+ = blank, %41 = A).
$base = pointer to the name of the field (0 terminated). Carry = 1: the value stands in Web.Field (0 terminated), webPub64.FieldLen = its length.
Control characters in the value become blanks, values longer than 600 bytes are cut. Carry = 0: no such field.
```

### `Web.HeaderGet(_, keep base, item, admin)`

*asm method*  ·  prepare `$base@Name`

```text
HeaderGet: finds a line of the request header, for example the cookie. $base = pointer to the name of the line in lower case with colon
("cookie:"), 0 terminated. Carry = 1: webPub64.ValuePtr = start of the text behind the name (blanks skipped), ValueLen = its length
(up to the end of the line). Carry = 0: the header has no such line. Use it with Auth.Check for the cookie.
```

## Example

```
ibyt_regcheck
import <Basic.ibyt>
import <Sys.ibyt>
import <String.ibyt>
import <Web.ibyt>

byte Page[400]                                           // the answer that is built for one visitor

Start{
    prepare $value@Port: 8080
    call Web.Listen(base, work, index, counter, slot, value, item)
    goto_flag not_carry Failed

    ->Next->
        call Web.Accept(base, temp, work, index, counter, slot, value, unit, item, admin)
        goto_flag not_carry Next↑                        // nobody (complete) yet: ask again

        $value@Method: Web.webPub64.Method
        compare ($value = 2) goto_true Posted            // 2 = POST

        prepare $pBase: Page, $pTemp: "<h1>Hello from ibyt</h1>"
        call String.StrCopy(keep base, keep temp, focus counter, item, admin)
        prepare $pBase: Page
        call String.StrLen(admin, keep base, focus counter)
        $value@Length: $counter
        prepare $pBase: Page, $value, $work@Status: 200
        call Web.Reply(base, temp, work, counter, slot, value, unit, item, admin)
        goto Next↑

        ->Posted->                                       // a form sent name=...: answer with the decoded value
        prepare $pBase: "name"
        call Web.FormGet(_, keep base, focus counter, item, admin)
        prepare $pBase: Page, $pTemp: Web.Field
        call String.StrCopy(keep base, keep temp, focus counter, item, admin)
        $value@Length: Web.webPub64.FieldLen
        prepare $pBase: Page, $value, $work@Status: 200
        call Web.Reply(base, temp, work, counter, slot, value, unit, item, admin)
        goto Next↑

    ->Failed
    prepare $pBase: "port could not be opened\n"
    call Basic.Print(keep base, item, admin)
}
```

Tested: `curl localhost:8080/` answers `<h1>Hello from ibyt</h1>`, `curl -d "name=Anna+M%C3%BCller" localhost:8080/form` answers `Anna Müller`.

## Use in a program (a small site with login)

A real site combines Web with Auth: the program loops over Accept, looks at `webPub64.PathPtr` and decides.

```text
Public page:    path "/"                  → Reply with the start page
Login:          POST "/login"             → FormGet "email" and "password" → Auth.Login → carry = 1: Auth.NewSession, Reply 303 with
                                            webPub64.ExtraPtr = "Location: /app\r\nSet-Cookie: sid=<Auth.Token>; HttpOnly\r\n"
Private pages:  path "/app..."            → HeaderGet "cookie:" → Auth.Check(ValuePtr, ValueLen): carry = 0 → Reply 401 or 303 to "/"
Files:          any other path            → refuse ".." and "\\", read the file, set webPub64.TypePtr by its ending, Reply
```

The complete program (with administration, search and files) is `drafts/ibytweb04/Main.ibyt`. For https put a TLS proxy in front and set `webPub64.BindLocal: 1`, so that only the proxy reaches the server.

## Pitfall

Answer every visitor that `Accept` delivered with `Reply` before you call `Accept` again: the socket belongs to `Reply`, and a forgotten answer leaves the visitor waiting until his own time-out. The page must stay valid until `Reply` has returned (build it in a buffer that is not reused in between). Do not put user input into `webPub64.ExtraPtr` without removing CR and LF, otherwise a visitor can add his own header lines.



==================== World ====================
World

# World

**A large tile map for BareMetal games: the camera follows a point, only the visible section is drawn, obstacles can be queried (graphics only; ibyt_bare and ibyt_app).**

## Include

```
import <BasicBare.ibyt>
import <Keyboard.ibyt>
import <Bios.ibyt>
import <Paging.ibyt>
import <Vbe.ibyt>
import <Gfx.ibyt>
import <Clock.ibyt>
import <Game.ibyt>
import <World.ibyt>
```

Call: `call World.Method(...)` (register lists and `prepare` are given at the methods below). `Game.Sheet` must be the tile sheet of the map.

## Overview

```text
Purpose:    A level that is larger than the screen: a labyrinth, a village, a dungeon. World keeps the map, moves a camera over it and draws only what is on the screen.
Map:        1 byte per field. 0 = free, n = obstacle with tile n-1 of the tile sheet (Game.Sheet). 255 is what Value returns outside of the map.
            The map is a byte array of the program: Map[row * columns + column].
Coordinates: World coordinates are pixels (0/0 = top left corner of the map). A field is TileSize x TileSize pixels (Setup does not change it).
Camera:     Camera takes a world point that should lie in the middle of the screen. At the edge of the map the camera stops, so that nothing outside the map shows.
            A map that is smaller than the screen lies in the middle (GetX and GetY are negative then).
Drawing:    Draw fills the screen with the ground color, puts the ground decoration (Decor) on about every (mask+1)-th free field, then draws the obstacles of the visible section
            from the tile sheet into the frame buffer. The screen is not shown until Game.Frame (or Game.Tick).
Queries:    Value, Solid, Free and Visible work with world pixels, so a sprite can ask "may I step here?" without calculating fields.
Tested:     QEMU (BIOS, VESA 1024 x 768): a map of 100 x 60 fields (1600 x 960 pixels) scrolls with the arrow keys; the player stops in front of an obstacle. Not yet on real hardware.
```

## Methods

### `World.Setup(_, base, temp, work, index, counter, slot, value, unit)`

*asm method*  ·  prepare `$base@Map, $work@Cols, $temp@Rows`

```text
Setup: $base = map, $work = columns, $temp = rows.
```

### `World.TileSize(_, base, temp, work, index, counter, slot, value, unit)`

*method*  ·  prepare `$base@Pixels`

```text
TileSize: $base = edge length of a field in pixels.
```

### `World.Ground(_, base, temp, work, index, counter, slot, value, unit)`

*method*  ·  prepare `$base@Rgb`

```text
Ground: $base = ground color 0xRRGGBB.
```

### `World.Decor(_, base, temp, work, index, counter, slot, value, unit)`

*method*  ·  prepare `$base@Tile, $work@Mask`

```text
Decor: $base = tile for ground decoration (-1 = none), $work = mask (1, 3, 7, 15 ...): the smaller, the more decoration.
```

### `World.Camera(_, base, temp, work, index, counter, slot, value, unit)`

*method*  ·  prepare `$base@X, $work@Y`

```text
Camera: $base = x, $work = y (world point that should lie in the middle of the screen). At the edge of the map the camera stops.
```

### `World.GetX(_, base, temp, work, index, focus counter, slot, value, unit)`

*method*

```text
GetX / GetY: → $counter = top left corner of the screen in world pixels (negative if the map is smaller than the screen).
```

### `World.GetY(_, base, temp, work, index, focus counter, slot, value, unit)`

*method*

```text
GetY: → $counter = top of the screen in world pixels (like GetX; negative if the map is smaller than the screen).
```

### `World.Value(_, base, temp, work, index, focus counter, slot, value, unit)`

*method*  ·  prepare `$base@X, $work@Y`

```text
Value: $base = x, $work = y (world pixels) → $counter = map value, 255 outside the map.
```

### `World.Solid(_, base, temp, work, index, focus counter, slot, value, unit)`

*method*  ·  prepare `$base@X, $work@Y`

```text
Solid: $base = x, $work = y (world pixels) → $counter = 1 if something is there (or outside the map).
```

### `World.Free(_, base, temp, work, index, focus counter, slot, value, unit)`

*method*  ·  prepare `$base@X, $work@Y, $temp@Half`

```text
Free: $base = x, $work = y (middle), $temp = half edge length → $counter = 1 if all four corners of the square are free.
```

### `World.Visible(_, base, temp, work, index, counter, slot, value, unit)`

*method*  ·  prepare `$base@X, $work@Y, $temp@Margin`

```text
Visible: $base = x, $work = y (world pixels), $temp = margin in pixels → $counter = 1 if the point (extended by the margin) is on the screen.
```

### `World.Draw(base, temp, work, index, counter, slot, value, unit, item, admin)`

*method*

```text
Draw: draws ground, ground decoration and obstacles of the visible section. Game.Sheet must be the tile sheet.
```

## Example

A map of 100 x 60 fields with a wall at the edge and a pillar in every tenth field; the arrow keys move the point that the camera follows, Esc ends. Compiled and run in QEMU: grey pillars every 160 pixels on a green ground move with the arrow keys.

```
ibyt_bare
import <BasicBare.ibyt>
import <Keyboard.ibyt>
import <Bios.ibyt>
import <Paging.ibyt>
import <Vbe.ibyt>
import <Gfx.ibyt>
import <Clock.ibyt>
import <Game.ibyt>
import <World.ibyt>

define COLS: 100
define ROWS: 60

int32 Pic[256]                                     // tile sheet 16 x 16: one tile (wall)
byte Map[6000]                                     // map 100 x 60, 0 = free, 1 = wall

Start{
    $temp@Space: 0x800000
    prepare $temp@Space
    call Gfx.OpenBest(base, temp, work, counter, value, unit, item, admin)
    goto_flag not_carry NoMode
    $base@Buffer: 0x2000000
    prepare $base@Buffer
    call Game.Init(keep base)

    // tile 0 = grey
    $index: 0
    ->FillPic
        $value: 0x707070
        Pic[$index]: $value
        $index++
        compare ($index < 256) goto_true FillPic↑

    // map: wall at the edge and a pillar in every tenth field
    $index: 0
    ->FillMap
        $base: $index
        $base /: COLS                                // row
        $work: $index
        $temp: $base
        $temp *: COLS
        $work -: $temp                               // column
        $value: 0
        compare ($base = 0) goto_true Wall
        compare ($base = 59) goto_true Wall
        compare ($work = 0) goto_true Wall
        compare ($work = 99) goto_true Wall
        $base %: 10
        $work %: 10
        compare ($base != 5) goto_true Set
        compare ($work != 5) goto_true Set
        ->Wall
        $value: 1
        ->Set
        Map[$index]: $value
        $index++
        compare ($index < 6000) goto_true FillMap↑

    $pBase@Image: Pic                                // report the tile sheet (16 x 16) ...
    $work@SheetWidth: 16
    $temp@TileWidth: 16
    $value@TileHeight: 16
    prepare $base@Image, $work@SheetWidth, $temp@TileWidth, $value@TileHeight
    call Game.Sheet(keep base, keep work, keep temp, keep value)

    $pBase@Map: Map                                  // ... and the world
    $work@Cols: COLS
    $temp@Rows: ROWS
    prepare $base@Map, $work@Cols, $temp@Rows
    call World.Setup(=)
    $base@Pixels: 16
    prepare $base@Pixels
    call World.TileSize(=)
    $base@Rgb: 0x204020                              // ground, dark green
    prepare $base@Rgb
    call World.Ground(=)

    $base: 800                                       // the point the camera follows (middle of the map)
    $xmm2: $base
    $base: 480
    $xmm3: $base

    ->Loop
        call Game.Poll(focus base, focus counter)
        $index: $base                                // the keys
        $base &: GK_ESC
        compare ($base != 0) goto_true End

        $work: $xmm2                                 // arrows move the point
        $temp: $xmm3
        $base: $index
        $base &: GK_LEFT
        compare ($base = 0) goto_true NotLeft
        $work -: 8
        ->NotLeft
        $base: $index
        $base &: GK_RIGHT
        compare ($base = 0) goto_true NotRight
        $work +: 8
        ->NotRight
        $base: $index
        $base &: GK_UP
        compare ($base = 0) goto_true NotUp
        $temp -: 8
        ->NotUp
        $base: $index
        $base &: GK_DOWN
        compare ($base = 0) goto_true NotDown
        $temp +: 8
        ->NotDown
        $xmm2: $work
        $xmm3: $temp

        $base@X: $work                               // camera follows, then draw the world
        $work@Y: $temp
        prepare $base@X, $work@Y
        call World.Camera(=)
        call World.Draw(=)

        $base@Fps: 60
        prepare $base@Fps
        call Game.Frame(keep base)
        goto Loop↑

    ->End
        call Gfx.Close(_)
        exit

    ->NoMode
        $pBase@Text: "no graphics mode\n"
        prepare $base@Text
        call BasicBare.Print(keep base, item)
}
```

## Use in a program (a player in a maze)

A game moves its player only where the square of the player is free: `World.Free` asks the four corners at the place where the player wants to step. The camera follows the player, `GetX` and `GetY` give the top left corner of the screen, so the player is drawn at (position - corner). Compiled and run in QEMU: the yellow player stays in the middle of the screen while the pillars move past, and it stops in front of a pillar (14 presses of the right arrow).

```
ibyt_bare
import <BasicBare.ibyt>
import <Keyboard.ibyt>
import <Bios.ibyt>
import <Paging.ibyt>
import <Vbe.ibyt>
import <Gfx.ibyt>
import <Clock.ibyt>
import <Game.ibyt>
import <World.ibyt>

define COLS: 100
define ROWS: 60

int32 Pic[256]                                     // tile sheet 16 x 16: one tile (wall)
byte Map[6000]                                     // map 100 x 60, 0 = free, 1 = wall

Start{
    $temp@Space: 0x800000
    prepare $temp@Space
    call Gfx.OpenBest(base, temp, work, counter, value, unit, item, admin)
    goto_flag not_carry NoMode
    $base@Buffer: 0x2000000
    prepare $base@Buffer
    call Game.Init(keep base)

    // tile 0 = grey
    $index: 0
    ->FillPic
        $value: 0x707070
        Pic[$index]: $value
        $index++
        compare ($index < 256) goto_true FillPic↑

    // map: wall at the edge and a pillar in every tenth field
    $index: 0
    ->FillMap
        $base: $index
        $base /: COLS                                // row
        $work: $index
        $temp: $base
        $temp *: COLS
        $work -: $temp                               // column
        $value: 0
        compare ($base = 0) goto_true Wall
        compare ($base = 59) goto_true Wall
        compare ($work = 0) goto_true Wall
        compare ($work = 99) goto_true Wall
        $base %: 10
        $work %: 10
        compare ($base != 5) goto_true Set
        compare ($work != 5) goto_true Set
        ->Wall
        $value: 1
        ->Set
        Map[$index]: $value
        $index++
        compare ($index < 6000) goto_true FillMap↑

    $pBase@Image: Pic                                // report the tile sheet (16 x 16) ...
    $work@SheetWidth: 16
    $temp@TileWidth: 16
    $value@TileHeight: 16
    prepare $base@Image, $work@SheetWidth, $temp@TileWidth, $value@TileHeight
    call Game.Sheet(keep base, keep work, keep temp, keep value)

    $pBase@Map: Map                                  // ... and the world
    $work@Cols: COLS
    $temp@Rows: ROWS
    prepare $base@Map, $work@Cols, $temp@Rows
    call World.Setup(=)
    $base@Pixels: 16
    prepare $base@Pixels
    call World.TileSize(=)
    $base@Rgb: 0x204020                              // ground, dark green
    prepare $base@Rgb
    call World.Ground(=)

    $base: 808                                       // the player (the camera follows it)
    $xmm2: $base
    $base: 568
    $xmm3: $base

    ->Loop
        call Game.Poll(focus base, focus counter)
        $index: $base                                // the keys: they stay here, World.Free keeps index
        $base &: GK_ESC
        compare ($base != 0) goto_true End

        // the player (xmm2, xmm3) steps only where the square of 12 x 12 pixels stays free
        $base: $index
        $base &: GK_LEFT
        compare ($base = 0) goto_true NotLeft
        $base@X: $xmm2
        $work@Y: $xmm3
        $base -: 8
        $temp@Half: 6
        prepare $base@X, $work@Y, $temp@Half
        call World.Free(=)
        compare ($counter = 0) goto_true NotLeft     // a wall: stay
        $base: $xmm2
        $base -: 8
        $xmm2: $base
        ->NotLeft
        $base: $index
        $base &: GK_RIGHT
        compare ($base = 0) goto_true NotRight
        $base@X: $xmm2
        $work@Y: $xmm3
        $base +: 8
        $temp@Half: 6
        prepare $base@X, $work@Y, $temp@Half
        call World.Free(=)
        compare ($counter = 0) goto_true NotRight     // a wall: stay
        $base: $xmm2
        $base +: 8
        $xmm2: $base
        ->NotRight
        $base: $index
        $base &: GK_UP
        compare ($base = 0) goto_true NotUp
        $base@X: $xmm2
        $work@Y: $xmm3
        $work -: 8
        $temp@Half: 6
        prepare $base@X, $work@Y, $temp@Half
        call World.Free(=)
        compare ($counter = 0) goto_true NotUp     // a wall: stay
        $work: $xmm3
        $work -: 8
        $xmm3: $work
        ->NotUp
        $base: $index
        $base &: GK_DOWN
        compare ($base = 0) goto_true NotDown
        $base@X: $xmm2
        $work@Y: $xmm3
        $work +: 8
        $temp@Half: 6
        prepare $base@X, $work@Y, $temp@Half
        call World.Free(=)
        compare ($counter = 0) goto_true NotDown     // a wall: stay
        $work: $xmm3
        $work +: 8
        $xmm3: $work
        ->NotDown

        $base@X: $xmm2                               // camera follows, then draw the world
        $work@Y: $xmm3
        prepare $base@X, $work@Y
        call World.Camera(=)
        call World.Draw(=)

        $base@Rgb: 0xFFD000
        prepare $base@Rgb
        call Gfx.Color(keep counter)
        call World.GetX(=)                           // top left corner of the screen in world pixels
        $base: $xmm2
        $base -: $counter
        $base -: 6
        $peta: $base                                 // player on the screen: x (no call below changes peta)
        call World.GetY(=)
        $unit: $xmm3
        $unit -: $counter
        $unit -: 6                                   // y
        $base@X: $peta
        $work@Y: $unit
        $temp@Width: 12
        $value@Height: 12
        prepare $base@X, $work@Y, $temp@Width, $value@Height
        call Gfx.Fill(keep base, keep work, keep temp, keep value, keep unit, keep counter, item, admin)

        $base@Fps: 60
        prepare $base@Fps
        call Game.Frame(keep base)
        goto Loop↑

    ->End
        call Gfx.Close(_)
        exit

    ->NoMode
        $pBase@Text: "no graphics mode\n"
        prepare $base@Text
        call BasicBare.Print(keep base, item)
}
```

## Pitfall

The map and the sheet are the program's own memory: they must not move or end while World draws. `Game.Sheet` must be called before the first `Draw`, otherwise nothing is drawn from the sheet. `TileSize` has to match the tiles of the sheet.
`Solid` and `Free` treat everything outside the map as an obstacle, so a level needs a border only for the picture, not for the collision. `Draw` and most other calls change nearly all registers: park values in `peta` (no call here changes it) or in xmm registers (`$xmm2: $base` and back, as the player position above), not in RAM.
`GetX`, `GetY`, `Free` and the other queries also change registers (see the lists): put the result into a field right after the call.

