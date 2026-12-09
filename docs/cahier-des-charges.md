# Cahier des charges

## La question
Quels logements sans DPE valide le directeur du patrimoine de ce bailleur doit-il faire diagnostiquer en priorité, pour repérer ceux qui seront interdits à la location en 2028 ou 2034, sans diagnostics inutiles ?
## 1. La décision

## 2. La cible
Passoire_2034 = 1 si l'étiquette DPE est E, F ou G ;
Passoire_2028 = 1 si l'étiquette DPE est F ou G ;
Calculées à partir de la colonne « Etiquette DPE Energie » du RPLS, pour les DPE réalisés depuis juillet 2021 (méthode actuelle) ;
Prédite quand on fixe l'ordre des diagnostics ; 
Connue une fois le DPE réalisé ; 
Ne capture ni la consommation réelle, ni les travaux faits après le diagnostic.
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
pas dans le modèle car elles n'existent qu'une fois le DPE réalisé ; ce serait trompeir que le modèle s'entraîne avec car les logements à prédire n'ont pas d'étiquette GES ni de date de DPE valides. « Date du DPE »
sert seulement à choisir les logements d'apprentissage.
Personnes protégées : les ménages en QPV (colonne « Situation en QPV -
Code »), les plus modestes. On vérifie que le modèle trouve autant de
passoires en QPV qu'ailleurs, pour ne pas les reléguer en fin de liste.
Signé : le directeur du patrimoine, qui peut suspendre l'outil.

## 5. Les données
- Source : RPLS 2025, Répertoire des logements locatifs des bailleurs
sociaux via Opendatasoft :
https://public.opendatasoft.com/explore/assets/repertoire-logements-locatifs-bailleurs-sociaux-2025/
- Licence : Licence Ouverte (Etalab)
- Période : état du parc au 1er janvier 2025 ; 5 416 826 logements,
75 colonnes ; DPE récents datés de juillet 2021 à décembre 2024, ce qui
permet une coupe par date.
- Manque : le mode de chauffage, l'isolation, le
nom du bailleur
- Trou : la date « 1900-01 » vaut absence de DPE ; aucun DPE
récent en outre-mer (exclu, 3,5 % du parc)  
- Biais : DPE récents inégalement répartis (41 % des logements en PACA, 68 % en Normandie).

## 6. Le plan

## Qui nous sommes

### La persona

### Les vraies personnes
