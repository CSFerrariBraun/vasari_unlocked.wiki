Le Modèle Conceptuel de Données est, pour ce cas, tiré exclusivement de l’organisation de l’information présente dans les indices. Les données que nous enregistrerons et qui serviront comme objets et clés dans notre base seront seulement celles qui retournent dans les indices pour tous les éléments (i.e Section, Pages), et dans des cas particuliers qui se réfèrent mais sont constants dans leur propre indice (i.e. Tavola de luoghi dove sono l’opere descritte - Localisation spécifique).



## Structure de base:
 
Indice copioso delle cose più notabili

*   Tavola di ritratti che sono nominati 

*   Tavola delle vitte de gli artefici

*   Tavola de luoghi dove sono l’opere descritte

L'indice principal est "_Indice copioso delle cose più notabili_" et les trois autres sont subordonnés. Les données de ces derniers alimentent l'index principal complétant les données le concernant exclusivement.

## Structure de base + sub-structure explosé:


### Indice copioso delle cose più notabili
* Ordre alphabétique 
> [Pas soumis à l’ordre alphabétique est une section appelée “Chiese”  qui ce trouve entre les lettres R et T. Elle regroupe toute mention de bâtiments religieux (Chiese se traduit par églises même si quelques-unes sont plus de l’ordre de cathédrales et il y a mention d’espaces seculaires comme le “Studiolo del Duca Cofimo”). Internement les éléments listés suivent un ordre alphabétique.]
* Attribution de section (“prima” et “seconda”) + mention des biographies (pages mis-à part pour les artistes concernés)
* Pages (pour les vies de artistes, la page de début est mentionnée après “vita”)

### Tavola di ritratti che sono nominati 
* Ordre alphabétique  - Noms des personnes représentées
* Attribution de section (“prima", “seconda”, "terza")
* Pages

### Tavola delle vitte de gli artefici
* Ordre alphabétique
* Attribution de section (“prima”, “seconda”, "terza") 
* Pages (Seule la page de début de la biographie est apparaît)

### Tavola de luoghi dove sono l’opere descritte
* Ordre alphabétique - seulement pour les régions/villes principales
* Localisation précise - soit ville, village, bâtiment 
> [Il existe deux cas de mentions de localisation plus précise, la première est la sub-catégorie qui fait partie du squelette organisationnel de l’index (i.e. FIESOLE - s. Domenico - il modello del palazzo de’ Medici,) on pourrait être tentés de mettre cette information en “localisation précise” mais cela revient à s. Domenico car c’est la catégorie imposée par Vasari alors que Palazzo de’Medici fait partie de la description. (Il y a en effet un palais/villa des Medici de la deuxième moitié du XVème siècle là.)]
* Attribution de section (“prima”, “seconda”, "terza") 
* Pages

> [Dans la description on peut retrouver l’attribution à l’artiste et/ou atelier, cependant cette catégorie n’est pas utilisée en relation avec l’index et la navigation et n’est pas formalisée sur toutes les oeuvres. L’attribution à l’artiste ne sera donc pas utilisée dans cette base.]

![Original_MCD](https://github.com/user-attachments/assets/16c90806-4171-45fa-9568-68a6e26a75f2)

Le modèle révèle un compétiteur à la hiérarchie des indices, la liste “Repères” regroupe des informations qui sont retrouvées dans tous les indices et pour tous les objets.  C’est les seules constantes sur tout l’ouvrage. 

 Autres remarques:

Les objets appartenant à l’Indice copioso delle cose più notabili si bien en grande partie venant des trois autres indices ne sont pas limités par eux en nombre d’éléments accueillis. Des spécifications et mini classifications comme “Chiese” sont faîtes tout du long (“Capelle di varii, & diuerfi fecondo l’ordine dell’alfabeto.”) et les objets ne sont pas “classifiés” de façon exhaustive. Vasari laisse les spécificités de chaque objet être admise dans leur descriptions. Ce sera donc un aspect non-répertorié pour cette base de données.

Le modèle nous donne des informations clés pour préparer un Modèle Logique de Données.
