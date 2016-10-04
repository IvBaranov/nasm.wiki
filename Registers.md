There are sixteen 64-bit general purpose registers (GPRs).
```
63             0
[#######_______]RAX
[#######_______]RBX
[#######_______]RCX
[#######_______]RDX
[#######_______]RBP
[#######_______]RSI
[#######_______]RDI
[#######_______]RSP
[##############]R8
[##############]R9
[##############]R10
[##############]R11
[##############]R12
[##############]R13
[##############]R14
[##############]R15
63             0

[______] - legacy x86 registers
[######] - new x64 registers
```

## Lower bits access
```
63               31      15   7   0
[#################________________]RAX
                 [________________]EAX
                          [_______]AH
                              [___]AL
RAX - 64-bit
EAX - lower 32-bit
AX  - lower 16-bit
AL  - lower byte
```

### For new registers
```
63               31      15   7   0
[#################________________]R8 (quadword)
                 [________________]R8D(lower doubleword)
                          [_______]R8W(lowest word)
                              [___]R8B(lowest byte)
```
