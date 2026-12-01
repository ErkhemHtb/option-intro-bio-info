# Classification de phrases d'articles médicaux

Projet de l'option intro à la bio-informatique, fait avec Victor Michel.

Chaque phrase d'un résumé d'article PubMed est classée selon son rôle (`BACKGROUND`, `METHODS`, `RESULTS`, ...).

Deux approches comparées dans `projetbioinfo.ipynb` :

1. sac de mots TF-IDF + régression logistique
2. embeddings pré-entraînés BioWordVec (moyenne des vecteurs de mots) + régression logistique

Le rapport est dans `rapport projet.pdf`, et le notebook exporté dans `projetbioinfo.pdf` / `.html`.

Pour relancer la 2e approche, il faut télécharger `BioWordVec_PubMed_MIMICIII_d200.vec.bin` (non inclus, trop gros) ainsi que `train.txt`.
