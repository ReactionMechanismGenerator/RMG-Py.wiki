* all types of reaction object classes and functions
* how kinetics are stored (eg. differences Arrhenius and ArrheniusEP)

   In RMG Py, a chemical reaction is represented in memory as a: class:`Reaction`
   object. This module also provides the: class:`ReactionModel` class for representing a set of chemical reactions and the species involved.
   
class 'reaction' contains:

`index` :class:`int` A unique nonnegative integer index

`label`   ``str` `A descriptive string label

`reactants`  :class:`list` The reactant species (as :class:`Species` objects)

`products`   :class:`list`  The product species (as :class:`Species` objects)

 `kinetics': class:`KineticsModel` The kinetics model to use for the reaction

`reversible` ``bool`` ``True`` if the reaction is reversible, ``False`` if not

`transitionState` :class:`TransitionState` The transition state

`duplicate` ``bool``  ``True`` if the reaction is known to be a duplicate, ``False`` if not

`degeneracy': class:`double` The reaction path degeneracy for the reaction

`pairs```list`` Reactant-product pairings to use in converting reaction flux to species flux
   

The __init__ function is used to set the initial values for all the listed attributes above, there's also a conditional statement to check whether the diffusion_limiter is enabled or not if it's enabled add and another attribute called as k_effective_cache.

The __repr__ function is used to return a string representation that can be used to reconstruct the object. It checks whether any of the attributes are empty and assigns some value if they are empty using the conditional statements.

The __str__ function returns a neatly arranged chemical reaction with reactants and products from __self.reactants__ and __self.products__ attributes and connects them with arrow ' <=> ' 

The __reduce__ function is a  helper function used when pickling an object.

__toChemkin__ function takes three arguments *self* , *speciesList* , *kinetics* and it converts the RMG Reaction object to a Cantera Reaction object with the appropriate reaction class. From kinetics module, various models are imported, for example, Arrhenius, ArrheniusEP and cantera is also imported. Creating an empty list that will be filled with species later as *speciesList*

The dictionary for reactants are created in the next line using *for* loop to iterate through the reactants and reactant name is assigned using recursive function and the reactants are added to dictionary by checking them whether they are already present in the dictionary or not using conditional statements.

The same procedure is followed to create the products dictionary.



##Types of kinetics

* Arrhenius, 
 - Cantera: ElementaryReaction
* ArrheniusEP
 - Arrhenius but with an Evans-Polanyi rate rule
* MultiArrhenius
 - Cantera: mulpiple ElementaryReaction types with `duplicate` attribute set True
* PDepArrhenius
 - Cantera: PlogReaction
 - Chemkin: PLOG
* MultiPDepArrhenius
 - Cantera: mulpiple PlogReaction types with `duplicate` attribute set True
* Chebyshev
 - Cantera: ChebyshevReaction
 - Chemkin: CHEB
* ThirdBody
 - Cantera: ThreeBodyReaction
* Lindemann
 - Cantera: FalloffReaction or ChemicallyActivatedReaction (though we always translate to FalloffReaction)
* Troe
 - Cantera: FalloffReaction or ChemicallyActivatedReaction (though we always translate to FalloffReaction)
    