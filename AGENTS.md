# Agent Guidelines for Bluejay

This document provides guidelines for agentic coding agents working on the Bluejay ESC firmware project.

## Project Overview

Bluejay is an 8051 assembly firmware project for SiLabs EFM8 Busy Bee MCUs (BB21, BB51). It controls brushless motors in multirotors using DShot protocol.

- **Language**: 8051 Assembly (Keil AX51 assembler via Wine)
- **License**: GNU GPL v3
- **Main Branch**: develop (PRs should target this)
- **Repository**: https://github.com/bird-sanctuary/bluejay

---

## Build Commands

### Full Build
```bash
make all
```
Builds all firmware variants (layouts A-Z, OA; MCUs H, X; deadtimes 0-120; PWM 24/48/96 kHz).

### Single Target Build
```bash
make LAYOUT=A MCU=H DEADTIME=5 PWM=24
```
Parameters:
- `LAYOUT`: A-Z or OA (ESC pinout layout)
- `MCU`: H (BB21), X (BB51)
- `DEADTIME`: 0-120 (dead time in nanoseconds)
- `PWM`: 24, 48, or 96 (PWM frequency in kHz)

### Output Location
- `.OBJ`, `.OMF`, `.MAP`, `.LST` files: `build/`
- `.hex` files: `build/hex/`

### Build Variants
```bash
# Build with custom version tag
make all VERSION=v0.19.0

# Build with custom settings directory
make all SETTINGSDIR=./src/Settings

# Clean build artifacts
make clean
```

### Docker Build (Linux/Windows)
```bash
tools/build.sh -l A -m H -d 5 -p 24
# Or for all targets:
tools/build.sh
```

### Flash to ESC
```bash
# Requires efm8load.py tool
make efm8load EFM8_LOAD_PORT=/dev/ttyUSB0 EFM8_LOAD_BAUD=115200
```

---

## Lint & Format

### Run Linter
```bash
python tools/formatter/formatter.py src --lint
```
Checks if files follow formatting conventions. Exits with code 1 if violations found.

### Format Code
```bash
python tools/formatter/formatter.py src
```
Auto-formats all `.asm` and `.inc` files. Excludes `build/`, `tools/`, and `Silabs/` directories.

### Formatter Options
```bash
# Format with custom settings
python tools/formatter/formatter.py src \
    --spaces 4 \
    --comment-offset 40 \
    --indent-labels \
    --indent-macros
```

---

## Code Style Guidelines

### File Structure
```
src/
  Bluejay.asm              # Main entry point
  Layouts/                 # Hardware pinout definitions (A.inc, B.inc, etc.)
    Base.inc               # Base layout (all layouts inherit)
    BB51/                  # BB51-specific layouts
  Modules/                 # Firmware modules
    Common.asm              # Common definitions
    Commutation.asm         # Motor commutation logic
    DShot.asm               # DShot protocol
    Eeprom.asm              # EEPROM handling
    Fx.asm                  # Effects/tunes
    Isrs.asm                # Interrupt service routines
    Macros.asm              # Shared macros
    Scheduler.asm           # Task scheduling
    Settings.asm            # Settings management
    Timing.asm              # Timing utilities
    Enums.asm               # Enumerations
  Settings/
    BluejaySettings.asm     # Default settings
  Silabs/                  # MCU register definitions (do not modify)
```

### File Header Template
Every source file must include:
```asm
;**** **** **** **** **** **** **** **** **** **** **** **** ****
;
; Bluejay digital ESC firmware for controlling brushless motors in multirotors
;
; Copyright [year(s)] [Author names]
;
; This file is part of Bluejay.
;
; Bluejay is free software: you can redistribute it and/or modify
; it under the terms of the GNU General Public License as published by
; the Free Software Foundation, either version 3 of the License, or
; (at your option) any later version.
;
; Bluejay is distributed in the hope that it will be useful,
; but WITHOUT ANY WARRANTY; without even the implied warranty of
; MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
; GNU General Public License for more details.
;
; You should have received a copy of the GNU General Public License
; along with Bluejay.  If not, see <http://www.gnu.org/licenses/>.
;
;**** **** **** **** **** **** **** **** **** **** **** **** ****
;
; [Brief description of file purpose]
;
;**** **** **** **** **** **** **** **** **** **** **** **** ****
```

### Formatting Rules

1. **Indentation**: 4 spaces (no tabs)
2. **End of Line**: LF (Unix-style)
3. **Trailing Whitespace**: Remove
4. **Final Newline**: Required
5. **Inline Comments**: Aligned at column 40

```asm
    mov  PCA0CN0, #40h                  ; PCA enabled
    mov  PCA0MD, #08h                   ; PCA clock is system clock
```

6. **Banner Comments**: Use `;****` dividers to separate sections
```asm
;**** **** **** **** **** **** **** **** **** **** **** **** ****
;
; Section title
;
;**** **** **** **** **** **** **** **** **** **** **** **** ****
```

### Naming Conventions

1. **Constants/Equates**: UPPERCASE with underscores
```asm
MAX_SPEED EQU 100
DEFAULT_POWER EQU 50
```

2. **Labels**: CamelCase or lowercase_with_underscores
```asm
main_loop:
init_pwm:
set_motor_speed:
```

3. **Macros**: PascalCase
```asm
Initialize_PCA MACRO
Set_MCU_Clk_24MHz MACRO
```

4. **Variables**: Lowercase or CamelCase
```asm
Temp1    EQU 20h
Motor_Speed EQU 30h
```

5. **Bit/Flag Names**: UPPERCASE with underscore prefix
```asm
Flag_Telemetry_Pending EQU 40h
PWM_ACTIVE_HIGH EQU 1
```

### Assembly Syntax

1. **Include Paths**: Use forward slashes (works on all platforms)
```asm
$include (Modules\Enums.asm)    ; Also works
$include (Modules/Enums.asm)    ; Preferred
```

2. **Hex Values**: Lowercase `h` suffix or `0x` prefix
```asm
mov  A, #0FFh
mov  A, #0xFF
```

3. **Register Names**: Match SiLabs definitions (e.g., `PCA0CN0`, `SFRPAGE`)

4. **Conditional Assembly**:
```asm
IF MCU_TYPE == MCU_BB2
    ; BB2-specific code
ELSEIF MCU_TYPE == MCU_BB51
    ; BB51-specific code
ENDIF
```

5. **Preprocessor Directives**:
```asm
$include (file)      ; Include file
$set var value      ; Set variable
$if condition       ; Conditional
$endif              ; End conditional
```

### Register Banks
- Use register bank 0 by default: `REG_BANK?` macro or explicit `?C:0000` segment
- When using other banks: `using` directive or `?C:0000` segment specification

### Comments

1. **Section Headers**: Describe what follows
2. **Complex Logic**: Explain algorithm with example values
3. **ASSERT Comments**: Document preconditions for macros
```asm
;**** **** **** **** **** **** **** **** **** **** **** **** ****
;
; Decode 2 bit of a DShot frame
;
; ASSERT:
; - Temp1 is a pointer to the first pulse timestamp
; - Temp2 holds DShot pulse width minimum criteria
; - Temp6 holds the previous timestamp
;
;**** **** **** **** **** **** **** **** **** **** **** **** ****
```

### Macro Guidelines

1. Use `LOCAL` for labels inside macros to prevent conflicts
```asm
Some_Macro MACRO
    LOCAL skip_label
    jz   skip_label
    ; ...
skip_label:
ENDM
```

2. Document macro parameters and effects

3. Keep macros focused and reusable

### Error Handling

1. The Makefile shows errors from AX51 in `.LST` files:
```bash
grep -B 3 -E "\*\*\* (ERROR|WARNING)" file.LST
```

2. Build fails on errors, warnings are acceptable except for linker warnings (exactly 1 allowed)

### Layout Files (`.inc`)

1. Each layout inherits from `Base.inc`
2. Define before `$include (Base.inc)`:
   - `PWM_ACTIVE_HIGH`, `COM_ACTIVE_HIGH`
   - Pin assignments
   - PCA channel mappings

3. Format layout documentation comment:
```asm
; PORT 0                   |  PORT 1                   |  PWM    COM    PWM    LED
; P0 P1 P2 P3 P4 P5 P6 P7  |  P0 P1 P2 P3 P4 P5 P6 P7  |  inv    inv    side    n
; -----------------------  |  -----------------------  |  -------------------------
; Vn Am Bm Cm __ RX __ __  |  Ap Ac Bp Bc Cp Cc __ __  |  no     no     high   _
```

---

## Versioning & Releases

- Version determined by git tags (`v*.*.*`)
- Changelog generated using: `npx -q mathiasvr/generate-changelog`
- Categories: `feature`, `fix`, `performance`, `test`, `chore`

## Commit Messages

Follow Conventional Commits style:
- `feat: add new commutation mode`
- `fix: resolve DShot timeout issue`
- `perf: optimize telemetry pulse timing`
- `test: add integration test for startup sequence`

---

## CI/CD

- Builds trigger on: tags, PRs to main/develop
- Uses Docker container: `ghcr.io/bird-sanctuary/bluejay-builder`
- Outputs `.hex` files as artifacts

## Useful Commands

```bash
# Compare build outputs
./tools/compare.sh source_dir target_dir

# Check if build changes with git checkout
make check_commit

# Generate changelog
make changelog
```
