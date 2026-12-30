# RT1010 iCE40HX1K FPGA programmer

A MicroPython programmer that configures an **Olimex iCE40HX1K-EVB** FPGA from an
**Olimex RT1010-Py** board. The FPGA is configured over a bit-banged SPI link using eight
jumper wires: SPI clock and data, chip select, reset and the CDONE status input.

The bitstream is loaded into the FPGA's volatile configuration memory, not the board's SPI
flash, so it must be sent again after every power cycle or FPGA reset.

Hardware SPI is not used: the iCE40 configuration sequence requires dummy clock pulses
while chip select is **high**, and fine-grained control of chip select and clock timing
that the hardware SPI peripheral does not provide.

The repository also includes `example.bin`, a small FPGA image that lights the LEDs on the
iCE40HX1K-EVB (including the CDONE LED on success), and a standalone PWM LED demo for the
RT1010-Py.

## Requirements

- An **Olimex RT1010-Py** board running MicroPython, connected over USB
- An **Olimex iCE40HX1K-EVB** FPGA board
- 8 jumper wires
- A tool to copy files to the board, such as [`mpremote`](https://docs.micropython.org/en/latest/reference/mpremote.html)
  (`pip install --user mpremote`) or Thonny

To install MicroPython on the RT1010-Py, follow the instructions and download the `.uf2`
firmware from the [MicroPython RT1010-Py page](https://micropython.org/download/OLIMEX_RT1010/).
A new board needs the UF2 bootloader installed first; that page describes this one-time step.
Once the bootloader is installed, double-click RESET and copy the firmware to the drive that
appears.

## Wiring

| RT1010-Py pin | Wire color | iCE40HX1K-EVB pin | PGM1 header pin |
| --- | --- | --- | --- |
| 3.3V | Red | 3.3V | 1 |
| GND | Black | GND | 2 |
| SCL1 (Done) | Orange | CDONE | 5 |
| SDA1 (Reset) | Blue | CRESET | 6 |
| SDO (MOSI) | Yellow | SDI | 7 |
| SDI (MISO) | Green | SDO | 8 |
| SCK | White | SCK (Clock) | 9 |
| CS0 (CSn) | Brown | SS_B (Chip Select) | 10 |

The PGM1 header layout is shown in the block at the bottom left of
[`iCE40HX1K-EVB_Rev_B.pdf`](iCE40HX1K-EVB_Rev_B.pdf). Both boards must share a common
ground.

## Quick start

```bash
git clone https://github.com/fstp/rt1010_fpga_programmer.git
cd rt1010_fpga_programmer

# Copy the programmer and the test bitstream to the board
mpremote cp olimex_programmer.py example.bin :

# Run the programmer on the board
mpremote exec "import olimex_programmer; olimex_programmer.configure()"
```

`configure()` loads `example.bin` from the board's filesystem, resets the FPGA, sends the
bitstream, and checks CDONE. A successful run ends with:

```
SUCCESS: CDONE pin is HIGH.
Sending 49 dummy clock cycles...
FPGA configuration complete. I/O pins are now active.
--- End of configuration ---
```

If CDONE stays low, the script prints an error; check the wiring, the 3.3V supply and that
both boards are powered.

### Using the interactive REPL

Instead of `mpremote exec`, you can connect to the board's MicroPython REPL:

```bash
mpremote repl
```

At the `>>>` prompt on the board, import the script and run it:

```python
import olimex_programmer
olimex_programmer.configure()
```

The script files must already be copied to the board (see the `mpremote cp` command
above). You can also use a serial terminal or Thonny to reach the same REPL. Press
Ctrl-] or Ctrl-X to exit `mpremote repl`.

### Loading your own bitstream

Replace `example.bin` on the board with your own iCE40 bitstream:

```bash
mpremote cp my_design.bin :example.bin
mpremote exec "import olimex_programmer; olimex_programmer.configure()"
```

The file must be a packed iCE40 `.bin` bitstream (an `.asc` source file needs to be packed
with `icepack` first). To use another filename, change the `open("example.bin", ...)` call
in `olimex_programmer.py`.

## How it works

`olimex_programmer.py` implements the iCE40 configuration sequence in software:

1. With chip select low, hold `CRESET` low for 200 µs (the minimum is 200 ns), then release
   it high. Chip select being low at this point puts the FPGA in SPI slave mode.
2. Wait 1200 µs for the FPGA configuration memory to clear.
3. Set chip select high and send 8 dummy clock pulses.
4. Pull chip select low and shift out the bitstream, MSB first, one byte at a time.
5. Pull chip select high and send 100 dummy clock pulses.
6. Check that `CDONE` is high, then send 49 more clocks to enable the FPGA I/O pins.

Each clock pulse is held high for 1 µs and low for 1 µs, so configuration is slow but reliable.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| `mpremote` cannot find the board | Check the USB cable/port, run `mpremote devs`, and close any other program (for example Thonny) holding the serial port. |
| `ERROR: File 'example.bin' not found on the board!` | Copy the bitstream to the board: `mpremote cp example.bin :` |
| `ERROR: Configuration failed. CDONE pin is still LOW.` | Check all eight connections against the PGM1 header pin numbers, common ground and the 3.3V supply; confirm the bitstream is a valid packed iCE40 `.bin` and retry. |

## PWM demo

`pulse_width_modulation.py` is independent of the FPGA programmer. It configures pin `D4`
as a 10 kHz PWM output and sweeps the duty cycle up and down to breathe an LED connected to
that pin:

```bash
mpremote cp pulse_width_modulation.py :
mpremote exec "import pulse_width_modulation; pulse_width_modulation.pulse_width_test()"
```

Stop the loop with Ctrl-C.

## Repository layout

```
olimex_programmer.py       software SPI programmer for the iCE40HX1K
pulse_width_modulation.py  standalone PWM LED demo on D4
example.bin                test FPGA image (lights the iCE40HX1K-EVB LEDs)
iCE40HX1K-EVB_Rev_B.pdf    iCE40HX1K-EVB schematic and pin layout
```

## Links

- [Olimex iCE40HX1K-EVB](https://www.olimex.com/Products/FPGA/iCE40/iCE40HX1K-EVB/open-source-hardware)
- [Olimex RT1010-Py](https://www.olimex.com/Products/MicroPython/RT1010-Py/open-source-hardware)
- [Getting started with the Olimex iCE40HX1K-EVB](https://web.archive.org/web/20260724212733/https://www.cocoacrumbs.com/blog/2023-01-27-getting-started-with-the-olimex-ice40hx1k-evb/) (archived)
- [iCE40HX1K-EVB demo project](https://bitbucket.org/cocoacrumbselectronics/ice40hx1k-evb-demo/src/master/)
- [OLIMEX/iCE40HX1K-EVB repository](https://github.com/OLIMEX/iCE40HX1K-EVB)
- [MicroPython firmware for the RT1010-Py](https://micropython.org/download/OLIMEX_RT1010/)
