# Decklink configuration and use in CasparCG (or similar software)
**Important:** Applies to Duo2 and Quad2. Some other newer (newer than Duo2/Quad2) models might have the same architecture, but anything older than Duo2/Quad2 will **not** work like described here.

**In this document we will be using the Decklink Quad2 as an example**, meaning we will describe having 8 devices to configure.

**Our examples show use together with CasparCG**. However, the device-mapping and config will work similarly with softwares like _vMix_ and _OBS_.

**Tip:** Ref (_Genlock_ or _Tri-level_) will always be located closes to the mother board. In most tower-cabinets that means that the card is mounted upside-down, which also means that you can read the ports left-to-right, starting with Ref. Or bottom-up for rack mounted cabinets without PCI raiser cards.

# Understanding Devices and their modes
![Illustration of Decklink Quad2 configured for 8 inputs or outputs](https://github.com/CasparCG/help/blob/860e1149339cd46effb6b4e79a28ae654a9dd7fc/wiki/asssets/Decklink%208%20devices,%20inputs%20or%20outputs.svg)

# Outputs in CasparCG (single connector)

# Inputs in CasparCG (single connector)

# Key+Fill outputs in CasparCG (dual connetor)
![Illustration of Decklink Quad2 configured for key/fill output](https://github.com/CasparCG/help/blob/860e1149339cd46effb6b4e79a28ae654a9dd7fc/wiki/asssets/Decklink%204%20devices,%20key+fill%20pairs.svg)

# Internal keying in CasparCG (dual connector)
![Illustration of Decklink Quad2 configured for internal keying](https://github.com/CasparCG/help/blob/860e1149339cd46effb6b4e79a28ae654a9dd7fc/wiki/asssets/Decklink%204%20devices,%20internal%20keyer%20(DSK).svg)

# Example of a mixed configuration
![Illustration of Decklink Quad2 configured for 2 inputs, 2 ouputs, 1 key/fill output and 1 internal keyer](https://github.com/CasparCG/help/blob/860e1149339cd46effb6b4e79a28ae654a9dd7fc/wiki/asssets/Decklink%20Example%201,%20mixed%20configuration.svg)