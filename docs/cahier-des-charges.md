# Cahier des charges

## La question
Quels logements sans DPE valide le directeur du patrimoine de ce bailleur doit-il faire diagnostiquer en priorité, pour repérer ceux qui seront interdits à la location en 2028 ou 2034, sans diagnostics inutiles ?

## 1. La décision
- Qui : le directeur du patrimoine du bailleur, quand il établit son
  programme de diagnostics avec un budget limité.
- Quoi : pour chaque logement sans DPE valide, le faire diagnostiquer en
  priorité, ou plus tard.
- Agir pour rien : diagnostiquer en priorité un logement sans risque,
  environ 150 € dépensés (prix du diagnostic) au lieu d'un logement à risque.
- Ne pas agir à temps : une passoire découverte trop tard ne peut plus
  être relouée. Par exemple, il est interdit de louer une passoire 2028 dès 2028, soit une perte d'environ 4 900 € de loyer par an (6,76 €/m²,
  60 m²), plus des travaux en urgence.
## 2. La cible
- passoire_2034 = 1 si l'étiquette DPE est E, F ou G ;
passoire_2028 = 1 si l'étiquette DPE est F ou G ;
- Calculées à partir de la colonne « Etiquette DPE Energie » du RPLS, pour les DPE réalisés depuis juillet 2021 (méthode actuelle) ;
- Prédite quand on fixe l'ordre des diagnostics ; 
- Connue une fois le DPE réalisé ; 
- Ne capture ni la consommation réelle, ni les travaux faits après le diagnostic.
## 3. La métrique
Pour le directeur du patrimoine : part des vraies passoires trouvées en
faisant diagnostiquer d'abord les 10 % de logements classés les plus à
risque. 
Seuil d'utilité :
- sans rien faire (ordre quelconque), ces 10 % de diagnostics trouvent
  10 % des passoires, pour 2028 comme pour 2034 ;
- avec la règle simple « les logements les plus anciens d'abord », ils trouvent 31 %
  des passoires 2028 et 23 % des passoires 2034 ;
- le modèle n'est utile que s'il fait mieux que cette règle.
Pour le modèle : PR-AUC, calculée sur la validation, adaptée aux classes rares (3 % de passoires 2028, 13 % de passoires 2034).

## 4. Les garde-fous
Variables interdites : aucune donnée sur les locataires (le RPLS décrit
des logements : pas de variable protégée, pas de donnée nominative).
Fuites : les colonnes « Etiquette DPE GES » et « Date du DPE » n'entrent
pas dans le modèle car elles n'existent qu'une fois le DPE réalisé ; ce serait trompeur que le modèle s'entraîne avec car les logements à prédire n'ont pas d'étiquette GES ni de date de DPE valides. « Date du DPE »
sert seulement à choisir les logements d'apprentissage.
Personnes protégées : les ménages en QPV (colonne « Situation en QPV -
Code »), les plus modestes. On vérifie que le modèle trouve autant de
passoires en QPV qu'ailleurs, pour ne pas les reléguer en fin de liste.
Signé : le directeur du patrimoine, qui peut suspendre l'outil.

## 5. Les données
- Source : RPLS 2025, Répertoire des logements locatifs des bailleurs
sociaux via Opendatasoft :
https://public.opendatasoft.com/explore/assets/repertoire-logements-locatifs-bailleurs-sociaux-2025/
- Licence : Licence Ouverte (Etalab), réutilisation libre, avec mention de la source.
- Période : état du parc au 1er janvier 2025 ; 5 416 826 logements,
75 colonnes ; DPE récents datés de juillet 2021 à décembre 2024, ce qui
permet une coupe par date.
- Manque : le mode de chauffage, l'isolation, le
nom du bailleur
- Trou : la date « 1900-01 » vaut absence de DPE ; aucun DPE
récent en outre-mer (exclu, 3,5 % du parc)  
- Biais : DPE récents inégalement répartis (41 % des logements en PACA, 68 % en Normandie).

## 6. Le plan
Naïf : Naïf : diagnostiquer d'abord les 10 % de logements les plus anciens (31 % des passoires 2028 et 23 % des passoires 2034 trouvées).

Meilleur : régression logistique sur les caractéristiques du logement et sa localisation (jalon 2).

Lourd : gradient boosting (LightGBM), pour vérifier si la complexité paie.

Jalons : 16 décembre : ce cahier des charges ; 29 janvier : pipeline de nettoyage, cibles construites, logistique contre la règle naïve (part de passoires trouvées avec 10% de diagnostics, PR-AUC) ; veille de la soutenance : LightGBM, calibration, audit des garde-fous et liste priorisée, avec la simulation du gain pour plusieurs budgets.

Rôles : Données, Modèle, Revue. À deux, celui qui ne tient pas le modèle tient les données et relit le travail de l'autre ; les rôles s'échangent à chaque jalon.

| Jalon | Données | Modèle | Revue |
| --- | --- | --- | --- |
| 16 décembre | Mohamed | Mekki | Mohamed |
| 29 janvier | Mekki | Mohamed | Mekki |
| Soutenance | Mohamed | Mekki | Mohamed |

## Qui nous sommes

### La persona
Isotherme Data Conseil, cabinet de conseil en données. Il est mandaté par la direction du patrimoine d'Habitat Horizon, un bailleur social, pour lui fournir un outil d'aide à la planification des diagnostics : la liste priorisée des logements à diagnostiquer, et la méthode pour la mettre à jour chaque année. Notre interlocuteur et signataire est le directeur du patrimoine du bailleur. C'est lui qui valide le seuil, le budget de diagnostics et les garde-fous, et qui décide d'utiliser ou non la liste.
### Les vraies personnes
Mohamed Sahraoui : Après trois ans de classes préparatoires MPSI/MP au lycée Carnot de Dijon, je suis en cycle ingénieur à Centrale Méditerranée depuis 2024, en spécialisation data. J'ai fait un stage de recherche de février à juin 2026 à l'Université de Malaya, en Malaisie, sur le suivi des inondations par imagerie satellite, où j'ai travaillé sur des données spatiales. J'ai aussi mené un projet de deep learning en imagerie médicale. Je vise le métier de data scientist. J'ai choisi cette filière appliquer la data à des décisions concrètes en entreprise, plutôt que de faire de la recherche qui m'intéresse moins, entre autre. Centres d'intérêt : sport, cinéma, jeux vidéos.

Mekki CAPDEVIELLE : Après deux ans de classes préparatoires MPSI/PSI au lycée Albert Schweitzer, Le Raincy. Je suis en cycle ingénieur à Centrale Méditerranée depuis 2024. Actuellement en 3e et dernière année à Centrale, j'ai choisi de me spécialiser en data. J'ai choisi cette filière afin d'apprendre à manipuler de la data pour la rendre exploitable et pouvoir l'appliquer à des décisions précises et concrètes, plutôt que faire de la théorie. Le semestre dernier, j'ai réalisé un stage de recherche de février à juin 2026 ç l'Universiti Malaya, Kuala Lumpur, portant sur la modélisation épidémiologique : mettre en place des modèles de propagation de maladie pour orienter les politiques publiques. Enfin, cette année, je suis en alternance à la DARES, service statistique du Ministère du Travail, où je travaille en tant qu'apprenti Data Scientist sur une base de données nationales recensant les offres d'emplois en lignes, pour en tirer des dynamiques, des observations, des études. Je vise le métier de Data Scientist. Centres d'intérêt : football, jeux vidéos.
