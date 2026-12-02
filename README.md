# 🔐 SecureLogic: Time-Gated Digital Bank Vault with Automated Lockout

A time-gated digital vault system with automated lockout, designed and built as a team project for the **Digital Electronics Laboratory** course at BRAC University.

## Overview

SecureLogic combines comparator logic, sequential logic, and microcontroller-based monitoring to create a secure digital access system. The vault checks an entered password, tracks the time and number of attempts, and locks the system automatically after unsuccessful attempts.

## How It Works

1. The user enters a password.
2. **XOR gates** compare the entered bits against the stored password.
3. A **74161 synchronous 4-bit counter** manages timing and counts failed attempts.
4. After too many wrong attempts, the **automated lockout** is triggered.
5. An **Arduino** monitors the system and shows live status and feedback on an **OLED display**.

## Key Components & Concepts

| Component | Role |
| XOR Gates | Comparator logic for password verification |
| 74161 IC | Sequential counter for time/attempt control |
| Arduino | System monitoring and control |
| OLED Display | Real-time status and user feedback |
| Automated Lockout | Increases security after failed attempts |

## What We Learned

- Digital logic design (combinational and sequential circuits)
- IC implementation on hardware
- Microcontroller interfacing
- Building electronic security systems


## Demonstration

🎥 Demo video: sha256:6f2d8d79072b5071c80400ff1d0602b9f58f13ab5029c007002c072f2878748a

The video quality isn't as polished as I'd like, but it shows the major features, connections, and working of the project.

## Course

Digital Electronics Laboratory, BRAC University
