# functor.lab

## Open-source modules for VCV Rack

### Modules

#### Word Memory

![word_memory](assets/panel_renders/word_memory.svg)

Inspired by vintage word generator units, this module can store up to 16 sequences, each up to 16 bits in length.

### Operation

#### Manual Selection

*   **LOAD:** Selects one of the 16 stored sequences.
*   **LEN:** Sets the length of the selected sequence (from 1 to 16 bits).
*   **HOLD:** Prevents the sequence from advancing.
*   **CYCLE:** When selected, the sequence will reset after reaching the final bit.
*   **1 - 16:** Toggle the bit value. When LOAD is active, selects the active sequences. 

#### Logic Inputs

*   **CLK:** Clock input to advance the sequence.
*   **RST:** Resets the sequence to the beginning.
*   **HOLD:** Prevents the sequence from advancing.
*   **INV:** Invert all outputs.

#### Logic Outputs 

*   **BEGIN:** 
*   **END:** 
*   **RZ:** Return-to-zero encoded output.
*   **NRZ:** Non-return-to-zero encoded output.
*   **NRZI:** Non-return-to-zero-inverted encoded output.
*   **PE:** Phase encoded output.
