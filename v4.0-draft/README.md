# v4.0 draft

**Not built or tested yet. The gerbers are for review only, please don't order from them.**

![Front and back copper](board-v4.0-draft.png)

Needs KiCad 7 or newer. The notes and schematic are in `assembly-notes-and-schematic-v4.0-draft.pdf`.

## Changes from v3.1.0

- Ground pour on both layers.
- `C1` is now 100nF next to pin 28 of the EEPROM, plus a new `C2` (2.2-10uF tantalum). Fit both.
- 1k pull-ups on `/CE` (`R1`) and `/WE` (`R2`), replacing the 4.7k ones.
- `JP1` can be cut to make a read-only cartridge. `R2` then holds `/WE` high.
- `/CPRES` is tied to ground through `JP2`. To add a "reinsert" button, cut `JP2` and fit a normally closed button on `J2`.
- `J1` is now only VCC, A13 and A14.
- Edge fingers are staggered: power longest, cartridge detect shortest.

The board outline, enclosure notches, EEPROM position and edge connector wiring are the same as v3.

## To check before ordering

- [ ] Measure the finger lengths on an original cartridge. The current ones are guesses: 0.5mm (pins 25-30), 1.5mm (pins 1-22) and 2.5mm (pins 23-24) back from the card edge.
- [ ] Decide whether pins 29 and 30 need the small L-shaped tabs from v3. They ran past the board edge and are removed here.
- [ ] Check that `C2`, `J1` and `J2` fit in the enclosure.
- [ ] Try the capacitors, ground wire and 1k `/CE` pull-up on a v3 board.
- [ ] Test the `J2` reinsert button on a real synth.
