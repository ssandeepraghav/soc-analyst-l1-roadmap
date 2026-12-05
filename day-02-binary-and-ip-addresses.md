# Day 2: Binary and IP addresses

- **Track:** SOC Analyst L1 and VAPT foundation
- **Completed:** Sat Dec 5, 2026
- **Lab:** paper and Windows Calculator (Programmer mode). No systems were attacked or scanned.
## Objective
Convert between decimal and binary by hand, read an IPv4 address as four 8-bit octets, and explain why an octet can't exceed 255.

## Method
Subtract-down method on the columns 128, 64, 32, 16, 8, 4, 2, 1. Every answer was checked with an add-back sum, and every last bit was checked against odd or even.

## Results

### Decimal to binary
| Decimal | Binary | Add-back |
|---|---|---|
| 9 | `0000 1001` | 8 + 1 |
| 37 | `0010 0101` | 32 + 4 + 1 |
| 91 | `0101 1011` | 64 + 16 + 8 + 2 + 1 |
| 143 | `1000 1111` | 128 + 8 + 4 + 2 + 1 |
| 250 | `1111 1010` | 128 + 64 + 32 + 16 + 8 + 2 |

### Binary to decimal
| Binary | Decimal | Working |
|---|---|---|
| `0001 1100` | 28 | 16 + 8 + 4 |
| `0110 1110` | 110 | 64 + 32 + 8 + 4 + 2 |
| `1001 1001` | 153 | 128 + 16 + 8 + 1 |
| `1011 0111` | 183 | 176 + 7 |
| `1111 0000` | 240 | 128 + 64 + 32 + 16 |

### Lab addresses in 32-bit form
| Address | Role | 32-bit form |
|---|---|---|
| `192.168.50.10` | Windows host, wired lab | `11000000.10101000.00110010.00001010` |
| `192.168.50.20` | Ubuntu laptop, wired lab | `11000000.10101000.00110010.00010100` |
| `192.168.50.31` | Kali VM, bridged | `11000000.10101000.00110010.00011111` |
| `10.0.2.15` | VM NAT address | `00001010.00000000.00000010.00001111` |
| `10.98.60.5` | Ubuntu laptop, hotspot Wi-Fi | `00001010.01100010.00111100.00000101` |
| `8.8.8.8` | Public DNS | `00001000.00001000.00001000.00001000` |

### Comparing three lab hosts
```
192.168.50.10  ->  11000000.10101000.00110010.00001010
192.168.50.20  ->  11000000.10101000.00110010.00010100
192.168.50.31  ->  11000000.10101000.00110010.00011111
                                                ^ first difference: 4th bit of the last octet
```
All three share the first 27 bits. The network boundary is set by the mask (`/24`), not by which hosts happen to exist, so the lab network is 24 bits.

### Mask-value reference
| Pattern | Decimal |
|---|---|
| `1000 0000` | 128 |
| `1100 0000` | 192 |
| `1110 0000` | 224 |
| `1111 0000` | 240 |
| `1111 1000` | 248 |
| `1111 1100` | 252 |
| `1111 1110` | 254 |
| `1111 1111` | 255 |

## Verification
All 24 octets of the six addresses were checked in Windows Calculator (Programmer mode) and matched after one correction.

**Mistake and fix:** I first wrote `0001 0100` (20) for the last octet of `192.168.50.31`. The add-back came to 20, not 31, which exposed the copied value. Corrected to `0001 1111`.

## Reflection
1. **Method:** I go through the columns 128, 64, 32, 16, 8, 4, 2, 1, write 1 and subtract when the column fits what's left, and write 0 when it doesn't.
2. **Checks:** the add-back sum must equal the original number, and the last bit must be 1 for odd and 0 for even. They caught my copy slip on `.31`.
3. **Networking link:** hosts on one network share their leading bits and differ in the trailing host bits, but the boundary comes from the mask, not from my choice of host numbers.

## Takeaways
- An octet holds 0 to 255, because 8 bits give 2^8 = 256 values and counting starts at 0.
- Valid mask octets are only 0, 128, 192, 224, 240, 248, 252, 254 and 255.
- Private ranges: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
