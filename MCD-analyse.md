Le modèle conceptuel ou MCD (Module of Conceptual Data) est la base pour comprendre la structure de la base de données. Elle donne une carte des groupes d'étude (les objets) et de leur caractéristiques et relations (les propriétés). C'est une visualisation de la structuration du savoir et des attentes d'interpretation. Par example la création de cartes géographiques qui situent artistes et oeuvres peut-être inférer par la présence de propriétés comme 'Ville/Région' pour les deux objets Person et Works, cette assomption est de plus renforcée par la présence de tableaux (et donc objets) qui recueillent plus spécifiquement les lieux.

Les objets et leur origine en phase I son trouvables sur les index suivants:

* Tavola de ritratti che sono nominati
* Tavola delle vitte de gli artefici
* Tavola de luoghi dove sono l'opere descritte

L'objet person ce retrouve dans les trois index avec différentes caractéristiques (artiste avec biographie, artiste mentionné, personne représentée). 
L'objet Works ce retrouve principalement sous la 'Tavola de luoghi dove sono l'opere descritte' un autre type de Works ce retrouve exclusivement sous la 'Tavola de ritratti che sono nominati' qui recueil tous les portraits qui nécessitent aussi d'être mis en relation deux à trois fois avec l'objet Person (who created the work, who commissioned the work, **who is portrayed**). La 'Tavola de luoghi dove sono l'opere descritte' mets le focus sur la localisation géographique des oeuvres au lieu des auteurs et autres acteurs humains, cependant pour notre approche on fera l'inverse (suivant une approche contemporaine pour les oeuvres mettant de la relevance plutôt sur les agents humains et pas géographiques). Cette approche changera plus tard dans le projet raison pour laquelle les localisations géographiques sont dés cette première version reconnus comme des objets à part entière avec des relations entre eux et la grande majorité d'autres catégories. 
L'objet Pages est aussi au centre des relations entre les objets car il renforce l'association entre éléments dans l'ouvrage et donne une trace.


## La structure actuelle se présente comme suit:


Person (Objet)
Key/Clé P
* Name - Foreign Key/Clé étrangère NA
* Surname - Foreign Key/Clé étrangère NA
* Profession/Title - Foreign Key/Clé étrangère P/T
* Works - Foreign Key/Clé étrangère W
* Pages - Foreign Key/Clé étrangère P


Name_Apellation
Key/Clé NA 
* Name
* Surname

Profession/Title
Clé P/T
* Name (of profession or title)


---------------

Works
Key/Clé W
* Description
* Author - Foreign Key/Clé étrangère P
* Commissioned - Foreign Key/Clé étrangère P
* Type - Foreign Key/Clé étrangère WT
* Location (General) - Foreign Key/Clé étrangère LG
* Location (Specific) - Foreign Key/Clé étrangère LS
* Pages - Foreign Key/Clé étrangère P

Type_Works
Key/Clé TW
* Ritratto - Foreign Key/Clé étrangère P
* Modello
* Tauola
* Figure
* Pitture
* Scultura

Location_General
Key/Clé LG
* Region/City

Location_Specific
Key/Clé LS
* Name - Foreign Key/Clé étrangère LG
* Type of Building - Foreign Key/Clé étrangère BT

Building_Type
Key/Clé BT
* Religious 
* Private
* Public

---------------

Pages
Key/Clé P
* Type - Foreign Key/Clé étrangère TP
* Titre 
* Beginning
* Ending

Type_Pages
Key/Clé TP
* Name

----------------


## Les relations présentées sont les suivantes:

Lors de l'introduction de clés étrangères ou foreign keys une relation ce créée entre deux objets. Cette relation fonctionne sur la base d'une question. Certain objets existe seulement pour répondre ou rendre à l'évidence ces relations. Ceci donne des cas de subordination ce qui est donné en évidence ci-dessus avec le regroupement des objets. Ci-dessous nous pouvons trouver les externalisations des relations internes entre les objets regroupés et les relations avec les objets externes.

Person - Name_Apellation
* Also known as... 

Person - Profession/Title
* Belonged to which group(s)...

Person - Pages
* Can be found at...

-------------

Work - Person
* Was created by...

Work - Person
* Was created for who...

Work - Person
* Is associated to...

Work - Pages
* Can be found at...

Type Works - Person
* Portrayed who...

Works - Type_Works
* Can be identified as...

Work - Location_General
* Was located at...

Work - Location_Specific
* Was located specifically at...

> Location_Specific - Type_Building
> > * Was known as a...

---------------------

Pages - Type_Pages
* Is identifiable as...

------------------------

## Schéma
![Relations-Vasari drawio](https://github.com/user-attachments/assets/ae808e70-7f48-4082-85f5-a08d0498e53b)





