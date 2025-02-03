# Bienvenu.e au vasari_unlocked wiki!

Le projet “vasari_unlocked” fait parti à la fois d’un enseignement en Humanités Numériques à l’Université de Neuchâtel et d’une démarche de recherche personnelle. Pour les propos de l’enseignement mais aussi de la compréhension du projet et son structure, le wiki dans ce dépôt servira de guide et de "camp de base" pour s’orienter dans les différentes ressources mises à disposition (i.e. bases de données, MCD, MLD…).  

Le projet cherche à comprendre comment l'utilisation de nouvelles technologies peut aider au déchiffrage d'informations de ressources primaires. Concrètement, est-ce que nous pouvons optimiser la recherche si nous introduisons les données sur une plateforme qui facilite leur interrogation et transparente les relations existantes, comme peut être une base de données relationnelles. 

Le projet se structure donc autour de deux axes majeurs, l'objet d'étude: _Les Vies des meilleurs peintres, sculpteurs et architectes (Le Vite de' più eccellenti architetti, pittori, et scultori italiani, de Cimabue infino a' tempi nostri)_ de Giorgio Vasari et son passage, plus spécifiquement de ses indices, dans une base de données SQL qui peut être interrogée. 

Quand bien même, ce passage pose des questions d'utilité et d'accessibilité. D'une part le vrai coeur de la question cherche un passage le plus proche possible de la ressource d'origine pour que son interrogation soit guidée par des spécialistes. D'autre part, cet ouvrage date du XVIème siècle, il est écrit en dialecte Toscan qui n'est pas encore formalisée comme la langue italienne d'aujourd'hui (il faudra attendre au XVIIIème siècle) et qui présente une variété de choix orthographiques ainsi que d'appellations de noms d'artistes et autres membres sociaux qui ne se correspondent pas à nos connaissances contemporaines. Ce même cas est applicable aux localisations ainsi q'aux "titres" des oeuvres qui dans l'ouvrage sont décrites.

Face à cette complication le projet s'adapte pour rendre compte de deux besoins particuliers, l'un focaliser sur la création d'une base de données fidèle qui ne donne pas plus que ce qui est écrit dans la ressource d'origine et l'autre focaliser sur la mise en place d'un système qui prend en compte le passage du temps et adapte/complète la ressource d'origine avec des connaissances contemporaines. L'objectif reste le même: faciliter l'interrogation et la compréhension de cette ressource que ce soit à une échelle de recherche spécialisée ou ponctuelle. 

Il y aura donc deux bases de données créées pour subvenir à ces besoins. La première, une base de données qui recopie la structure des indices de Vasari dans leur totalité et suit l'orthographe au plus prêt possible, créant une copie fidèle et interrogeable. Et la deuxième, reprenant la base de la première mais introduisant des informations, aujourd'hui connues, qui peuvent aider à relier le passé et le présent (i.e. dates de naissance, mort, activité, noms, structures politiques, entités territoriales, localisation contemporaine des oeuvres...).

L'oeuvre de Vasari a été choisie en grande partie par sa position fondatrice de la discipline de l'histoire de l'art et l'exhaustivité du catalogage des informations trouvables dans l'écrit de la part de Vasari. C'est aussi un écrit qui a été revisité de façon régulière par le champ d'études de l'Histoire de l'art ce qui a permis un renouveau assez constant des informations trouvables sur ces sujets, ce qui donne des bonnes bases d'informations pour y-puiser et compléter la deuxième base de données. 

D'un point de vue étudiant ou même de chercheur, pouvoir interagir avec de ressources primaires d'une façon moins hostile, une hostilité ressortissant d'une méconnaissance de la langue ou par manque de connaissances généralistes sur l'époque, pourrait être un grand atout pour tout groupe de chercheurs qui s'intéressent de façon ponctuelle lors de leur recherches ou qui se spécialisent sur le sujet. 

Si nous devions donner une problématique à ce projet, nous pourrions insister sur l'aspect relationnel et comment l'implémentation de ces informations dans une base de données relationnelles et son interrogation peuvent démontrer des dynamiques au sein du monde de l'art de la péninsule italienne du XIIème au XVIème siècle d'une façon plus succincte. 

Le wiki est donc structuré en base aux deux bases de données, la première identifié comme "Original" et la deuxième identifiée comme "Interpreted". Dans les pages du Wiki vous pouvez explorer les particularités propres à chaque base ainsi que leur structuration dans le temps. Toutefois, la conception et implémentation des bases sera faite dans l'ordre ci-dessous présenté et non-pas en simultanée, il faudra donc attendre un peu plus plus pour la base de données interprétative.



# [Original](https://github.com/CSFerrariBraun/vasari_unlocked/wiki/Original)
## [MCD Analyse](https://github.com/CSFerrariBraun/vasari_unlocked/wiki/O_MCD-Analyse#tavola-de-luoghi-dove-sono-lopere-descritte)
## [MLD Analyse](https://github.com/CSFerrariBraun/vasari_unlocked/wiki/O_MLD-Analyse)
## Structure d’intégration de données
### Timeline du projet
### Phases du projet


# Interpreted
## [MCD Analyse](https://github.com/CSFerrariBraun/vasari_unlocked/wiki/I_MCD-Analyse)
## MLD Analyse
## Structure d’intégration de données
### Timeline du projet
### Phases du projet


