This section will describe from a high level the basic procedure and major functions used by the Reaction Mechanism Generator (RMG) software to create chemistry models.

With many and complex functions composing the RMG software, it is useful to group the functions by their major purpose or the task which they accomplish within the overall model generation scheme. Nick Vandewiele suggested that the tasks required for model generation are (in no particular order)...

1. ODE solving
2. Reaction generation
3. Synchronization
4. Thermodynamic and kinetic determination

RMG iteratively increases the size and complexity of the model completing each of these tasks for each incremental increase in complexity. Also, it is important to understand that the nature of the model core and edge. At a high level the model core components are the species and reactions that are deemed to be important to the model and the edge components are the candidate species and reactions that have not been decided as important enough to include in the core yet.    

Bearing these major tasks and iterative nature of RMG in mind, the first function to consider would be execute function found on RMG-Py/rmgpy/rmg/main.py. The execute function is called by RMG-Py/rmg.py (rmg.py is the script put in the command line to initialize mechanism generation) and contains the major loops and tasks for model generation. After initializing and the execute function enters a loop that successively simulates the system (ODE solving), decides important species to add to the core (from the edge), and then updates the model adding new species and reactions to the edge (this includes the major tasks of reaction generation, synchronization, and thermodynamic and kinetic determination).

Examining each of these in more detail...

The ODE solving step is accomplished by the reactionsystem.simulate function     