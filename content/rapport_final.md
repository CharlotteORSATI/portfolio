# Rapport final 

***Constructibilité d'une zone Alpine selon différents paramètres et comparaison avec la réalité sur le terrain.***

## I. Contexte et objectifs 

### I.A. Question de recherche 
Quelle est la couverture bâtimentaire d'une zone sous contrainte (risques naturels, espaces protégés) par rapport à la règlementation d'urbanisme ? Quel est le devenir des bâtiments dans ces différentes zones en cas d'événement naturel ?

### I.B. Contexte et intérêt 
Dans les vallées alpines, les terrains constructibles sont rares de part la topographie. Aussi, les pressions de logements et tourismes sont fortement contraintes lorsqu'elles sont topographiquement possible par les enjeux de protections de la nature et la sécurité vis à vis des risques naturels. 
Produire une classification des zones bâties mais exposées à des risques ou bien sur des zones d'enjeux de protection pourrait ainsi permettre d'anticiper les constructions futures dans le cadre de la délocalisation de certains logements en cas d'événement ou d'évolution des lois de protection et de rénovation. Ce travail est ainsi un travail d'anticipation de l'aménagement du territoire pour déterminer les zones qui pourraient potentiellement accueillir bien plus de logement qu'actuellement de part les contraintes environnementales.  

### I.C. Hypothèses 
1) La probabilité qu'un terrain soit constructible augmente quand la pente diminue
2) Elle est quasi nulle dans les zones protégées et à risques
3) Elle augmente près des routes et des zones déjà urbanisées
4) Il existe des zones construites dans des zones protégées et/ou à risque

## II. Méthodologie 
### II.A Géodonnées 
- **Éléments de terrain**

| Donnée | Nom de la couche | Fournisseur | Type | Lien | Date | Système de coordonnées | Echelle | Précision | rôle |
|--|---|---|---|---|---|---|---|---|---|
| Limites communales | COMMUNE | IGN | Vecteur (Polygones) | [Lien](https://cartes.gouv.fr/rechercher-une-donnee/dataset/IGNF_BD-TOPO#error=login_required&state=dd74e802-edef-47b4-b423-e3d3d15298dc&iss=https://sso.geopf.fr/realms/geoplateforme)| Septembre 2026 | RGF93/Lambert-93 (EPSG:2154) | Départementale | ≈ 2 m | Variable explicative |
| Routes | TRONCON_DE_ROUTE | IGN | Vecteur (Polygones) | [Lien](https://cartes.gouv.fr/rechercher-une-donnee/dataset/IGNF_BD-TOPO#error=login_required&state=dd74e802-edef-47b4-b423-e3d3d15298dc&iss=https://sso.geopf.fr/realms/geoplateforme)| Septembre 2026 | RGF93/Lambert-93 (EPSG:2154) | Départementale | ≈ 2 m |Variable explicative |
| Chemin de fer | TRONCON_DE_VOIE_FERREE | IGN | Vecteur (Polygones) | [Lien](https://cartes.gouv.fr/rechercher-une-donnee/dataset/IGNF_BD-TOPO#error=login_required&state=dd74e802-edef-47b4-b423-e3d3d15298dc&iss=https://sso.geopf.fr/realms/geoplateforme)| Septembre 2026 | RGF93/Lambert-93 (EPSG:2154) | Départementale | ≈ 2 m | Variable explicative |
| Bâtiments | BATIMENT | IGN | Vecteur (Polygones) | [Lien](https://cartes.gouv.fr/rechercher-une-donnee/dataset/IGNF_BD-TOPO#error=login_required&state=dd74e802-edef-47b4-b423-e3d3d15298dc&iss=https://sso.geopf.fr/realms/geoplateforme)| Septembre 2026 | RGF93/Lambert-93 (EPSG:2154) | Départementale | ≈ 2 m | Variable explicative |
| Topographie | BD ALTI | IGN | Raster | Lien | Décembre 2026 | RGF93/Lambert-93 (EPSG:2154) | Carré de 5 km couvrant le département. Pour limiter la lourdeur du traitement sous QGIS, sélection des Raster utiles en amont manuellement (Mon ordinateur est ancien)  | ≈ 2 m | Variable explicative |
| Zonage urbanisme | PLU | DDT de la Savoie | Vecteur (Polygones) | [Lien](https://www.data.gouv.fr/datasets/plu-zonages-savoie) | Novembre 2022 | RGF93/Lambert-93 (EPSG:2154) | Départementale | ≈ 2 m | Variable à expliquer |



- **Risques Naturels**
  
| Donnée | Nom de la couche | Fournisseur | Type | Lien | Date | Système de coordonnées | Echelle | Précision | rôle |
|--|---|---|---|---|---|---|---|---|---|
| PPR Minier de Savoie | PPRMi | DDT de la Savoie | Vecteur (Polygones) | [Lien](https://www.data.gouv.fr/datasets/pprm-zonage-reglementaire-ppr-minier-de-savoie-1) | Juin 2026 | RGF93/Lambert-93 (EPSG:2154) | Départementale | ≈ 2 m | Variable explicative |
| PPR Inondation de Savoie | PPRI | DDT de la Savoie | Vecteur (Polygones) | [Lien](https://www.data.gouv.fr/datasets/ppri-zonage-reglementaire-ppr-inondation-de-savoie-1) | Juin 2026 | RGF93/Lambert-93 (EPSG:2154) | Départementale | ≈ 2 m | Variable explicative |
| PPRN Montagne de Savoie | PPRMo | DDT de la Savoie | Vecteur (Polygones) | [Lien](https://www.data.gouv.fr/datasets/pprn-zonage-reglementaire-ppr-montagne-de-savoie-2) | Juin 2026 | RGF93/Lambert-93 (EPSG:2154) | Départementale | ≈ 2 m | Variable explicative |

*-> Il manque certaines données notamment sur les risques technologiques et d'autres risques naturels qui ne sont pas disponibles mais devraient être rajoutées si utilisation réelle de ce travail.*

- **Zones protégées**

| Donnée | Nom de la couche | Fournisseur | Type | Lien | Date | Système de coordonnées | Echelle | Précision | rôle |
|--|---|---|---|---|---|---|---|---|---|
| Réserves Naturelles | RN | DDT de la Savoie | Vecteur (Polygones) | [Lien](https://www.data.gouv.fr/datasets/servitude-ac3-s-relative-aux-reserves-naturelles-et-perimetres-de-protection-savoie-1) | mars 2019 | RGF93/Lambert-93 (EPSG:2154) | Départementale | ≈ 2 m | Variable explicative |
| Zones Humides | ZH | DDT de la Savoie | Vecteur (Polygones) | [Lien](https://www.data.gouv.fr/datasets/zones-humides-version-v3-savoie) | mai 2020 | RGF93/Lambert-93 (EPSG:2154) | Départementale | ≈ 2 m | Variable explicative |
| Espaces Boisés Classés | EBC | DDT de la Savoie | Vecteur (Polygones) | [Lien](https://www.data.gouv.fr/datasets/espace-boise-classe-de-savoie-1)| Janvier 2017 | RGF93/Lambert-93 (EPSG:2154) | Départementale | ≈ 2 m | Variable explicative |

### II.B Chaîne de pré-traitement 
Le périmètre d'étude est la commune de Saint Jean de Maurienne en Savoie. C'est une commune avec une topographie variable et présentant au moins deux contraintes de Risques Naturels/Zone protégée.

- Nous considérons dans le PLU, les zones A, AN, Ah , Nh et Nd comme non constructibles.
- Les zones protégées sont inconstructibles par définition.
- Les Zones de risques naturels sont évaluée selon leur définition avec l'attribut TYPEREG donné, comme inconstructible, avec prescription ou constructible. Les distinctions sont ainsi prises en compte dans le modeleur pour dissocier ses différentes variables en deux couches des risques.
- 


## III. Résultats

### III.A Régression spatialisée

### III.B Incertitudes 

## IV. Données et métadonnées 
Le projet est consultable via le lien suivant [Projet empaqueté]()


