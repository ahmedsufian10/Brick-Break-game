# Brick Breaker (x86 Assembly / DOS)

A Brick Breaker (Breakout-style) game written entirely in 8086 assembly,
built as a 16-bit DOS `.COM` program. No C, no libraries — direct video
memory writes and a hooked hardware interrupt for the game clock.

## How it's built

- `[org 0x0100]` — tiny-model DOS `.COM` program, assembled with NASM syntax.
- **Rendering:** writes character + color-attribute bytes directly into video
  memory at segment `0xB800` (VGA text mode) to draw the paddle, ball, and
  24 bricks — no BIOS graphics calls needed for drawing.
- **Game timer:** hooks interrupt vector `8` (the hardware timer IRQ) with a
  custom ISR, used to track seconds/minutes for the "break all bricks in 2
  minutes" bonus, then restores the original handler on exit.
- **Exit:** terminates cleanly via `int 0x21` (DOS function `4Ch`).

## Features

- Main menu (Play / Instructions), with a dedicated instructions screen.
- Paddle and ball physics with collision detection against 24 bricks.
- Score tracking, 3 lives, and a bonus for clearing all bricks within 2 minutes.
- "Solidify base" mechanic when hitting a specific brick color.
- Win/lose screens.

## Building and running

Requires [NASM](https://www.nasm.us/) to assemble, and a DOS environment to
run it — either real DOS, or [DOSBox](https://www.dosbox.com/) on
Windows/Linux/macOS.

```bash
nasm -f bin brick_breaker.asm -o brick_breaker.com
dosbox brick_breaker.com
```

Controls: arrow keys to move the paddle, **Enter** to start, **I** for
instructions.

## Status

Assembles cleanly with NASM (no errors). Verified running in DOSBox — boots
to the main menu and renders correctly.
