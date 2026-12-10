# SCARI acoustic data acquisition system

SCARI is a low-power acoustic data acquisition system which samples a delta-sigma ADC and records continuously to nonvolatile SDMMC storage. The data is recorded as s16le PCM .wav files, with measures taken to minimize power consumption and maximize card lifetime. Secondary functionality allows computation of band level statistics and spectrograms in real time, which are emitted in compact representations via UART, and transmission of raw samples via USB to a host processor for soft-realtime processing.

The scope of this document is interface and usage details of interest to an end user or integrator, which are common across different hardware implementations of SCARI except where noted. Details of interest only to firmware maintainers shall be documented elsewhere.

## Acoustic data

The resolution of samples emitted by the ADC is 24 bits (although the linear SNR of the components upstream implies slightly fewer effective bits). In order to reduce power consumption and improve lifetime of the nonvolatile storage, these samples are dithered by adding a triangular PDF dither function, prior to truncation to 16 bits of precision. This is a well-established audio technique that whitens the quantization noise, allowing subsequent FFT based processing to recover the extra few bits of resolution, and see tones that would otherwise be below the quantization noise floor.

By default, the most significant 16 of the 24 bits are kept by the dithering and truncation, preserving the full-scale range of the ADC, but a "preshift gain" knob can be used to move the kept 16 bits of dynamic range down by one or several bits, giving 6 dB of additional gain per bit, at the expense of increased risk of clipping.

### Data logged by DAQ microcontroller

The SCARI DAQ performs low-power writes to an attached SD card when commanded. The data is recorded to `.wav` files, with header padding to preserve alignment of the recorded data with the card's erase cycle size, minimizing power consumption and maximizing card lifetime. Secondary functionality allows computation of spectrograms in real time, which are sent in a compact representation via UART, and transmission of raw sample values in near real time via USB to a Linux SBC.

#### Layout

For each logging session, the DAQ firmware will create a numbered directory, and then write timestamped files within it. Each file except the last one within a session will be the maximum size (4 GB, minus one cluster size) allowed by the .wav file format. There will be no gaps between the files as long as the firmware is able to close the last file, create the next file, and write its .wav header within the available time (a function of sample rate, SD card quality, and condition of the filesystem).

#### Fault handling

The file currently being written has a `.tmp` extension, rather than a `.wav` extension, and is always the maximum permissible size (approximately 4 GB). When closing the file, it is renamed to have a `.wav` extension, and the most up-to-date notion of its absolute start time is used to generate the filename. If it is the final file in the logging session, it is truncated to its filled amount.

If, upon powerup, the firmware notices that the most recent directory still contains a file with a `.tmp` extension, then its actual filled state is estimated from the `.wav` header, and it is truncated to that size and renamed. Since the `.wav` header is only updated once every few seconds, this will typically result in a loss of the last few seconds of recorded data upon powerup, after an abrupt poweroff.

The set of numbered directories increments from `000000` to `999999` and, unless data has been deleted from the card, it will then fail to continue to log data, although the firmware will continue to perform other processing and passthrough tasks. On newer versions, the firmware will have previously reserved space in a 4 GB file called `.last`, and once regular files or directories cannot be created, this file will be used repeatedly.

#### Data access while deployed

On older implementations, the data stored on the acoustic DAQ microSD card cannot be retrieved by the Linux SBC. Recovery of data recorded to the microSD card on the acoustic DAQ is only possible by removal of the SD card.

On newer versions, a replay mechanism is available whereby a continuously recording DAQ, paired with a periodically booted Linux SBC attached via USB, will allow all data recorded since the previous boot to be replayed from the DAQ microSD card at faster than real time, seamlessly transitioning to normal real time speed once it is caught up, without interrupting recording of new data. The speed of this faster-than-real-time replay is limited by the 12 Mbit USB link - lower sample rates will therefore require that the Linux SBC be booted for proportionally less time to receive all the recorded data over some interval. The `.last` file documented above is used upon card space exhaustion to continue providing this functionality indefinitely.

File-based access to snippets of past recorded data is also possible via the [TFTP](https://www.rfc-editor.org/info/rfc1350/) protocol, over either the USB CDC Ethernet or PPP UART interfaces, including while still recording.

## Interface

### LED

An LED will blink once every four seconds as a sign of life. This may be routed to an external higher-power strobe.

### Piezo

On newer SCARI revisions, a piezo buzzer will give audible feedback of successful powerup, commanded state changes, and error conditions.

### UART Commands

The DAQ firmware listens for line-oriented commands on the UART, at a nominal initial baud rate of 115200, 8N1, 3.3V signalling level. The firmware shall react identically to lines of input terminated with `\n` or `\r\n`. All received lines are echoed with a preceding `% ` sequence.

- `start`: Commence logging of incoming ADC data to gapless .wav files to nonvolatile storage

- `stop`: Request that logging of ADC data to .wav files be stopped, at the next cluster boundary, which may be several seconds depending on card cluster size and sample rate.

- `status`: Print whether rtc is set, whether recording is enabled, and whether USB is enabled

- `fs [value]`: Change from default sample rate to the closest allowable value to a desired rate. Has no effect if any task has already requested that the ADC be on.

- `pgram on`, `pgram off`: Enable or disable the generation of NMEA-like `$PGRAM` messages which will be sent via the UART. These messages encode pixel data which can be rendered into a near-real-time scrolling spectrogram by downstream utilities, or plotted as line plots of band power versus time. See later section for more details.

- `pspl on`, `pspl off`: Enable or disable `$PSPL` generation. These are similar to `$PGRAM` messages but encode ANSI decidecade bands according to a standard definition.

- `dsp on`, `dsp off`: On older firmware versions, the above options merely toggle whether generation of those message types will be enabled next time the DSP task is started, which must be done explicitly. On newer versions these commands do nothing, and the above commands enable or disable the respective message types immediately.

- `time`, `gpzda`: Generate and send a human-readable or NMEA `$GPZDA` string, respectively, representing the current RTC clock value.

- `$GPZDA,...`, `$GPRMC,...`: The code will parse a properly checksummed NMEA `$GPZDA` or `$GPRMC` string and use it to set the RTC.

- `flash`: Reset into the UF2 bootloader, and stay there until a firmware update is performed or a physical reset occurs.

- `usb on`, `usb off`: Enable or disable the USB port

- `reset`: Immediately perform a soft reset, without cleanly stopping any existing tasks

- `$PCFG,[sample rate],[comma separated feature flags]*XX`: Set the desired sample rate, and provide a comma separated list of zero or more of `rec`, `usb`, `spl`, and `gram`, provided by a NMEA checksum of the whole line. This allows for validated single-line configuration of everything SCARI is supposed to be doing.

#### The `$PCFG` mechanism

The `$PCFG` mechanism summarized above allows for single-line configuration of what the DAQ should be doing. The following properties apply:

- The DAQ will not act upon a `$PCFG` which does not pass its checksum, instead printing an error message. As a convenience to human operators, it will print an error messages that includes the expected checksum in the error message. This checksum is not required when sending the `$PCFG` as a newline-terminated UDP packet.

- The DAQ will echo the entire `$PCFG` line as-is, with no additional prefix or suffix, after validating the checksum and acting upon it. The sending end can use the presence or absence of this echo, with valid checksum, after some reasonable timeout, to validate that the DAQ has successfully received and acted upon the string.

- Subsequent duplicate `$PCFG` strings which do not need to result in any state change will be echoed by the DAQ but are otherwise consequence-free.

- If a state change is required, the DAQ will attempt to make only that change, without interrupting any other tasks. For example, if `,usb` is absent in the incoming `$PCFG`, and was present in a preceding one, then the USB task and peripheral will be stopped, without interrupting recording or other tasks that were and still are desired. However, if the requested sample rate changes, all tasks which use the data stream from the DAQ must necessarily be stopped and restarted.

- The DAQ will form and send a `$PCFG` of its own upon initial startup and when requested to do so, and the exact contents of this DAQ-originated `$PCFG` may differ from what it would echo when acknowledging an incoming `$PCFG` line. The recommended way to differentiate these is to include a sentinel field in the externally originating `$PCFG`, and check for its presence and absence in `$PCFG` lines received from the DAQ.

### `config.txt`

Optionally, if a file called `config.txt` is present on the SDMMC filesystem at boot, it can be parsed and interpreted identically to the `...` portion of the `$PCFG,...*XX` UART configuration string - that is, the sample rate and feature flags, without the `$PCFG,` prefix or `*XX` checksum. Please note that the firmware does NOT overwrite this file when the commanded configuration is changed via UART.

Note that this feature is not enabled by default on most builds, as it suffers an inherent race condition: it takes the firmware some time to load the card and load the configuration if present - or decide that the card is not present and time out - and in automated systems which are expecting to receive configuration via the UART shortly after boot, the order these will finish is unpredicable. An experimental persistent configuration option is being prototyped which will use the microcontroller's internal nonvolatile storage, and not suffer this race condition.

## Emitted messages

### `$PGRAM`

A compressed representation of spectrogram data suitable for low-bandwidth exfiltration.

    $PGRAM,[dt],[df],[bands_per_octave],[base64]*XX

These messages encode pixel values, or equivalently, power per band, in a format that can be rendered into a near-real-time scrolling spectrogram by downstream utilities, or plotted as line plots of band power versus time. The exact format of these messages is in flux, but they will be individually small enough to fit in an SBD message. These messages, with different settings for resolution and rate, support many of the desired use cases, ranging from scrolling realtime spectrograms to long-period band power averages. These messages end with a valid NMEA checksum, which need not be forwarded to shore.

The set of frequency bins is logarithmically spaced, switching to linear spacing below a limit determined uniquely by the values of `df` and `bands_per_octave`. Specifically, the first of the log-spaced output bins would be the Nth linearly spaced frequency bin from DC, counting from zero, where `N = ceil(bands_per_octave / log(2))`. By convention, the lowest two linear frequency bins (the DC bin and the one adjacent to it) are omitted, as they are dominanted by whatever residual DC component is present, such that there are `N - 2` linearly-spaced bins in each message, and the first of the log-spaced bins is centered at a frequency of `N * df`. Python functions are available which map back and forth between frequency and bin index, given `df` and `bands_per_octave`.

The `bands_per_octave` parameter is configurable at runtime. The practical range of values of interest is from 3 to 162, the latter being the largest value that results in a `$PGRAM` shorter than 1024 bytes, including its terminating newlines.

The value of `df` depends on the ADC sample rate and the FFT length. At the time of this writing, the FFT length is not configurable, as most use cases would prefer a value at least as large as the available SRAM permits.

The log-frequency bins are populated with weighted averages over a sliding window of the original linear Hann-windowed FFT bins, with width and normalization calculated such that properties of interest are continuous across the lin-log boundary. The frequency of a high-SNR tone in either region can be correctly inferred to sub-bin precision, and renormalizing the spectrogram to show noise spectral density in power per Hz works as expected.

The levels within each band are quantized to (by default) 0.75 dB increments and encoded with the half-open interval from 0 to 256 representing the half-open interval from -192 to 0 dB relative to full scale at the ADC. That is, a full-scale sine wave should result in a level of -3.01 dB, and be encoded with a bin value of 252. This range is sufficient to encode the quietest and loudest expected levels assuming the analog stage supports 22 effective bits, followed by a reasonable-length FFT.

As an example, given a sample rate of 31250 sps, an onboard fft length of 4096, and emitting 48 bands per octave: there would be 68 linearly-spaced bins with centers spanning from 15.4 to 526.4 Hz inclusive, followed by 234 log-spaced bins with centers from 534 to 15446 Hz inclusive. The lowest frequency captured by the lowest bin would be about 15.3 Hz. The total number of pixel-encoding bytes would be 302.

The independent parameter `dt`, assuming it is longer than `0.5 / df`, indicates how many FFT frames were incoherently averaged together to produce each output message. This value can be dialed from milliseconds to hours as desired.

### `$PSPL`

A compressed representation of sound pressure level (SPL) in ANSI decidecade bands.

    $PSPL,[dt],[first band index],[base64]*XX

These messages encode the RMS sound pressure level (SPL) in decidecade bands. During each integration interval of length `dt` (nominally 1 s), the mean-squared SPL is calculated for each decidecade band, with a weighting that accounts for alignment with the underlying FFT as in [1]. The set of reported decidecade bands will be those which fully fit within the flat portion of the passband, and have sufficient support within the underlying FFT, as noted in [1].

The rms SPLs are each encoded with 12 bits, representing the half-open interval from -192 dB to 0 dB relative to ADC full scale, in 0.046875 dB increments. After extracting the given unsigned 12-bit integer and applying these offset and scaling values, the final conversion to absolute rms SPL levels in dB re uPa² requires adding the level in dB re uPa² of a full-scale signal at the ADC. This offset, or scaling factor if applied in SI units after converting from dB, will be a simple property of the hydrophone and the analog signal path (primarily preamp gain) between it and the ADC.

Conversion of these values from mean-squared SPL in uPa², to SEL in uPa² seconds, may be performed downstream by multiplying the mean-squared SPL by `dt`. Note that these conversions must be applied in SI units prior to final conversion to dB.

[1] ISO 7605:2023 section 1.1.4.3, Calculation of band levels in frequency domain using the DFT

## USB connectivity

The microcontroller presents itself to a USB host as a USB CDC Ethernet or serial device, depending on version. Opening this device with the associated `udp_to_shm` or `cobs_to_shm` utilities, depending on version, will result in a logging and soft-realtime processing capability as documented in those repositories.

Newer versions of SCARI enable the USB port on startup, and (unless commanded otherwise or needed for output) turn it off as soon as the acoustic sampling is started, and turn it back on when/if data flow stops. On older versions, a `usb on` or `$PCFG` containing `,usb` must arrive via the UART before the firmware enables the USB port. On newer versions, these still toggle whether USB remains enabled while data is flowing or not.

When the USB CDC Ethernet mode is enabled, any commands which can be sent to SCARI via UART can also be sent in the form of newline-terminated strings within UDP packets, one per line, to UDP port 22 or 23, the difference being that commands sent to port 22 will result in both "stdout" and "stderr"-like responses (i.e. responses meant for another piece of logic and human eyeballs, respectively), whereas port 23 will result in only the "stdout" responses.

## PPP connectivity

The UART can differentiate between newline-terminated text and PPP packets without requiring a mode switch, and will complete a handshake with a laptop or SBC running `pppd` with appropriate arguments. All functionality available via USB CDC Ethernet is also available, at lower data rates, via the PPP interface.

## Use

Format an SDMMC card using a tool such as the official tool from sdcard.org, which is careful to align the FAT filesystem clusters to the physical erase cycle size of the card. For cards smaller than 64 GB, the formatter tool will choose FAT32 rather than exFAT, which would result in some operations taking prohivitively long. If this is the case, reformat the card using the mechanism built into your operating system.

Push the momentary push button (or reed switch) for > 0.5 seconds until the light blinks, then release it, to begin recording. Push again for > 0.5 seconds to request that recording stop. The recording will not stop until the next erase cycle boundary, which may be several seconds.

### Cards

Overall power consumption when logging is strongly affected by choice of SDMMC card. As of this writing, the best known card by these metrics is the Samsung Evo Plus 256 GB. The 512 GB card from the same product line is one of the worst, while the 1 TB Samsung Evo Select is closer to the 256 GB card in acceptability, so card manufacturer alone is not necessarily a good indicator of resulting performance.

A Sandisk Extreme Plus 128GB did not work, symptom was solid red activity light and 400-600% card overhead factors.

A Sandisk High Endurance 256 GB card worked but used considerably more power than the equivalent Samsung card, and writes of a specific amount of data were observed to take twice as long.

Other known working cards: Sandisk Ultra 64GB Class 10, Sandisk Extreme 1TB (draws significantly more power than the Samsung 1TB card)

Known NOT working cards: Cheap Amazon Kootion 64 GB. The lower quality cards may or may not work if more strict assumptions are satisfied w/r series resistors on the SPI pins, baud rate, power supply decoupling, and whatnot - this will require more testing.

## Version history

Key user-visible changes, feature additions, and important fixes are listed below. Unless otherwise noted, these apply to firmware running on the RP2350 hardware ("SCARI v2").

- Firmware versions 20261207T1729Z (40bca4f570) and newer enable the USB peripheral whenever acoustic data is not flowing, allowing configuration and use without UART access in some scenarios

- Firmware versions 20261117T1658Z (bac234631a) and newer contain a fix for an issue in the USB Ethernet stack that could result in data loss at high data rates.

- Firmware versions 20261029T2353Z (ec9c4ca040) and newer allow the PGRAM bands (bins) per octave to be overridden from the default value of 48 by specifying "bpo" at the UART or in the PCFG mechanism

- Firmware versions 20261002T2219Z (3d08587045) and newer allow any newline-terminated command that can arrive via the UART to also arrive in a UDP packet on port 22 or 23, via either the PPP or USB Ethernet interfaces

- Firmware versions 20260928T2010Z (06a929fa57) and newer allow PPP connectivity via the UART, interleaved with the existing newline-delimited human-readable traffic, and add TFTP server functionality over both this interface and the USB Ethernet interface, in turn allowing file-based access to the SD card while recording

- Firmware versions 20260910T2307Z (cbb79b7a0c) and newer replace COBS over USB CDC serial with UDP over USB CDC Ethernet as the mechanism for sending acoustic data packets to a USB host, necessitating a change from `cobs_to_shm` to `udp_to_shm` on the latter, but otherwise not modifying the expectations of software downstream of the `shm` mechanism

- Firmware versions 20260628T1526Z (85eb368e6c) and newer allow the PGRAM output time resolution ("dt") to be specified via the PCFG mechanism
