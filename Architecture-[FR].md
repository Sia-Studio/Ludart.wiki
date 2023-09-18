# [Ludart](https://github.com/OnsieaStudio/Ludart/wiki/Summary) - Architecture

## Général

- Système modulaire par arbre (parents->enfants).
- Chaque module est complètement indépendant. S’il n’y en a pas, ce n’est pas un problème.
- Les modules communiquent via des "paquets".
- Chaque module peut être sur un thread séparé.

![Capture d'écran 2023-09-18 140540](https://github.com/OnsieaStudio/Ludart/assets/30376290/40665457-a225-49cd-ace3-ffde887ecee6)

Le processeur de modules charge le premier module qu'il identifie comme gestionnaire. Ensuite, il détecte tous les autres modules et transmet leurs caractéristiques au gestionnaire. Le gestionnaire finit par les charger et les gérer.

Il existe trois manières de rendre un module détectable :
- 1 : appliquer l'annotation @ProjectModule avec les caractéristiques nécessaires au dessus de la classe du module.
- 2 : appliquer "@ModuleResolver au dessus d'une méthode statique recevant un gestionnaire de modules, permettant de charger les modules
- 3 : utiliser directement les modules du gestionnaire

## Sécurité

Ce système modulaire présente tout un tas d'avantages, notamment pour le jeu final en le rendant modifiable MAIS cela pose aussi des problèmes de sécurité.
- Permettre à n'importe quel module d'en charger d'autres OU permettre à quiconque d'ajouter des lignes de code dans n'importe quel module peut être une vulnérabilité.

Des sécurités et contrôles seront donc mis en place.
Dans le futur nous pourrons générer un fichier jar contenant les éléments du jeu mais qui n'inclut pas le système de modules en tant que tel. Une classe centrale chargeant directement tous les modules en dur, ne permettant pas d'en charger plus, moins ou d'autres, sera créée. Cela permettra également une optimisation finale, puisque le système de modules augmente le niveau d'abstraction et la quantité de code et d'objets, peut donc provoquer de petites baisses de performances.

Bien que cela résolve le problème, cela supprime la possibilité de modifier via cette voie, l'objectif à long terme sera donc de trouver un moyen de rendre tous les jeux modifiables via cette voie tout en restant sécurisé. Évidemment, dans tous les cas, télécharger du code exécutant un mod tiers reste dangereux, quoi que vous fassiez.