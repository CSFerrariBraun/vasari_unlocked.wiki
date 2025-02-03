
Le Modèle Logique de Données (MLD) est l’expression graphique de la structure de la base de données. 
Elle est le résultat de la confrontation du MCD à l’outil numérique et ses spécificités. 

![Vasari-Original_MLD](https://github.com/CSFerrariBraun/vasari_unlocked/blob/7b4c5509bbc9a62760a87a444cf3c63dd12557a6/Vasari_Original-Vasari_Original_MLD.drawio.png)

En confrontant à l’outil le MCD on ce rend rapidement à l’évidence que même dans la simplicité perçue d’un ouvrage du XVIème siècle la quantité de structures requises pour exprimer ces données et leurs relations prouvent être complexes.

Le nombre d’objets que nous avons est de  10, desquels 4 sont des objets principaux et 6 sont des objets de navigation. 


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

Les relations entre ces objets peuvent être décrites comme suit:


Artiste_Général --> Was created by/Was created by in collaboration with (Employé exclusivement dans "Tavola de Luoghi dove sono l'opere descritte")

Profession --> Is known as/is also known as a (Employé dans "Indice copioso delle cose piv notabili" et "Tavola delle Vite de gli Artefici")

Localisation_Générale --> Was located at (Employé pour "Tavola de Luoghi dove sono l'opere descritte")/ Specific Landmark (Employé pour "Localisation_Spécifique")

Localisation_Spécifique --> Was located specifically at (Employé pour "Tavola de Luoghi dove sono l'opere descritte")

Section --> Is part of (Employé dans tous les objets principaux et quelques-uns de objets de navigation comme "Page(s)")

Pages --> Can be found in (Employé dans tous les objets principaux)

Vita --> Cited in (Employé dans tous les objets principaux et quelques-uns de objets de navigation comme "Page(s)")

Ritratti --> Has a portrait cited (Employé dans "Indice copioso delle cose piv notabili" et "Tavola delle Vite de gli Artefici")


# Structure du MLD

Les relations, représentées sur le schéma comme des flèches, sont ici représentées par les clés étrangères qui viennent compléter les propriétés des objets, elles peuvent être décrites comme suit: 


## Indice copioso delle cose piv notabili

1. PK_IND
1. Nom/Name
1. Description
1. Profession - FK_P
1. Ritratti - FK_R
1. Section - FK_S
1. Page(s) - FK_PS
1. Vita - FK_AV

## Tavola di Ritratti che sono nominati

1. PK_R
1. Nom/Name
1. Section - FK_S
1. Vita - FK_AV
1. Page(s) - FK_PS

## Tavola delle Vite de gli Artefici

1. PK_AV
1. Nom/Name
1. Profession_1 - FK_P
1. Profession_2 - FK_P
1. Profession_3 - FK_P
1. Ritratti - FK_R
1. Section - FK_S
1. Page(s) - FK_PS

## Tavola de Luoghi dove sono l'opere descritte

1. PK_L
1. Description
1. Attribution/Artiste_1 - FK_AG
1. Attribution/Artiste_2 - FK_AG
1. Localisation_Spécifique - FK_LS
1. Localisation_Générale - FK_LG
1. Section - FK_S
1. Vita - FK_AV
1. Page(s) - FK_PS

## Artiste_Général

1. PK_AG
1. Nom/Name
1. Vita - FK_AV

## Profession

1. PK_P
1. Nom/Name

## Localisation_Générale

1. PK_LG
1. Nom/Name

Localisation_Spécifique

1. PK_LS
1. Nom/Name
1. Latitude
1. Longitude
1. Localisation_Générale - FK_LG

Section

1. PK_S
1. Nom/Name

Page(s)

1. PK_PS
1. Pages
1. Section - FK_S
1. Vita - FK_AV

Pour donner un aperçu de la quantité d'informations qui doivent être introduites sur ce modèle nous pouvons donner le nombre des objets principaux:



1. Indice copioso delle cose piv notabili = 1457
1. Tavola di Ritratti che sono nominati = 184
1. Tavola delle Vite de gli Artefici = 94
1. Tavola de Luoghi dove sono l'opere descritte = 41 localisations générales, 65 localisations spécifiques, nombre d'oeuvres inconnu pour le moment.


La base de données, mise à jour le **3 février**, recense, la totalité des indices 2, 3, et 4 (seulement au niveau de la localisation, il manque encore les latitudes et longitudes pour toutes les LS). Pour tester le fonctionnement de la BD (Base de Données) toutes les données qui appartiennent au profil du peintre Cimabue ont été introduites. Celles-ci seront après remises à leur place au fur et à mesure que la base de données est complétée mais pour l'instant elle feront office de test.

Il y a plusieurs vues dans la base de données mise à disposition et il y a aussi les formats CSV des résultats de ces requêtes. 
