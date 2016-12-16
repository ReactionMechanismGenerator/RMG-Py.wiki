This page is meant to provide an overview of the major functioning of RMG and why it works that way. This should be a good reference to jumpstart developers' contributions to the project.

#Overview 

The entire RMG project is broken down into a [database](https://github.com/ReactionMechanismGenerator/RMG-database) and [python code](https://github.com/ReactionMechanismGenerator/RMG-Py). These are in separate github repositories since additions of data often don't require code alterations and vise versa. This is not always the case. When using source code, it is best to have up to date versions of both as incompatibilities can arise. 

# RMG database

The RMG database stores all the data to estimate thermo and kinetics as well as scripts to assist in converting formats. The files are stored in plaintext, mostly with python extensions and syntax. This allows version control and facile editing (note: the website does not use plaintext database).

The scripts are stored in `scripts` and some of their functionality is listed on the RMG User Guide. The data is listed in `input` and contains `kinetics`, `thermo`, `transport`, as well as `solvation` and `statmech`, which are explained in sections below.

To facilitate the reuse of models and addition of kinetics, the database contains 'libraries' which contain external models or user added information. These can allow for more accurate thermo than group additivity of quantum modules and more accurate kinetics than rate rules. 

## thermo

Thermo data can originate from libraries or group additivity, in `libraries` and `groups` respectively. Both contain species representation and and a ThermoData object. If a library value isn't available, RMG code goes through the group additivity values and corrections. 

## kinetics.

# RMG Py 


## representing species