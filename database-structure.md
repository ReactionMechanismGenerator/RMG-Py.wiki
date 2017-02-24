# RMG database

The RMG database stores all the data to estimate thermo and kinetics as well as scripts to assist in converting formats. The files are stored in plaintext, mostly with python extensions and syntax. This allows version control and facile editing (note: the website does not use plaintext database).

The scripts are stored in `scripts` and some of their functionality is listed on the RMG User Guide. The data is listed in `input` and contains `kinetics`, `thermo`, `transport`, as well as `solvation` and `statmech`, which are explained in sections below.

To facilitate the reuse of models and addition of kinetics, the database contains 'libraries' which contain external models or user added information. These can allow for more accurate thermo than group additivity of quantum modules and more accurate kinetics than rate rules. 

## thermo

Thermo data can originate from libraries or group additivity, in `libraries` and `groups` respectively. Both contain species representation and and a ThermoData object. If a library value isn't available, RMG code goes through the group additivity values and corrections. 

## kinetics.