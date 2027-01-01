# Project Overview
- Project Name: 5-Bit Alphabet Identifier
- Current Version of the Project: 1.0
- Project Category: Electrical & Electronic Project
- Project Status: Completed
- Project State: Archived
- Project Contributors: Fatin Tazwar Kishan, Hussam Abdur Rahman, Ishtiaq Anan
- Initialization of the Project: 1st September 2026
- Last Update of the Project: 2nd September 2026
- Project Completed on: 2nd September 2026
- Key Components of the Project: 74-series TTL logic ICs (7408, 7432, 7404, 7402, 7400) + 4077 CMOS XNOR, breadboard, lab trainer board for power/input/output
- Project Goal/s: Design and build a combinational logic circuit that takes a 5-bit binary input (00001–11010 = A–Z) and lights a Vowel LED, Consonant LED, or Error LED depending on the input, using only AND/OR/NOT/NAND/NOR/XOR/XNOR gate ICs.

![5-Bit Alphabet Identifier](images/project-overview.jpg)

# Project Goal: Build a working 5-bit alphabet identifier circuit

Take a 5-bit binary input representing a letter (00001=A ... 11010=Z), and correctly light one of three LEDs: Vowel (A/E/I/O/U), Consonant (all other valid letters), or Error (invalid/out-of-range input: 00000 or values above 11010).

# Project Constraints: Restrict implementation to allowed gate ICs

Implement the full logic using only AND, OR, NOT, NAND, NOR, XOR, and XNOR gates (specifically 7408, 7432, 7404, 7400, 7402, 7486, and 4077 per lab requirement), minimizing gate/IC count where possible.

# Logic Design

**Truth table basis:** Letters A–Z map to decimal 1–26 (binary 00001–11010). Decimal 0 and 27–31 are invalid/error codes.

**Derived Boolean equations:**

- Vowel = B4'B3'B1'B0 + B4'B3B0·(B2 XNOR B1) + B4B3'B2B1'B0
- Error = B4B3B2 + B4B3B1B0 + B4'B3'B2'B1'B0'
- Consonant = NOR(Vowel, Error) — derived for free since every input is exactly one of Vowel/Consonant/Error, with no overlaps or gaps

**Derivation approach:** We converted the vowel positions (1, 5, 9, 15, 21) and error positions (0, 27–31) into binary and grouped them based on shared bit patterns. This reduced the classification logic to six Boolean conditions, where `X` represents a bit whose value does not matter.

**Vowel detection**

| Group | Binary pattern | Logic |
|---|---|---|
| A, E (1, 5) | `00X01` | Only B2 differs, so it can be ignored. |
| I, O (9, 15) | `01XX1` with B2 = B1 | B2 and B1 are either both 0 or both 1, allowing us to use an XNOR gate. |
| U (21) | `10101` | Detected using its exact binary representation. |

**Error detection**

| Group | Binary pattern | Logic |
|---|---|---|
| 28–31 | `111XX` | The first three bits are always 1, so the last two bits can be ignored. |
| 27, 31 | `11X11` | Only B2 differs, so it can be ignored. The overlap at 31 is harmless because the conditions are ORed together. |
| 0 | `00000` | Detected when all five bits are 0. |

**Consonant detection**

Since every input that is neither a vowel nor an error must be a consonant, we derived the consonant output using a single NOR gate.

`Consonant = NOR(Vowel, Error)`

This allowed us to classify all 32 possible input combinations using six Boolean conditions and a final NOR gate, eliminating the need to derive separate conditions for the 21 consonants.

## Gate/IC Count of the final design

|Chip|Function|Qty|
|---|---|---|
|7408|Quad 2-input AND|5|
|7432|Quad 2-input OR|2|
|7404|Hex NOT (Inverter)|2|
|7402|Quad 2-input NOR|1|
|4077|Quad 2-input XNOR|1|
|7400|Quad 2-input NAND (spare, lab-allowed)|1|

Approx. gate usage: 18× 2-input AND, 4× 2-input OR, 5× NOT, 1× XNOR, 1× NOR.

**Note:** 4077 is CMOS while the rest of the ICs are TTL. Both families were powered from the same 5V rail (supplied by the lab trainer board). Sourced from Patuatuli, Old Dhaka.

## Testing

Full 32-combination truth table (LED0=Vowel, LED1=Consonant, LED2=Error) was built and used to verify every input systematically from 00000 to 11111:

- 5 combinations → Vowel (1, 5, 9, 15, 21)
- 6 combinations → Error (0, 27, 28, 29, 30, 31)
- 21 combinations → Consonant (remaining valid letters)

Verification rule: exactly one LED lit per input, no combination should light zero or multiple LEDs.
