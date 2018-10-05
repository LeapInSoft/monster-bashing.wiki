**Goal** : Idle RPG Game 

Je vais prendre comme base le jeux Idle Heroes ou le but est de *collectionner des héros* pour prendre part à des combats.

Techno utilisé :
- Graphique / UI en Html et Css
- Programmation en ReasonML

Features :
- [x] Combat groupe vs groupe (In Progress)
- [ ] Gestion des héros
- [ ] Time based ressources
- [ ] Equipement

Idées :
- [ ] Génération aléatoire des créatures
- [ ] Génération aléatoire de donjon (?!)

# Data / Rules :
## Combat groupe vs groupe
Les héros et créatures possédent des statistiques
```json
{
    "name" : "Mad Corpse Eater",
    "faction" : "red",
    "star" : 1,
    "class" : "Assassin",
    "hp" : 975,
    "attack" : 270,
    "armor" : 230,
    "speed" : 236,
    "skills" : [
        "Deals (100% of attak) damage to the target of basic attacks, bleeds the target and continuosly deals (50% of attack) damage each round for 2 rounds"
    ],
    "skill-damage" : 0,
    "hit" : 0,
    "dodge": 0,
    "crit" : 0,
    "crit-damage" : 0,
    "armor-break": 0,
    "control-immune" : 0,
    "reduce-damage" : 0,
    "true-damage" : 0

}
```

# Core :
# Graphics :
## Combat groupe vs groupe
Création d'un battleground en html / css
