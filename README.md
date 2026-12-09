# ibyt

ibyt is a small systems programming language between assembler and C. It is built for tight code in bits and bytes, for speed and for a simple syntax. The compiler is written in ibyt itself, has its own assembler and linker (no `nasm`, no `ld`), and rebuilds itself in under a second.

- A Hello World program is **253 bytes**.
- It produces x86-64 programs for **Linux** and **bare-metal boot images** (BIOS and UEFI) that start without an operating system.
- Website: [ibyt.tech](https://ibyt.tech)

## Hello World

```
import <Basic.ibyt>

Start{
    prepare "Hello World\n" call Basic.Print(=)
}
```

## The main ideas

- **Registers with names instead of local variables.** `$base`, `$work`, `$temp`, ... are the CPU registers. You see what the machine does.
- **`prepare` and `call`.** Arguments are put into registers with `prepare`, a method is started with `call`. The register list in brackets, such as `(=)`, is checked and completed by the compiler.
- **Containers for state.** Related values live in a named container (`pacGame.Score`), flags in flag containers.
- **Small and fast.** No runtime, no libc. The result is a static program.

## For AI assistants and for people who learn the language

ibyt is new and not part of any model's training data. Please read the reference before you write code:

- [AI-Reference-Manual.md](https://github.com/AlexanderIbyt/ibyt/AI-Reference-Manual.md): the complete syntax and rules in one file
- [llms.txt](https://github.com/AlexanderIbyt/ibyt/llms.txt): short guide with the important links

## Examples

- [Hello World](https://github.com/AlexanderIbyt/ibyt/examples/hello/Main.ibyt)
- [Terminal Tetris](https://github.com/AlexanderIbyt/ibyt/examples/ibytTetris/Main.ibyt)

## More from the same project

| Repository | What it is |
|---|---|
| [ibytWriter](https://github.com/AlexanderIbyt/ibytWriter) | writes a boot image to a USB stick (Linux) |
| [ibytRescue](https://github.com/AlexanderIbyt/ibytRescue) | data recovery tool |
| [tetris-BareMetal](https://github.com/AlexanderIbyt/tetris-BareMetal) | Tetris as a bare-metal boot image |
| [ibyt-vscode](https://github.com/AlexanderIbyt/ibyt-vscode) | VS Code syntax support for `.ibyt` |

## Status

The compiler and the library are being prepared for publication on this page. Until then, the programs in the repositories above show what ibyt code looks like.

## Licence

MIT. See [LICENSE](LICENSE).
