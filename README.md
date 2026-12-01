# Computer Organization Labs

Assembly and Verilog experiment files for a computer organization course.

## Explore the hardware

| Start here | What to look for |
| --- | --- |
| [Floating-point unit](./%E5%AE%9E%E9%AA%8C2/fpu.v) | Read the Verilog implementation alongside the assembly experiments. |
| [Instruction cache](./%E5%AE%9E%E9%AA%8C3/ICache.v) | Trace the instruction cache interface and control logic. |
| [AXI master](./%E5%AE%9E%E9%AA%8C4/axi_master.v) | Inspect how the master drives the bus interface. |

## Experiments

| Directory | Contents |
| --- | --- |
| `实验1` | RISC-V floating-point addition assembly, preprocessed C, generated assembly, and disassembly listings |
| `实验2` | Floating-point unit implementation (`fpu.v`) |
| `实验3` | Instruction cache (`ICache.v`) and linear-feedback shift register (`lfsr.v`) |
| `实验4` | AXI master interface (`axi_master.v`) |

The original directory names and source file bytes are preserved. The Verilog files use GBK encoding for Chinese comments; select GBK in your editor if the comments appear garbled.

## Usage

- Use a compatible RISC-V assembler or RARS for the assembly experiment. The local RARS JAR is excluded from this repository; obtain the tool separately.
- Add the Verilog modules to the corresponding simulation or FPGA project.
- These are experiment files rather than complete standalone projects. For example, `ICache.v` references `defines.vh`, which is absent from this directory. Testbenches and project configuration files are also absent.
- The original RARS setup notes are available in `使用说明.txt`.

## Upload scope

Only reviewed source files, text listings, setup notes, and this repository's documentation are tracked. Word and PDF reports, submission archives containing reports, compiled objects, and bundled binary tools remain local.

The `.gitignore` file uses an explicit allowlist. Review any new file for personal information before adding it to that list.
