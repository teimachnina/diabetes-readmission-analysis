# Réadmission hospitalière après un séjour pour diabète

Analyse exploratoire du jeu de données « Diabetes 130-US Hospitals » : préparation des dossiers, classification des réadmissions dans les 30 jours et segmentation par K-means avec PySpark.

## Ce que fait le notebook

Le notebook `diabetes_readmission_analysis.ipynb` :

1. charge le fichier CSV fourni séparément et vérifie les colonnes attendues ;
2. écarte `weight`, `medical_specialty` et `payer_code`, puis définit la cible comme une réadmission indiquée par `<30` dans la colonne `readmitted` ;
3. sépare les données par patient — les séjours d'une même personne ne peuvent donc pas se retrouver à la fois dans l'entraînement et le test ;
4. ajuste l'imputation, l'encodage et la mise à l'échelle sur les seules données d'entraînement ;
5. entraîne une régression logistique et rapporte l'aire sous les courbes ROC et précision-rappel, ainsi que le F1 ;
6. ajuste un modèle K-means et résume la taille de ses groupes.

Les résultats sont calculés à l'exécution ; aucune performance n'est annoncée à l'avance. La segmentation est exploratoire et ne constitue pas un diagnostic ni une recommandation de soins.

## Données

Le jeu de données n'est pas inclus dans ce dépôt. Téléchargez `diabetic_data.csv` depuis la fiche officielle de l'[UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008), puis placez-le dans `data/diabetic_data.csv`.

La fiche UCI décrit des dossiers hospitaliers historiques (1999–2008) et signale la présence d'attributs démographiques sensibles. Ne publiez pas de copies de données, d'extraits de dossiers ou de résultats qui permettraient d'identifier une personne. Les données ne sont volontairement pas versionnées ici.

## Exécution

Prérequis : Python 3.9 ou ultérieur, Java 17 ou ultérieur, et un environnement compatible avec PySpark 4.0.1.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab
```

Ouvrez `diabetes_readmission_analysis.ipynb` et exécutez les cellules dans l'ordre. Le notebook cherche le fichier de données dans `data/diabetic_data.csv` relativement au répertoire du projet.

## Limites d'interprétation

- La cible reflète le codage du jeu UCI (`<30` contre les autres valeurs), pas une définition clinique validée.
- Les données sont anciennes, proviennent de 130 établissements américains et ne représentent pas nécessairement d'autres populations ou pratiques actuelles.
- Les scores dépendent de la préparation, du découpage et des paramètres retenus. Ils ne démontrent ni causalité ni aptitude à l'usage clinique.
- Les attributs démographiques appellent une évaluation explicite des biais avant toute utilisation réelle.
