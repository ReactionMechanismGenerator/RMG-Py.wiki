This page is meant to provide an overview of the major functioning of RMG and why it works that way. This should be a good reference to jumpstart developers' contributions to the project.

The entire RMG project is broken down into a [database](https://github.com/ReactionMechanismGenerator/RMG-database) and [python code](https://github.com/ReactionMechanismGenerator/RMG-Py). These are in separate github repositories since additions of data often don't require code alterations and vise versa. This is not always the case. When using source code, it is best to have up to date versions of both as incompatibilities can arise. 

# Specific Modules

Here are specific modules that discuss the inner workings of various parts of RMG.

1. [[RMG models and mechanism generation|RMG-Models-&-Mechanism-Generation]]
1. [[reactions|Reaction-Objects-and-Methods]]
1. [[kinetic estimation|kinetics-estimation]]
1. [[molecules and species|molecules-and-species]]
1. [[thermo estimation|thermo-estimation]]
1. [[database structure|database-structure]]
1. [[logging and output|logging-and-output]]
1. [[cantherm|cantherm]]

# What you'll find here

1. What's happening
	* relationships between classes/objects (inheritance, organization)
	* large overview of algorithm in decision trees
2. Where is it happening
	* mention location of methods and classes.
	* cite ipynb when used for these concepts
	* _aside: Change class docstring if out of date_
3. Why does it function this way
	* any historical knowledge of the topic
	* eg. if changed it would break X; lazy programming
4. Should it change?
	* write on board for afternoon discussion
5. Code examples
	* short examples if not in ipynb