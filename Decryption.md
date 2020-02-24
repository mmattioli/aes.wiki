Since AES-128 uses 10 rounds to encrypt plain text, it uses the same 10 rounds to decrypt cipher text; it also uses the same "pre round" to perform a single AddRoundKey operation. **Decryption is simply the inverse of encryption**. At a very high level, the entire decryption process can be described as follows:
* Round 10 performs the following three operations on the state (in order):
  1. AddRoundKey
  2. ShiftRows
  3. SubBytes
* Rounds 9 through 1 perform the same operations on the state as round 10 with the addition of MixColumns (in order):
  1. AddRoundKey
  2. MixColumns
  3. ShiftRows
  4. SubBytes
* Round 0 simply performs AddRoundKey on the state.

The state after performing the AddRoundKey operation in round 0 is the plain text. The following table aims to graphically demonstrate the entire decryption process.

|Round|Operation||
|:--:|:-:|:-:|
|10|[AddRoundKey](https://github.com/mmattioli/aes/wiki/AddRoundKey)|⬇️|
|10|[ShiftRows](https://github.com/mmattioli/aes/wiki/ShiftRows)|⬇️|
|10|[SubBytes](https://github.com/mmattioli/aes/wiki/SubBytes)|⬇️|
| | | |
|9 - 1|[AddRoundKey](https://github.com/mmattioli/aes/wiki/AddRoundKey)|⬇️|
|9 - 1|[MixColumns](https://github.com/mmattioli/aes/wiki/MixColumns)|⬇️|
|9 - 1|[ShiftRows](https://github.com/mmattioli/aes/wiki/ShiftRows)|⬇️|
|9 - 1|[SubBytes](https://github.com/mmattioli/aes/wiki/SubBytes)|⬇️|
| | | |
|0|[AddRoundKey](https://github.com/mmattioli/aes/wiki/AddRoundKey)|🔚|