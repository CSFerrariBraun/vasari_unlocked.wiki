# Phase I

Préparation de la base de données et prévision de son agrandissement.
Ayant le fondement de la base de données Original on peut commencer à développer la base de données interprétative autour des informations qui semblent à la fois essentielles pour le présent et manquantes dans la source primaire. Il faut aussi définir les attentes autour de cette base de données. 
En transposant les indices de Le Vite de' più eccellenti architetti, pittori, et scultori italiani, de Cimabue infino a' tempi nostri de Giorgio Vasari dans une base de données relationnelles quelles relations et dynamiques au sein du monde de l’art de la péninsule italienne du XIIème au XVIème siècle sont mis en évidence?

La problématique est particulièrement ouverte sur le plan de la production de nouveaux savoirs autour des axes “relations” et “dynamiques”. On pourrait envisager, en prenant en compte la quantité d’information spécifique autour de la localisation géographique des oeuvres, la production grâce à la base de données d’une série de cartes qui reflètent le centre principaux de consommation d’art ainsi que leur évolution au cours de trois siècles. Les éléments apportés par la source primaire restent limitant dans cette aspect, dans un premier lieu il est nécessaire d’avoir plus d’informations autour de l’année(s) de production de l’oeuvre, il faut aussi obtenir plus d’informations autour de la spécificité du territoire car la péninsule Italienne n’est unifiée qu’en 1871. De plus, il serait intéressant de pouvoir associé aussi sur une carte les familles et autres mécènes principaux au courant des siècles par régions.  

Étant donné que ce type d’interrogations peuvent devenir de plus en plus nombreuses au fur et à mesure que le passage sur la base de données est faîte, je veux considérer un premier MCD qui répond de manière très simple au besoins envisager à présent et sur lequel on peut être ramener à faire des modifications. Les modifications qu’on peut déjà prévoir sont incluse dans les phases du projet sous l’appellation “Modification MCD”, un aparté similaire sera fait pour les subséquentes modifications au MLD.

## Repères

Les données principales qu’on recherche ici sont pas les informations autres qu’on puisse ajouter en complément interprétatives mais belle et bien celles qui ce retrouvent dans l’ouvrage. Il est donc essentiel de tenir en compte des repères conférés par la source elle même:

* Indice(s)
* Page(s)
* Vita/Biographie(s)
* Section(s)

### Les indices

En raison du besoin de flexibilité on ne prendra pas les indices comme objets à part entière. On peut le voir sur la base de données original que les indices:

* _Tavola di Ritratti che sono nominati_
* _Tavola delle vite de gli artefici_
* _Tavola de luoghi dove sono l’opere descritte_

Sont mis en avant comme objets créant une séparation de catégorie/d’appartenance des données. Cette séparation est après effacée car toutes les données des indices ce retrouvent sans exception dans l’indice principal:

_* Indice copioso delle cose più notabili_

Indice qui a aussi autres données exclusives à lui-même. Au lieu de chercher à interroger chaque indice, on devrait pouvoir interroger chaque élément et le replacer à la fois dans l’ouvrage et dans la vision qui est transmise du monde de l’art de l’époque. Il est donc nécéssaire de considérer une pluralité d’objets qui représentent les contenus des indices et sont reliés avec chaque indice dans leur profil (pour la grande majorité des cas, il y aura toujours le “Indice copioso delle cose più notabili” et un autre des trois indices). 



## Les individus

Les individus, les objets qui peuvent être identifiés comme “humains”, apparaissent dans les quatre indices et sont souvent associés dans leur noms à leurs profession(s) et/ou titre(s), il y a une distinction clé qu’on peut percevoir déjà dans le MLD du BD (Base de Données) Original, si on fait la distinction sur le tableau “Tavola delle vite de gli artefici” entre nom et profession, il est nécessaire de lier cette dernière avec “Indice copioso delle cose più notabili” à travers d’une autre table “Name_Appellation” car sur l’indice principal les artistes sont identifiés de manière générale par leur profession. Cette distinction serait plutôt a discuter sur le plan du MLD cependant c’est ici que l’on choisit ce qu’on veut pouvoir interroger de cette future structure, il est donc nécéssaire je crois de définir cette distinction déjà ici. Profession et titre devrait être envisagés comme des objets catégorisants de l’objet individu. 
Nous devons aussi prendre conscience des limitations existantes autour des marqueurs temporels et les individus. Par exemple, pour certain artistes nous n’avons pas nécessairement leur dates de naissance et mort, mais nous avons une période reconnue/identifiée d’activité. Il faudra donc tenir en compte que les marqueurs temporels ont différents niveaux de précision. Date exacte, date approximative, date événementielle. Année, période, siècle.

Il y a aussi une distinction à faire au niveau des échanges “mécène et artiste” pour lesquels on peut aussi appliquer une temporalité (pas toujours).

## Les oeuvres

Les oeuvres sont assez variées, si bien les artistes sont plutôt limités par que trois catégories dans leur pratique (pittore, archittettore, fculptore), leurs oeuvres sont extrêmement variées en nature (i.e. liste de sépultures, identifiées en tant que tel au lieu de sculptures). Il nous revient donc de considérer un objet catégorisant que pour les oeuvres qui permettront leur identification (Nature de l’objet). 

Les oeuvres sont aussi susceptibles au même instances temporaires que les individus, et peuvent avoir deux ou plusieurs dates ralliées en référence à production/création, mouvements ponctuels, et même restaurations/destruction si on peut aller aussi loin.  Les oeuvres sont aussi associés aux individus de trois façons: 

* Créateur/Artiste
* Mécène/Individu ayant fait la commande
* Individu en possession - peut changer à Institution [Cette dernière catégorie est aussi affectée par le temps]

La même structure peut-être appliquée à leur localisation, pour ce cas nous avons bien plus d’informations données par la source primaire donc il sera nécéssaire d’effectuer des recherches comparables pour notre actualité donnant encore une fois une autre temporalité.

* Région/Ville
* Bâtiment/Partie de bâtiment (Chapelle)

* Région/Ville - Présent
* Bâtiment/Partie de bâtiment - Présent

## Localisation

L’utilisation de repères géographiques pour les oeuvres et éventuellement les individus/institutions pose un problème de fluidité et fluctuation du territoire. Il est donc essentiel de considéré à la fois les informations données par la source et les informations connus de régions à l’époque d’une façon plus ample, celles-ci sont aussi sujets de temporalités surtout dans les périodes abordées dans l’ouvrage. Nous avons aussi les temporalités présentes qui mènent à une confrontation avec l’évolution d’États indépendants vers de régions et communes. 

On pourrait considérer un MCD à part pour la localisation mais pour l’instant présent on ce contentera de l’incorporer d’une façon très simple dans le MCD général et on tiendra en compte aussi le fait que ce sera cette section qui aura le plus d’interventions dans les phases subséquentes. 


# Phase II
## Vérification de sources et d’informations

Nous avons déjà une première source qui est la fondation du sujet et sur laquelle on peut déjà commencer une population de la BD (Base de Données). Mais nous devons aussi observer les outils à disposition notamment, la possibilité de récolter des données d’espaces comme Wikipedia. Bien sûre ces données seront sujet de vérification, surtout au niveau des dates et attributions d’oeuvres. 

Le choix le plus logique serait de commencer par le passage d’artistes dans la BD car ils ne sont pas nécessairement les plus nombreux et ont généralement le plus d’informations disponibles sur leur parcours dans d’autres sources (i.e. dates de naissance/mort/activité). 


# Phase III
Implémentation des informations de la Phase II et modifications sur la base de données. 


# Phase IV
Mise en place du côté contemporain/présent des données. 


# Phase V
Altérations et réponse aux besoins plus spécifiques (Localisation).