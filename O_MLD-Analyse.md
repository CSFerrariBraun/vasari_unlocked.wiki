
Le Modèle Logique de Données (MLD) est l’expression graphique de la structure de la base de données. 
Elle est le résultat de la confrontation du MCD à l’outil numérique et ses spécificités. 

![Vasari-Original_MLD](https://github.com/user-attachments/assets/1befb5c9-21f4-46d8-9c37-6b8be43218f0)

En confrontant à l’outil le MCD on ce rend rapidement à l’évidence que même dans la simplicité perçue d’un ouvrage du XVIème siècle la quantité de structures requises pour exprimer ces données et leurs relations prouvent être complexes.

Le nombre d’objets que nous avons est de  11, desquels 2 sont des éléments de classification soit, spécifique (i.e. Profession) ou général mais au choix définis/limité (i.e. Section). Les objets qu’on pourrait qualifier de principaux sont définis par l’appartenance à l’un des indices:

* Indice copioso delle cose più notabili
* Tavola di Ritratti che sono nominati
* Tavola delle vite de gli artefici
* Tavola de luoghi dove sono l’opere descritte

Les objets qui appartiennent à une catégorie de navigation dans l’ouvrage sont:

* Pages
* Vita
* Section

Il y a des objets spécifiques à un ou deux tables/objets:

* Profession (Tavola delle vite de gli artefici)
* Name_Appellation (Tavola delle vite de gli artefici/Indice copioso delle cose più notabili)

Tous les objets sont aussi en relation avec “Indice copioso delle cose più notabili”, ils sont tous des objets ou compléments d’objets dans cette table.

# Structure du MLD

Les relations, représentés sur le schéma comme des flèches et la présence de clés étrangères (FK), peuvent être décrites comme suit: 

![Screenshot 2024-11-17 at 01 08 23](https://github.com/user-attachments/assets/19f981ec-b91b-4bfb-96b1-7d400ebd6aac)

## Indice copioso delle cose più notabili
* PK (Primary key) - Co
* Name - FK_R, FK_A, FK_NA, FK_O, FK_LG, FK_LS
* Pages - FK_P
* Section - FK_S
* Vita - FK_V

## Tavola di Ritratti che sono nominati
* PK_R
* Name - FK_Co
* Page - FK_P
* Section - FK_S

## Tavola delle vite de gli artefici
* PK_A
* Name - FK_NA
* Profession - FK_PR
* Page - FK_P
* Section - FK_S

## Tavola de luoghi dove sono l’opere descritte
* PK_O
* Description
* Location_General - FK_LG
* Location_Specific - FK_LS
* Page - FK_P
* Section - FK_S

## Name_Appellation
* PK_NA
* Name (FK_A, FK_Co)

## Profession
* PK_PR
* Name

## Location_General
* PK_LG
* Name
* Specific - FK_LS

## Location_Specific
* PK_LS
* Parent_Location - FK_LG
* Name


## Pages
* PK_P
* Page (s)
* Section - FK_S
* Vita - FK_V

## Vita
* PK_V
* Name
* Page(s) - FK_P

## Section
* PK_S
* Name
