La base de données Original cherche à être une copie fidèle des Indices de Vasari comme ils ont été conçus. Ci-dessous vous pouvez trouver plus d'informations autour de la structuration et population de la base de données.


## Sources & Catalogage des informations


Les sources utilisées pour cette base de données sont limitées à l'ouvrage d'origine. Les copies choisies sont de la dernière édition de 1565 et appartiennent à l'Université de Seville, Espagne. Elles sont identifiées et trouvables en ligne:

Le vite de' più eccellenti pittori, scultori e architettori / Scritte da M. Giorgio Vasari pittore et achitetto aretino... Prima, e seconda parte - Edición 1565

[Universidad de Sevilla — Signatura: 1246 — No de registro: 1247 — Código de barras: 1111110007274](https://bvpb.mcu.es/es/consulta/registro.do?id=452383)

Delle vite de' più eccellenti pittori scultori, e archittetori / Scritte da M. Giorgio Vasari... Primo Volume della Terza Parte [-Secondo, et ultimo Volume dellaTerza Parte]

[Universidad de Sevilla — Signatura: 1720 — No de registro: 1721 — Código de barras: 1111110009643](https://bvpb.mcu.es/es/consulta/registro.do?id=452708)

L'exception à l'usage exclusif de la source primaire ce trouve dans l'indexation des localisations spécifiques qui nécessite de la latitude et la longitude. Les localisations spécifiques ont tendance à être en relation avec des bâtiments qui continuent d'exister aujourd'hui, il est donc possible d'obtenir leurs coordonnées. Ceci permet aussi de mieux apprivoiser les différences géographiques notamment lors de répétition de noms comme "Duomo" ou "Pieve". Pour l'instant nous utiliserons Google Maps pour obtenir rapidement les informations et tester la base de données. La Localisation_Générale a été dispensée de ces propriétés car il faut plus de recherche avec des sources contemporaines à l'ouvrage pour déterminer ces informations. 

Au niveau des objets, leurs propriétés et leurs relations cette base sera très sobre:

### Objets

1. Indice copioso delle cose piv notabili
1. Tavola di Ritratti che sono nominati
1. Tavola delle Vite de gli Artefici
1. Tavola de Luoghi dove sono l'opere descritte
1. Artiste_Général
1. Profession
1. Localisation_Générale
1. Localisation_Spécifique
1. Section
1. Pages


### Propriétés

Indice copioso delle cose piv notabili

1. Nom/Name
1. Description
1. Profession
1. Ritratti
1. Section
1. Page(s)
1. Vita

Tavola di Ritratti che sono nominati

1. Nom/Name
1. Section
1. Vita
1. Page(s)

Tavola delle Vite de gli Artefici

1. Nom/Name
1. Profession_1
1. Profession_2
1. Profession_3
1. Ritratti
1. Section
1. Page(s)

Tavola de Luoghi dove sono l'opere descritte

1. Description
1. Attribution/Artiste_1
1. Attribution/Artiste_2
1. Localisation_Spécifique
1. Localisation_Générale
1. Section
1. Vita
1. Pages

Artiste_Général

1. Nom/Name
1. Vita

Profession

1. Nom/Name

Localisation_Générale

1. Nom/Name

Localisation_Spécifique

1. Nom/Name
1. Latitude
1. Longitude
1. Localisation_Générale

Section

1. Nom/Name

Pages

1. Pages
1. Section
1. Vita


### Relations

Il y a 10 objets au total qui peuvent être divisés en objet principal et objet de navigation. Les objets principaux sont:

1. Indice copioso delle cose piv notabili
1. Tavola di Ritratti che sono nominati
1. Tavola delle Vite de gli Artefici
1. Tavola de Luoghi dove sono l'opere descritte

Les objets de navigation sont:

1. Artiste_Général
1. Profession
1. Localisation_Générale
1. Localisation_Spécifique
1. Section
1. Pages

Les objets principaux regroupent le plus d'informations et donnent un profil le plus complet possible, pendant que les objets de navigation, comme leur nom indique, aident à se retrouver dans l'ouvrage et spécifient des informations. Les relations sont donc généralement n,1 ou n,n du côté des objets de navigation envers les objets principaux. Il y a aussi des échanges à l'intérieur des groupes. Ces relations se construisent sur la base d'informations constantes comme sont la Section, les Pages... La Vita, mentionnée à plusieurs reprises dans les propriétés, renvoie à l'objet Tavola delle Vite de gli Artefici, qui définit cette constante pour tout élément principal et pour quelques uns des éléments de navigations (i.e Page(s)). Des informations ponctuelles comme la Localisation_Générale et Localisation_Spécifique, exclusivement employés pour la Tavola de Luoghi dove sono l'opere descritte pour répondre à la question où, dans quel lieu? 

Plus de détails sur ces relations sont explicités dans l'analyse du MDL. 


