# 1500 Trial 2

Projet d'apprentissage et d'essai realise avec **Siemens TIA Portal V17**, base sur un automate programmable **SIMATIC S7-1500**.

Ce depot contient les fichiers internes d'un projet TIA Portal. Il ne contient pas un projet applicatif classique comme une API ou une application web.

## Concept du projet

Le projet illustre probablement une automatisation industrielle simple realisee autour d'un automate S7-1500 :

```text
Capteurs / Boutons / Signaux d'entree
                  |
                  v
        Automate SIMATIC S7-1500
                  |
                  v
Programme PLC : logique, temporisateurs, conditions
                  |
                  v
Voyants / Moteurs / Verins / Sorties
```

TIA Portal centralise les differents elements du systeme automatise : configuration materielle, programme PLC, variables, references croisees, alarmes et eventuellement interfaces HMI.

Le nom `1500 trial 2` indique qu'il s'agit vraisemblablement d'un **projet experimental ou pedagogique**, plutot qu'une machine industrielle complete ou documentee.

## Fichier principal

Le fichier [1500 trial 2.ap17](/C:/Users/ayoub/OneDrive/Desktop/1500 trial 2/1500 trial 2.ap17) est le descripteur principal du projet TIA Portal.

Informations detectees :

- Nom : `1500 trial 2`
- Type : Projet TIA Portal
- Technologie : Siemens SIMATIC
- Automate cible : S7-1500
- Version TIA Portal : `17.0.0.0`
- Format : XML avec donnees internes du projet

Ce fichier n'est pas une application executable et ne doit pas etre lance seul. Le projet doit etre ouvert depuis **TIA Portal V17 ou une version compatible**.

## Structure du dossier

```text
1500 trial 2/
├── 1500 trial 2.ap17       # Fichier descriptif principal du projet
├── AdditionalFiles/
│   └── PLCM/               # Fichiers complementaires de programmation PLC
├── IM/
│   └── SearchIndex/        # Index interne de recherche TIA Portal
├── System/
│   ├── PEData.idx          # Index interne
│   └── PEData.plf          # Donnees internes du projet
├── Vci/                    # Donnees VCI
├── XRef/
│   └── XRef.db             # Base des references croisees
└── README.md
```

## Elements susceptibles d'etre contenus dans le projet

Selon sa progression dans TIA Portal, le projet peut contenir :

- Configuration materielle du CPU S7-1500
- Modules d'entrees et de sorties
- Blocs PLC
- Variables locales et globales
- Tables des variables
- Temporisateurs
- Compteurs
- Alarmes
- Communications
- Interface HMI
- Logiciel de simulation, selon les options installees

### Types de blocs PLC courants

| Type | Role |
| --- | --- |
| `OB` | Blocs d'organisation executes par l'automate |
| `FC` | Fonctions sans zone memoire propre |
| `FB` | Fonctions disposant d'un bloc de donnees d'instance |
| `DB` | Blocs de donnees contenant les variables |

## Prerequis

- Siemens TIA Portal V17 ou une version pouvant ouvrir les projets V17
- Licence TIA Portal adaptee aux composants utilises
- Un PC compatible avec TIA Portal
- Eventuellement un automate ou une interface de simulation pour les tests

## Ouvrir le projet

1. Installer TIA Portal V17.
2. Ouvrir le logiciel Siemens TIA Portal.
3. Selectionner **Open existing project**.
4. Selectionner le dossier ou le fichier du projet.
5. Ouvrir [1500 trial 2.ap17](/C:/Users/ayoub/OneDrive/Desktop/1500 trial 2/1500 trial 2.ap17).
6. Verifier que la configuration materielle correspond au materiel disponible.
7. Compiler le projet avant tout transfert vers un automate.

## Utilisation

Dans TIA Portal, les etapes classiques sont :

1. Inspecter la configuration du CPU et des modules.
2. Verifier les adresses des entrées et des sorties.
3. Analyser les blocs OB, FC, FB et DB.
4. Compiler le programme.
5. Tester en mode hors ligne ou avec un simulateur.
6. Telecharger vers un S7-1500 uniquement si les tests sont valides.

> Ne telechargez pas un programme dans un automate industriel tant que les effets sur les machines, moteurs, verins ou installations ne sont pas clairement identifiés.

## Limitations actuelles

Le contenu detaille du programme n'est pas exploitable directement depuis les fichiers visibles du dossier. TIA Portal genere notamment des structures internes, des index et des bases techniques qui ne montrent pas clairement :

- le processus automatise ;
- les entrées et sorties utilisées ;
- les blocs PLC ;
- les variables ;
- les images HMI ;
- les capteurs ou actionneurs connectés.

Ces informations peuvent etre obtenues en ouvrant le projet avec TIA Portal V17.

## Sauvegarde et collaboration

- Conserver l'ensemble du dossier du projet, pas seulement le fichier `.ap17`.
- Realiser une copie avant une modification importante.
- Archiver les versions compilees ou les configurations exterieures si necessaire.
- Eviter de modifier les fichiers internes tels que `XRef.db`, `PEData.plf` ou `PEData.idx` directement.
- Documenter chaque modification et chaque adresse matérielle ajoutee.

## Auteur
**AYOUB NOUAYTI**

## Licence

Aucune licence n'est definie dans les fichiers disponibles. Les droits d'utilisation, de modification et de distribution doivent etre definis avant toute publication publique.
