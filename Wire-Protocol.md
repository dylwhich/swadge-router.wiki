# New Wire Protocols

This document describes updates and changes to the wire protocol of the swadge.

# Advanced Light Controls

The advanced lighting controls supersede the old ones and provide a much more flexible way of controlling the lights. The badge has a stack of 16 _(?)_ light settings per LED. Each setting is 64 bits of data with a 4-bit _(?)_ opcode header. The other 60 bits are arbitrary, opcode-specific data. The light packet will have MAC-based match/mask parameters, and if these are not match the packet is simply discarded (this is entirely external to the light opcodes, which will not contain this information)

Light opcode formats

## Noop (Opcode `0x0`)
Pops itself from the stack and immediately runs the operation below it. 

## Solid / Static (Opcode `0x1`)
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|Opcode | Duration                      |P|xxxxxxxxxxxxxxxxxxxxx|
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|xxxxxxxxxxxxxxx| Green         | Red           |     Blue      |

 P => Pop when Duration == 0
!P => Set Duration = 0xffff when Duration = 0

```

## Blink (Opcode `0x2`)

Flash between two colors for a number of cycles, then pop.

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|Opcode | Cycles        | Speed | Green A       | Red A         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Blue A        | Green B       | Red B         | Blue B        |


```

## Fade (Opcode `0x3`)

Same as Blink, but smoothly transitions between the colors

## RSSI (Opcode `0x4`)

Sets the LED to a color along a predefined scale, scaled to the specified RSSI values.

_*TODO*: Align these to bytes to be less painful_

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|Opcode | Duration                      |             |       |U|
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Min RSSI      | Max RSSI      | Intensity     | xxxxxxxxxxxxx |

U = Update with current RSSI every cycle?
```
## Rainbow (Opcode `0x5`)

Sets the LED to a color along a predefined scale, scaled to the specified RSSI values.

_*TODO*: Align these to bytes more to be less painful_


```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|Opcode | Duration                      | xxxxx | Speed         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Intensity     | Offset        | xxxxxxxxxxxxxxxxxxxxxxxxxxxxx |

```