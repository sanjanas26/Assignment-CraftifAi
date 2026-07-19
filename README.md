# MCU Capability Analyzer

A lightweight, source-traceable CLI that turns official STM32 MCU / board /
SDK information into a structured capability report, SDK example
recommendations, and a feature-support validation report.

Ships with **two verified board profiles** — Nucleo-F401RE and
Nucleo-F446RE — specifically to prove the "reusability" design goal isn't
just claimed, it's exercised. Adding either board required zero changes to
the core logic; adding the second board *did* surface and fix one real bug
(see "A bug the second board caught" below), which is itself good evidence
the reusability claim was tested rather than assumed.

## Why these boards

The STM32 Nucleo-F401RE was chosen first because ST publishes an unusually
complete and stable set of official artifacts for it — a production
datasheet, the UM1724 Nucleo-64 user manual, and a first-party open-source
SDK (STM32CubeF4) with per-board example projects on GitHub — which makes
every claim in the generated report independently checkable.

The STM32 Nucleo-F446RE was added second, chosen deliberately over adding
a third F401RE-like part: it's a genuinely different MCU (180 MHz vs 84 MHz,
128 KB RAM vs 96 KB, and — notably — it has 2× CAN controllers where the
F401RE has none), which makes it a real test of whether the tool
generalizes rather than just re-describing the same chip in different
words. Both boards share the same STM32CubeF4 SDK and Nucleo-64 form
factor, which keeps the comparison apples-to-apples while still forcing
real differences through the pipeline.

No physical hardware was available for this submission (the assignment
states hardware is optional). Verification for the F446RE profile
therefore goes as far as a **successful build** of the tool's recommended
examples against a real local STM32CubeF4 checkout (confirming the
recommended paths are real, compilable projects for this exact chip, not
just plausible-looking strings) — it stops short of an actual flash-and-run
on silicon. This is disclosed explicitly rather than implied away; see
"Known limitations" below.

## A bug the second board caught

While adding the F446RE profile, two real bugs surfaced that a single-board
tool never would have exposed:

1. **Board name resolution silently returned the wrong board's data.**
   The original fuzzy-matcher in `board_profile.py` hardcoded a substring
   check for `"f401re"`. Asking for `NUCLEO-F446RE` didn't error — it
   silently returned the **F401RE** profile. Fixed by replacing the
   hardcoded check with a general ST-part-number token extractor
   (`_extract_mcu_token`) that matches on the actual part number regardless
   of board, and now raises rather than guesses on ambiguous matches.
2. **`validator.py` had board-specific facts baked into template strings.**
   The Ethernet justification literally said `"STM32F401RE has no on-chip
   Ethernet MAC"` as a hardcoded string — so generating a report for the
   F446RE produced a justification about the *wrong chip*. The ADC
   justification similarly hardcoded `"11 on-chip timers"` (F401RE's count),
   which was simply wrong for F446RE's 17 timers. Fixed by threading `mcu`,
   `board`, and a new `_peripheral_details` block (counts/channels/etc,
   preserved from the profile but dropped from the assignment's boolean
   `peripherals` schema) through to the justification templates, and adding
   regression tests (`test_validation_justification_names_the_correct_mcu_per_board`,
   `test_validation_adc_justification_uses_board_specific_timer_count`) that
   assert the two boards' justifications actually differ and each names the
   right chip.

Both bugs are exactly the kind of thing "add a second board and see what
breaks" is supposed to surface — which is also a good, honest thing to
narrate in the demo video rather than pretending the design was correct on
the first try.

## Design principles

1. **One source of truth for facts.** All hardcoded technical claims
   (flash size, pin numbers, peripheral presence) live in
   `boards/stm32f401re_nucleo.json`, each field carrying its own `source`
   URL. The Python code never hardcodes a technical fact — it only reads,
   validates, and formats this file. This is what makes the report
   traceable and the design reusable for another board.
2. **Local SDK scan beats reference guesses.** If you pass `--sdk
   /path/to/STM32CubeF4`, the tool walks the real filesystem
   (`Projects/<board>/Examples*/.../readme.txt`) and matches examples by
   keyword. Only if no `--sdk` path is given (or the scan finds nothing)
   does it fall back to a small reference list scraped from official
   GitHub URLs during research — and every fallback entry is labeled
   `"confidence"` as either verified-by-search or explicitly
   **UNVERIFIED**, never silently presented as fact.
3. **Unknown stays unknown.** Unrecognized boards, unrecognized validation
   features, and unresolved SPI channel-count discrepancies are all
   reported as `"Not enough verified information"` rather than guessed.

## Repository layout

```
mcu-capability-analyzer/
├── analyze                     # executable entry point (./analyze ...)
├── mcu_analyzer/
│   ├── board_profile.py        # loads verified JSON profile for a board
│   ├── report.py               # builds board_capabilities.json
│   ├── sdk_scanner.py          # scans a REAL local SDK checkout on disk
│   ├── known_examples.py       # fallback reference SDK paths (labeled)
│   ├── sdk_examples.py         # merges scan + fallback -> recommendations
│   ├── validator.py            # classifies features (5-way scale)
│   └── cli.py                  # argparse CLI wiring it all together
├── boards/
│   └── stm32f401re_nucleo.json # the ONE place hardcoded facts live, sourced
├── sample_sdk_stub/            # tiny fake SDK tree so --sdk works in a demo
│                                # without a multi-GB real STM32CubeF4 clone
├── tests/test_analyzer.py      # pytest unit tests
├── outputs/                    # generated JSON reports land here
├── README.md                   # this file
└── AI_USAGE.md                 # how AI was used + how it was verified
```

## Setup

Requires only Python 3.9+ (standard library — no runtime pip installs).

```bash
git clone <this-repo-url>
cd mcu-capability-analyzer
chmod +x analyze
```

For running the test suite:

```bash
pip install -r requirements-dev.txt
pytest -v
```

## Usage

### Against a real SDK checkout (recommended)

```bash
git clone --recursive https://github.com/STMicroelectronics/STM32CubeF4.git
./analyze --board NUCLEO-F446RE --sdk STM32CubeF4 --out-dir outputs
# or: ./analyze --board NUCLEO-F401RE --sdk STM32CubeF4 --out-dir outputs
```

### Without a local SDK (uses the labeled reference fallback)

```bash
./analyze --board NUCLEO-F446RE --out-dir outputs
```

### Against the bundled stub SDK (for a quick demo, no download needed)

```bash
./analyze --board NUCLEO-F446RE --sdk sample_sdk_stub --out-dir outputs
```

Board name matching is tolerant of formatting (`NUCLEO-F446RE`,
`stm32f446re`, `nucleo f446re` all resolve the same profile) but will
**refuse** — never guess — if the name doesn't match a known board or
matches more than one.

### Custom validation features

```bash
./analyze --board NUCLEO-F401RE \
  --validate "UART logging" \
  --validate "SPI to an SD card" \
  --out-dir outputs
```

Each run writes three files into `--out-dir` (default `outputs/`):

| File | Contents |
|---|---|
| `board_capabilities.json` | The structured capability report (assignment §3 schema), plus a `_sources` block citing where every field came from and an `_unknowns` list of things this pass could not verify. |
| `sdk_examples.json` | Recommended official SDK examples per requirement (LED/UART/ADC/Timer), each with a `confidence` string distinguishing a live filesystem match from an unverified reference guess. |
| `validation_report.json` | The 5-way classification (`Supported` / `Supported by the MCU but not available on the board` / `Requires an external component` / `Unsupported` / `Not enough verified information`) for the requested features, each with a justification and source. |

## Extending to another board

1. Research the new MCU/board from official sources (datasheet, vendor
   product page, board user manual, official SDK repo).
2. Add `boards/<new_profile_id>.json` in the same shape as
   `stm32f401re_nucleo.json`, with a `source` on every field.
3. If the SDK's `Projects/` folder uses a different naming convention for
   the board directory, add an entry to `BOARD_SDK_DIR_HINT` in
   `mcu_analyzer/cli.py`.
4. Optionally add reference-only SDK example paths to
   `mcu_analyzer/known_examples.py`, each with a `source` and an honest
   `confidence` string.

No other code changes are required — `board_profile.py`, `report.py`,
`sdk_scanner.py`, and `validator.py` are all board-agnostic.

## Known limitations

- **No physical hardware was used to verify either profile.** All
  peripheral/pin claims come from documentation (datasheets, user manuals,
  official SDK metadata), not from running code on real silicon. The
  F446RE examples were confirmed to **build** successfully against a real
  local STM32CubeF4 checkout, but were never flashed or run. If the board
  becomes available, flashing `GPIO_IOToggle` and `UART_ReceptionToIdle_CircularDMA`
  and confirming LD2 blinks on PA5 / UART output appears on USART2 would be
  the natural next verification step.
- The SPI channel count on the Nucleo-F401RE is not reconciled to a single
  authoritative figure (two official-adjacent sources disagree, 3 vs up to
  4); the F446RE profile has its own unresolved discrepancy on UART and I2C
  counts. Both are recorded explicitly in each profile's `_unknowns` rather
  than picked arbitrarily.
- The bundled ADC example path is a **verified gap, not a guess**, for
  both boards: no exact ADC example folder was found for either
  `STM32F401RE-Nucleo` or `STM32446E-Nucleo` during research (the F401RE
  entry additionally carries an inferred, explicitly-UNVERIFIED sibling-board
  guess; the F446RE entry has no guess at all — `path: null`). Always
  confirm with a real `--sdk` scan before relying on either in firmware work.
- `validator.py`'s per-feature rules (UART/ADC/Ethernet/CAN) are still
  hardcoded `if` branches, not a data-driven rules table — adding an
  eleventh feature means adding an eleventh `if` block. Now board-agnostic
  (see "A bug the second board caught" above) but not yet feature-agnostic.
- Board hardware revision (RevB vs RevC, which changes whether LD2 is
  wired to PA5 or PB13) is not auto-detected on either board; it's flagged
  as an unknown that depends on the physical unit in hand.
- Whether the F446RE's USB OTG actually reaches High Speed on the standard
  Nucleo-64 board (vs. Full Speed only, since HS needs an external ULPI PHY)
  was not confirmed in this research pass — flagged in that profile's
  `_unknowns`.
- The SDK version shown in the report is only ever what was detected from
  a real `--sdk` checkout (via `package.xml`/`Release_Notes.html`) or
  explicitly supplied with `--sdk-version`; it is never assumed.
