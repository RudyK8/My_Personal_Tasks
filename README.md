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
    Thème clair: 
        Bleu principal -> #1764E8 : Boutons, liens, éléments actifs
        Bleu profond -> #14264D : Titres importants et navigation
        Fond général -> #F4F6FC : Arrière-plan de l'application
        Surface -> #FFFFFF : Cartes, menus et fenêtres
        Bordure -> #DFE5F1 : Séparations et contours
        Texte secondaire -> #65728A : Descriptions et informations secondaires
    Thème sombre:
        Bleu principal -> #3984F6 : Actions et éléments actifs
        Bleu nuit -> #101C36 : Fond général
        Surface -> #192A4A : Cartes et panneaux
        Surface secondaire -> #233656 : Menus et éléments surélevés
        Bordure -> #344564 : Contours et séparations
        Texte principal -> #F1F5FC : Titres et informations

**Couleurs fonctionnelles:**
    Vert : Terminé, réussite, validation
    Orange : Attention, priorité moyenne, échéance proche
    Rouge : Urgence, retard, priorité haute
    Violet : Éléments secondaires, catégories, informations particulières
    Cyan : Informations complémentaires

Formes et composants:
    Cartes (avec coins arrondis de 12 px) et rayon homogène.
    Bordures discrètes (1px).
    Icônes simples et reconnaissables (arrondi de 20 à 22px).
    Boutons bleus pour actions principales (arrondi de 8 px).
    Animations courtes lors des interactions.
    Typographie moderne et lisible (*Inter* par exemple):
        Titres : Inter SemiBold ou Bold
        Texte courant : Inter Regular
        Boutons et navigation : Inter Medium
        Chiffres et statistiques : Inter SemiBold
    Champ de saisie (arrondi de 8px)
    Fenêtres modales (arrondi de 16px)
    Espacement standard (multiples de 4px)

**Animations:**
    Survol d'un bouton : changement léger de fond.
    Ouverture d'un menu : apparition progressive.
    Validation d'une tâche : transition visuelle.
    Changement de thème : transition douce.
    Navigation : transition courte, sans animation excessive.

**Sidebar:**
    Largeur sidebar ouverte	236 px
    Largeur sidebar réduite	76 px
    Hauteur de la sidebar	100% de la fenêtre
    Marge intérieure 12px
    Transition de largeur	200 ms
    Position	Fixe à gauche
    Défilement horizontal	Interdit
    Défilement vertical interne	Si nécessaire

Elément:
    Hauteur d'un élément	44 px
    Largeur déployée	212 px
    Largeur réduite	52 px
    Taille des icônes	22 px
    Taille du texte	14 px
    Espacement icône/texte	12 px
    Espacement entre éléments	4 px
    Rayon des angles	8 px
    Indicateur actif	4 px

Lorsque l'utilisateur réduit la sidebar :
- Les textes disparaissent, mais les icônes restent visibles.
- Le logo est conservé sans le nom complet.
- Le contenu principal récupère les 160 px libérés.
- Une infobulle indique le nom du module au survol ou au focus.
- La préférence est enregistrée localement.
- La page actuellement ouverte ne change pas.
L'animation ne devra pas provoquer de rechargement de la page.

**Barre supérieure:**
    Hauteur barre supérieure	80 px

**Contenu principal:**
    Contenu principal	Espace restant
    Marge intérieure du contenu	24 px
    En-tête personnalisé	88 px
    Cartes récapitulatives	96 px
    Planning	420 px
    Tâches prioritaires	420 px
    Prochains événements	232 px
    Objectifs	172 px
    Projets en cours	220 px
    Activité récente	220 px
    Statistiques rapides	220 px

**Widgets:**
    Espacement entre widgets	16 px
    Marge intérieure des widgets	20 px

**Boutons:**
    Hauteur standard des boutons	40 px

Pour conserver une cohérence graphique dans toute l'application, nous utiliserons des espacements standardisés basés sur des multiples de 4 px.

4 px Éléments très proches
8 px Icône et texte
12 px Petits composants
16 px Entre les widgets
20 px Intérieur des cartes
24 px Marges principales
32 px Séparation des grandes sections
48 px Grands espaces
