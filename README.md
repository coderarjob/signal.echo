<p align="center">
    <img src="/docs/images/logo.png"/>
    <br/>
    <br/>
    <img src="https://github.com/coderarjob/ScopeTester/actions/workflows/utbuild.yaml/badge.svg"/>
    <img src="https://github.com/coderarjob/ScopeTester/actions/workflows/fwbuild.yaml/badge.svg"/>
</p>

## About

This is a hardware project based on Atmega8A microcontroller. This project came about from a
personal need for a demo board to test my new oscilloscope. I plan to create a complete PCB
along with firmware in this repo.

**Caution**: The `master` branch contains changes for the upcoming version and may not always be
stable. If you wish to manufacture, use the latest `release/version_x.x` branch or one of the
[released](https://github.com/coderarjob/signal.echo/releases) versions.

See [LICENCE](./LICENSE) for terms under which this project is released and developed.
## Goals

- [X] Firmware: RS232 sample output (positive)
- [X] Firmware: I2C sample output
- [X] Firmware: Runt pulse (+ve & -ve runt pulses)
- [X] Firmware: Sine wave pattern
- [X] Firmware: Amplitude Modulation wave pattern
- [X] Firmware: Triangle wave pattern
- [X] Firmware: Sawtooth wave pattern
- [X] Firmware: Burst data in two lines
- [X] Firmware: Separate arch independent codes
- [X] Unittests: Add unittests for utils
- [X] Unittests: Add unittests for existing tests
- [X] Manufacturing: Build the PCB board

|     | Test name                                                                                                            | Screenshots                                                                                                                                                                                | Config                                            | Output                                                       |
| --- | -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------- | ------------------------------------------------------------ |
| 1   | Serial RS232 (TTL)<br><br>Tests:<br>1. RS232 decode<br>2. RS232 trigger<br>3. Holdoff                                | ![rs232\|304](docs/images/usart.png)                                                                                                                                                       | 38.4kbps baud, 8 data bits, 1 stop bit, no parity | `DIGI_OUT_1`<br><br>Says `HelloX` where `X` is `A - Z`       |
| 2   | Serial I2C<br><br>Tests:<br>1. I2C decode<br>2. I2C trigger<br>3. Holdoff                                            | ![rs232\|304](docs/images/i2c.png)                                                                                                                                                         | Speed around 300kbps                              | `SCL = DIGI_OUT_0`<br>`SDA = DIGI_OUT_1`<br><br>Says `Hello` |
| 3   | Positive & negative runt pulses<br><br>Tests:<br>1. Runt trigger<br>2. Pulse width trigger                           | ![Runt pulse\|304](docs/images/runt_pulses.png)                                                                                                                                            | Runt pules are < $1\mu$s                          | `ANG_OUT_0`                                                  |
| 4   | Burst pulses (distinct pulses)<br><br>Tests:<br>1. Segmented memory<br>2. Long memory storage                        | ![Burst pulse\|304](docs/images/long_delay_burst_pulses.png)                                                                                                                               | Pulses have 3s apart                              | `DIGI_OUT_0`                                                 |
| 5   | Two burst (time coorolated) pulses<br><br>Tests:<br>1. Pattern trigger<br>2. Holdoff<br>3. Dual sweep/OR/ALT trigger | ![two burst pulse\|304](docs/images/burst_pulses.png)                                                                                                                                      |                                                   | `P1 = DIGI_OUT_0`<br>`P2 = DIGI_OUT_1`                       |
| 6   | Sine wave<br><br>Tests:<br>1. Basic edge trigger<br>2. FTT                                                           | ![Sine wave\|304](docs/images/sine_wave.png)<br><br>![Sine wave\|304](docs/images/sine_wave_freq_dist.png)<br><br>![Sine wave\|304](docs/images/sine_wave_fft.png)                         | Frequency ~ 4 KHz, 5V P2P                         | `ANG_OUT_0`                                                  |
| 7   | Triangle wave<br><br>Tests:<br>1. Basic edge trigger<br>2. FTT                                                       | ![Triangle wave\|304](docs/images/triangle_wave.png)<br><br>![Triangle wave\|304](docs/images/triangle_wave_freq_dist.png)<br><br>![Triangle wave\|304](docs/images/triangle_wave_fft.png) | Frequency ~ 13.4 KHz, 5V P2P                      | `ANG_OUT_0`                                                  |
| 8   | Sawtooth wave<br><br>Tests:<br>1. Basic edge trigger<br>2. FTT                                                       | ![Sawtooth wave\|304](docs/images/sawtooth_wave.png)<br><br>![Sawtooth wave\|304](docs/images/sawtooth_wave_freq_dist.png)<br><br>![Sawtooth wave\|304](docs/images/sawtooth_wave_fft.png) | Frequency ~36 KHz, 5V P2P                         | `ANG_OUT_0`                                                  |
| 9   | Amplitude modulation<br><br>Tests:<br>1. Basic edge trigger<br>2. Holdoff<br>3. FTT                                  | ![Sine wave\|304](docs/images/am_wave.png)<br><br>![Sine wave\|304](docs/images/am_wave_fft.png)                                                                                           |                                                   | `ANG_OUT_0`                                                  |
## Building prerequisites

1. Requires Linux environment for building.
2. GNU Make
3. avr-gcc
4. avr-libc

### Firmware

Build the firmware using the following command. Firmware binary is the `./out/firmware.hex` file.

```bash
BUILD_DIR=out make
```

To program using avrdude we run the following command.

```bash
make program
```

When programming a new microcontroller, we also need to program the required fuse bits. This can be
using the following command

```bash
make program_fuses
```

### Unittests

We can build every unittests and run them using the `run` target.

```bash
BUILD=ut BUILD_DIR=out/ut make run
```

### Tools

Some tools which are used exclusively in this project are/will be put into the `tools` folder. Each
may have different prerequisites and build procedures. For information see `Readme.md` of each
tool.

# Feedback

Open a GitHub issue or drop a email at arjobmukherjee@gmail.com. I would love to hear your
suggestions and feedbacks.
