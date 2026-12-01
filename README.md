# My_Personal_Tasks
Site web permettant de structurer le planning, les cours, les taches et les objectifs d'étudiants dans le supérieur.

MPT/
├── index.html
├── pages/
│   ├── dashboard.html
│   ├── planning.html
│   ├── tasks.html
│   ├── subjects.html
│   ├── projects.html
│   ├── goals.html
│   ├── journal.html
│   ├── statistics.html
│   └── settings.html
│
├── css/
│   ├── style.css
│   ├── layout.css
│   ├── components.css
│   └── pages/
│
├── js/
│   ├── app.js
│   ├── storage.js
│   ├── data/
│   ├── services/
│   ├── components/
│   └── pages/
│
└── assets/
    ├── images/
    └── icons/

**Couleurs principales:**

_Thème clair:_ 
    Bleu principal -> #1764E8 :     Boutons, liens, éléments actifs
    Bleu profond -> #14264D :       Titres importants et navigation
    Fond général -> #F4F6FC :       Arrière-plan de l'application
    Surface -> #FFFFFF :            Cartes, menus et fenêtres
    Bordure -> #DFE5F1 :            Séparations et contours
    Texte secondaire -> #65728A :   Descriptions et informations secondaires
    
_Thème sombre_
    Bleu principal -> #3984F6 :         Actions et éléments actifs
    Bleu nuit -> #101C36 :              Fond général
    Surface -> #192A4A :                Cartes et panneaux
    Surface secondaire -> #233656 :     Menus et éléments surélevés
    Bordure -> #344564 :                Contours et séparations
    Texte principal -> #F1F5FC :        Titres et informations

**Couleurs fonctionnelles:**
    Vert :         Terminé, réussite, validation
    Orange :       Attention, priorité moyenne, échéance proche
    Rouge :        Urgence, retard, priorité haute
    Violet :       Éléments secondaires, catégories, informations particulières
    Cyan :         Informations complémentaires

**Formes et composants:**
    Cartes (avec coins arrondis de 12 px) et rayon homogène.
    Bordures discrètes (1px).
    Icônes simples et reconnaissables (arrondi de 20 à 22px).
    Boutons bleus pour actions principales (arrondi de 8 px).
    Animations courtes lors des interactions.
    Typographie moderne et lisible (*Inter* par exemple):
        Titres :                     Inter SemiBold ou Bold
        Texte courant :              Inter Regular
        Boutons et navigation :      Inter Medium
        Chiffres et statistiques :   Inter SemiBold
    Champ de saisie (arrondi de 8px)
    Fenêtres modales (arrondi de 16px)
    Espacement standard (multiples de 4px)

**Animations:**
    Survol d'un bouton :         changement léger de fond.
    Ouverture d'un menu :        apparition progressive.
    Validation d'une tâche :     transition visuelle.
    Changement de thème :        transition douce.
    Navigation :                 transition courte, sans animation excessive.

**Sidebar:**
    _Propriété_	                    _Valeur_
    Largeur déployée	            236 px
    Largeur réduite	                76 px
    Hauteur	                        100 % de la fenêtre
    Marge intérieure	            12 px
    Transition de largeur	        200 ms
    Position	                    Fixe à gauche
    Défilement horizontal	        Interdit
    Défilement vertical interne	    Si nécessaire

Elément:
    _Propriété_	                    _Valeur_
    Hauteur d'un élément	        44 px
    Largeur déployée	            212 px
    Largeur réduite	                52 px
    Taille des icônes	            22 px
    Taille du texte	                14 px
    Espacement icône/texte	        12 px
    Espacement entre éléments	    4 px
    Rayon des angles	            8 px
    Indicateur actif	            4 px

Lorsque l'utilisateur réduit la sidebar :
- Les textes disparaissent, mais les icônes restent visibles.
- Le logo est conservé sans le nom complet.
- Le contenu principal récupère les 160 px libérés.
- Une infobulle indique le nom du module au survol ou au focus.
- La préférence est enregistrée localement.
- La page actuellement ouverte ne change pas.
L'animation ne devra pas provoquer de rechargement de la page.

**Barre supérieure:**
    _Propriété_	                _Ordinateur_    _Mobile_
    Hauteur	                    80 px	        64 px
    Marge horizontale	        24 px	        16 px
    Espacement des composants	16 px	        12 px
    Taille des icônes	        22 px	        24 px
    Diamètre de l'avatar	    40 px	        36 px
    Hauteur des boutons	        44 px	        44 px
    Position	                Fixe	        Fixe
    Bordure inférieure	        1 px	        1 px

_Thème clair_
    Fond           #FFFFFF
    Recherche      #F4F6FC
    Bordure        #DFE5F1
    Texte          #14264D
    Action         #1764E8

_Thème sombre_
    Fond #192A4A
    Recherche #233656
    Bordure #344564
    Texte #F1F5FC
    Action #3984F6

**Recherche:**
_Catégorie_	    _Informations recherchées_
Tâches	        Titre, description
Matières	    Nom, code, enseignant
Projets	        Titre, description
Objectifs	    Titre, description
Planning	    Titre, lieu, description
Journal	        Réalisations, difficultés, notes
Navigation	    Nom des pages

_Interaction_	            _Résultat_
Clic sur la recherche	    Activation du champ
Ctrl + K / Cmd + K	        Ouverture de la recherche
Saisie de caractères	    Actualisation des résultats
Flèches haut/bas	        Navigation parmi les résultats
Entrée	                    Ouverture du résultat sélectionné
Échap	                    Fermeture de la recherche
Clic extérieur	            Fermeture des résultats
Croix	                    Effacement de la recherche

_Élément_	                _Décision retenue_
Recherche globale	        Fenêtre centrée avec arrière-plan assombri
Avant la saisie	            Recherches récentes et raccourcis
Création rapide	            Bouton double avec menu déroulant
Notifications	            Panneau latéral droit
Avatar	                    Initiales par défaut, image personnalisable
Périmètre de recherche	    Semestre actif, extensible aux archives

**En-tête personnalisé:**
_Propriété_	                    _Ordinateur_	_Mobile_
Hauteur	                        88 px	        Automatique
Largeur	                        100 %	        100 %
Illustration	                64 × 64 px	    48 × 48 px
Titre principal	                28 px	        22 px
Texte secondaire	            14 px	        13 px
Texte de la date	            14 px	        13 px
Hauteur du sélecteur	        40 px	        44 px
Espacement des éléments	        16 px	        12 px
Marge inférieure	            16 px	        16 px

_Thème clair_
    Fond                     #F4F6FC
    Titre                    #14264D
    Texte secondaire         #65728A
    Accent                   #1764E8
    Sélecteur                #FFFFFF

_Thème sombre_
    Fond                     #101C36
    Titre                    #F1F5FC
    Texte secondaire         #C0CBE0
    Accent                   #3984F6
    Sélecteur                #192A4A

_Année_
Champ	            Obligatoire	        Exemple
Nom	                Oui	                2026–2027
Niveau d'études	    Non	                L1
Formation	        Non	                Licence Informatique
Établissement	    Non	                Université d'Artois
Date de début	    Oui	                01/09/2026
Date de fin	        Oui	                31/08/2027
Description	        Non	                Première année de licence
Identifiant	        Automatique	        Identifiant unique

_Période_
Champ	                Obligatoire	                Exemple
Nom	                    Oui	                        Semestre 1
Année associée	        Oui	                        2026–2027
Date de début	        Oui	                        01/09/2026
Date de fin	            Oui	                        31/01/2027
Ordre	                Automatique, modifiable	    1
Description	            Non	                        Premier semestre
Identifiant	            Automatique	                Identifiant unique

**Contenu principal:**
    _Contenu principal_	                _Espace restant_
    Marge intérieure du contenu	        24 px
    En-tête personnalisé	            88 px
    Cartes récapitulatives	            96 px
    Planning	                        420 px
    Tâches prioritaires	                420 px
    Prochains événements	            232 px
    Objectifs	                        172 px
    Projets en cours	                220 px
    Activité récente	                220 px
    Statistiques rapides	            220 px

**Widgets:**
    Espacement entre widgets	16 px
    Marge intérieure des widgets	20 px

**Boutons:**
    Hauteur standard des boutons	40 px

Pour conserver une cohérence graphique dans toute l'application, nous utiliserons des espacements standardisés basés sur des multiples de 4 px.

4 px      Éléments très proches
8 px      Icône et texte
12 px     Petits composants
16 px     Entre les widgets
20 px     Intérieur des cartes
24 px     Marges principales
32 px     Séparation des grandes sections
48 px     Grands espaces
