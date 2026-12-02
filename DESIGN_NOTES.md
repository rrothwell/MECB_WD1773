# MECB Floppy Disk Controller / RTC Card — Design Notes (rev 0.1, draft)

Target: Minimalist Europe Card Bus (MECB), Motorola bus (MC6809 / HD6309, E = 2–3 MHz), two 3.5" DD drives, WD1773 FDC, DS3231 RTC.
Status: schematic captured and checked by script for connectivity. **Not yet opened in KiCad, built or tested.**

## 1. Research findings that shaped the design

**MECB bus (DigicoolThings, pinout v1.1).** This is a 64-pin DIN 41612 a+c connector. It carries D0–D7, A0–A15 (plus A16–A19 optional), `~IORQ`, `~MREQ`, `~RD`, `~WR`, CLK, `~RESET`, `~INT`, `~NMI`, `~IQ0` and `~M1`. Four pins are free for user use: a13, a15, a19 and c15.
On the 6809/6309 CPU cards the bus control PLD produces these signals:
- `~IORQ` = I/O page decoded by a 74HCT688 on A15–A8, qualified by (E + Q)
- `~RD` = R/W · E, `~WR` = /R/W · E, CLK = E

**The CPU R/W line and MRDY are not on the bus.** This one fact sets the WD1773 timing (section 5).

**WD1773.** It has a built-in digital data separator and write precompensation, and it needs an 8 MHz clock. Its pin 19 (`~RD`) takes raw read data, and there is no RCLK input. Pin 20 is RDY/ENP: it reads as READY during read and step operations, and it is sampled as the precompensation enable while WG is active. The command P bit also controls precompensation on the 1773.
Interface timing: tRE ≥ 200 ns; data valid ≤ 200 ns after RE; tWE ≥ 200 ns; data setup 150 ns before the end of WE; hold 0 ns. The DAL pins drive only one TTL load.

**FDC9216.** This part regenerates SEPD and SEPCLK for the RAW READ and RCLK inputs of the FD179x. **It was dropped**, because the WD1773 has no input it could connect to.

**DS3231.** The RTC is I²C only (address 0x68) and runs from 2.3 to 5.5 V. INT/SQW and 32kHz are open-drain outputs. Pins 5–12 must be grounded. VBAT takes a CR2032.

## 2. Block diagram (logical)

```
MECB bus ──D0-7──► U3 74HCT245 ◄──LD0-7──► U2 WD1773 ──► U6/U7 74LS06 (OC) ──► J2 34-pin floppy
  A0-A1 ─────────────────────────────────► U2          ◄── U8/U9 74HC14 x2  ◄── J2 (+RN1 1k)
  A2-A7, ~IORQ, ~RD, ~WR ──► U1 ATF22V10C ──► CS / R/W / latch / OE strobes
                                           LD ──► U4 74HCT273 control latch ──► drive select, side, motor, DDEN, I2C
                                           LD ◄── U5 74HCT541 status port   ◄── INTRQ, DRQ, SDA, SCL, RTC INT, DSKCHG, INDEX
  ~INT/~NMI/~IQ0 ◄── JP1/JP2 ◄── 74LS06 OC ◄── PLD (INTRQ, DRQ gated by IRQ_EN)
  X1 8 MHz ──► WD1773 CLK            U10 DS3231 ◄── bit-banged I2C (open-collector via 74LS06) + CR2032
```

## 3. I/O map (offsets within the CPU card's I/O page; PLD default base $20)

| Offset | Read | Write |
|---|---|---|
| $20 | WD1773 STATUS | WD1773 COMMAND |
| $21 | TRACK | TRACK |
| $22 | SECTOR | SECTOR |
| $23 | DATA | DATA |
| $24–$27 | Status port (U5) | Control latch (U4) |

On the stock 6809 CPU card the I/O page is set by the DIP switch on the 74HCT688. The Motorola I/O card uses offsets $00–$17, so $20–$27 does not clash with it.

**Control latch U4** (all bits cleared by `~RESET`):

| Bit | Function |
|---|---|
| D0 | Drive select 0 (1 = selected) → J2 pin 10 |
| D1 | Drive select 1 → J2 pin 12 |
| D2 | Side 1 → J2 pin 32 |
| D3 | WD1773 `~DDEN` (0 = MFM / double density, which is the reset default) |
| D4 | Motor on → J2 pin 16 |
| D5 | 1 = pull SCL low |
| D6 | 1 = pull SDA low |
| D7 | IRQ_EN: gates INTRQ and DRQ onto the bus interrupt lines |

**Status port U5:** D0 INTRQ, D1 DRQ, D2 SDA, D3 RTC `~INT`, D4 `~DSKCHG`/`~READY` (pin 34), D5 `~INDEX`, D6 SCL, D7 = 0.

## 4. Jumpers

| Jumper | Setting | Effect |
|---|---|---|
| JP1 | 1-2 / 3-4 / 5-6 / none | INTRQ to `~INT` / `~NMI` / `~IQ0` / polled |
| JP2 | 1-2 / 3-4 / 5-6 / none | DRQ to `~INT` / `~NMI` / `~IQ0` / polled |
| JP3 | 1-2 / 3-4 / 5-6 / 7-8 | Picks which MECB user pin (a13 / a15 / a19 / c15) carries CPU R/W |
| JP4 | fitted | WD1773 R/W comes from CPU R/W (needs JP3 and a wire on the CPU card) |
| JP4 | open | R/W is derived from `~WR` (no CPU card change; slow E only, see section 5) |
| JP5 | fitted | WD1773 RDY comes from pin 34 (for drives that output READY) |
| JP5 | open | RDY/ENP is held high. Use this for PC-type drives whose pin 34 is DSKCHG. Disable precompensation with command bit P = 1 if it isn't wanted. |

## 5. Bus timing (worst-case estimates — check against your exact CPU datasheet)

The WD1773 needs read and write strobes of at least 200 ns, and its data can take up to 200 ns to become valid. The 6809/6309 E-high time is roughly half the cycle.

| Mode | E = 2 MHz | E = 3 MHz |
|---|---|---|
| JP4 open (strobe = E high, ≈ 230–250 ns at 2 MHz, ≈ 160 ns at 3 MHz) | tRE OK. Read data is about 0–20 ns short of CPU setup in the worst case; typical parts are fine. | **Out of spec**: tRE and tWE are violated. |
| JP4 fitted (strobe = Q-rise to E-fall, ≈ 350 ns at 2 MHz, ≈ 225 ns at 3 MHz) | Comfortable margin. | Strobes are OK. Read data arrives about 0–5 ns late in the worst case (63C09 tDSR ≈ 20 ns). Typical parts should work, but this needs confirming on the bench. |

Recommendations for running at 3 MHz:
1. Fit JP4 and wire CPU R/W to a user pin on the CPU card (e.g. a19).
2. Use ATF22V10C-7 or -10 and a 74ACT245 (or AHCT) to recover a few ns.
3. If a bench test shows marginal reads, the clean fix is a one-cycle MRDY stretch on FDC accesses. That needs MRDY on a second user pin and a small CPU-card change, so it is left as a rev-B option.

Write data setup in JP4 mode: the transceiver is opened from Q-rise, so data is valid by about Q + 90 ns against WE ending at about Q + 250 ns. That gives ≈ 160 ns of setup against the 150 ns required.

Latch hold: U4 clocks on the trailing edge of `~LATCH_WR`. The 74HCT245 disable delay (≈ 10–20 ns) keeps local data valid past that edge.

## 6. Drive interface

- The 34-pin connector uses Shugart pin numbering: `~INDEX` 8, `~DS0` 10, `~DS1` 12, `~MOTOR` 16, `~DIR` 18, `~STEP` 20, `~WDATA` 22, `~WGATE` 24, `~TRK00` 26, `~WPT` 28, `~RDATA` 30, `~SIDE1` 32, `~DSKCHG/~READY` 34. All odd pins are GND. Pins 2, 4, 6 and 14 are unconnected.
- Use a **straight** cable with the drives jumpered DS0 and DS1. PC drives fixed at DS1 need their DS0 jumper changed or a modified cable. A twisted PC cable does not suit this pin-out.
- Outputs go through 74LS06 open-collector drivers (40 mA sink). Inputs are terminated with 1 kΩ (RN1) and pass through two 74HC14 Schmitt inverters, so polarity is preserved.
- The WD1773 is double-density only (250 kbit/s MFM), giving 720 KB per 3.5" disk. HD media/1.44 MB is not supported.
- Drive power: J3 brings out the card's +5 V. Two 3.5" drives can draw ≥ 1 A at spin-up, which is a lot for the two bus +5 V contacts. A separate supply for the drives is preferred.

## 7. RTC

- The DS3231 is on bit-banged I²C: SCL and SDA are pulled low through 74LS06 open-collector gates driven by latch bits 5 and 6, and read back on status bits 6 and 2. The pull-ups are 4.7 kΩ to +5 V.
- After reset the latch is cleared, so both lines are released.
- J4 exposes the I²C bus (GND, +5 V, SDA, SCL), for example for an EEPROM.
- INT/SQW appears on status bit 3 (10 kΩ pull-up). 32kHz and `~RST` are unused.

## 8. Before layout — open items

- [ ] Open in KiCad 10, run ERC, assign/confirm footprints (MECB 160 mm card is advisable: 10 ICs + IDC34).
- [ ] Confirm the I/O page and $20 base against the rest of the system's I/O allocation.
- [ ] Decide on JP4 mode and the CPU card R/W wire (user pin choice).
- [ ] Bench-test WD1773 read access at the target E clock before committing to 3 MHz.
- [ ] Compile `MECB_WD1773_FDC.pld` in WinCUPL; pins 14 and 15 are I/O cells used as inputs.

## Sources
- MECB repository, bus pinout v1.1 and 6809/6309 CPU card PLD: https://github.com/DigicoolThings/MECB
- WD177X-00 datasheet: https://hxc2001.com/download/datasheet/floppy/thirdparty/FDC/WesternDigital/WD%201773%20Floppy%20Disk%20Controller.pdf
- SMC TN6-1, FDC9216 floppy disk data separator: https://www.cpcwiki.eu/imgs/d/dc/TN6-1_9216_Floppy_Disk_Data_Separator_Jun82.pdf
- DS3231 datasheet: https://www.analog.com/media/en/technical-documentation/data-sheets/DS3231.pdf
- WD FD1771 family overview: https://en.wikipedia.org/wiki/Western_Digital_FD1771
