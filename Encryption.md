AES-128 uses 10 rounds of encryption along with a "pre round" (think of it as round 0 with only a single operation) to encrypt the provided plain text. At a very high level, the entire encryption process can be described as follows:
* Round 0 performs AddRoundKey on the state.
* Rounds 1 through 9 perform the following operations on the state (in order):
  1. SubBytes
  2. ShiftRows
  3. MixColumns
  4. AddRoundKey
* Round 10 performs the same operations on the state as rounds 1 through 9 with the exception of MixColumns; MixColumns is omitted from the final round (in order):
  1. SubBytes
  2. ShiftRows
  3. AddRoundKey

The state after performing the AddRoundKey operation in round 10 is the cipher text. The following table aims to graphically demonstrate the entire encryption process.

|Round|Operation||
|:--:|:-:|:-:|
|0|[AddRoundKey](https://github.com/mmattioli/aes/wiki/AddRoundKey)|⬇️|
| | | |
|1 - 9|[SubBytes](https://github.com/mmattioli/aes/wiki/SubBytes)|⬇️|
|1 - 9|[ShiftRows](https://github.com/mmattioli/aes/wiki/ShiftRows)|⬇️|
|1 - 9|[MixColumns](https://github.com/mmattioli/aes/wiki/MixColumns)|⬇️|
|1 - 9|[AddRoundKey](https://github.com/mmattioli/aes/wiki/AddRoundKey)|⬇️|
| | | |
|10|[SubBytes](https://github.com/mmattioli/aes/wiki/SubBytes)|⬇️|
|10|[ShiftRows](https://github.com/mmattioli/aes/wiki/ShiftRows)|⬇️|
|10|[AddRoundKey](https://github.com/mmattioli/aes/wiki/AddRoundKey)|🔚|