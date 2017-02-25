# Terminology: Molecules versus Species

Although colloquially we use molecules and species interchangeably, these terms have precise meanings in RMG.

**Molecule:** A molecule is a graph object that contains individual atoms at nodes and bonds as edges. 

**Species:** A species is an object that contains a list of molecule objects that are all chemically the same. The object also contains a descriptive label for the specie, its thermo properties, transport data and molecular weight. 

This distinction is important because many chemical compounds have resonance structures. Therefore, a molecule object is a graph that denotes the structure of a specific resonance isomer, while a specie incorporates all resonance structures found into one object. This prevents duplicate reactions from being generated for two molecule objects that are really the same chemical compound.

For example consider propargyl shown below. There are two possible resonance isomers for propargyl.

![image1]( https://github.com/amarkpayne/Mark_RMG_Files/blob/master/C%23C%5BCH2%5D.png)




# RMG Representation

# rdkit Representation
Help needed


# OpenBabel Representation
Help needed
