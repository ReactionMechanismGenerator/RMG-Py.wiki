## Where to look for thermodynamic estimation code

* Most of the code that actually does the estimation is in `rmgpy/data/thermo.py`
    * liquid-phase: `rmgpy/data/solvation.py`
    * QMTP: `rmgpy/qm`

    As far as I can tell, interaction with parameters in databases mainly happens in `rmgpy/data`. Maybe the `qm` module (or some of it) should be moved to `data`.

* The relevant database files are in `RMG-database/input/`
    * `thermo/libraries/` : Both gas-phase and liquid-phase libraries (don't think we have any yet)
    * `thermo/groups/` : Several different group contribution values for gas-phase thermo
    * `solvation/libraries/` : Contain Abraham LSER values for full solutes and solvents
    * `solvation/groups/`: Group contribution values to calculate Abraham LSER values

## Components
1. Symmetry
2. Group additivity for polycyclics, heteroatoms, etc.
3. Solvation thermodynamics
    * Abraham / Platts
    * Thermo libraries in a specific liquid
4. Hydrogen bond increments - what we do with radicals
5. QMTP
6. Gas phase thermo libraries

## Random
1. Thermo Engine (`rmgpy/thermo/thermoengine.py`): distributes your thermo calculations to different processors, depending on the system you're running on. (??) Modifications to thermo estimation code probably doesn't affect this