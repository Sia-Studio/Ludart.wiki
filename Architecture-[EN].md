# [Ludart](https://github.com/OnsieaStudio/Ludart/wiki/Summary) - Architecture

## General

- Modular system by tree (parents->children).
- Each module is completely independent. If one of them is not present, this is not a problem.
- Modules communicate via "packets" (no network packets).
- Each module can be on a separate thread.

![Capture d'écran 2023-09-18 140540](https://github.com/OnsieaStudio/Ludart/assets/30376290/40665457-a225-49cd-ace3-ffde887ecee6)

The modules processor loads the first module which it identifies as the manager. Then it detects all other modules and transmits their characteristics to the manager. The manager ends up loading and managing them.

There are three ways to make a module detectable:
- 1: apply the @ProjectModule annotation with the necessary characteristics above the module class.
- 2: apply "@ModuleResolver above a static method receiving a modules manager, allowing the modules to be loaded
- 3: use the manager modules directly

## Security

This modular system has a whole bunch of advantages, including for the final game in by making it moddable BUT this also brings security problems.
- Allowing any module to load others OR allow anyone to add lines of code in any module can be a vulnerability.

Some securities and controls will therefore be put in place.
In the end we will be able to generate a jar file that does not include the module system as such with a central class directly loading all modules in hard, not allowing to load less or more or others. This will also allow final optimization, since the module system, increasing the level of abstraction and the quantity of code and objects can cause small drops in performance. 

The modules processor allows you to add a module only at compilation.

Although this solves the problem, it removes the possibility of modding game via this way and I want to leave the choice to the developer between adding at compile time and on the heap during execution, so the long term goal will be to find a way to make all games moddable via this route whilst remaining secure. Obviously in all cases, downloading a third-party mod who can running code remains dangerous, no matter what you do.