# Ce que le monde écoute : analyse des classements Spotify (2017-2021)

Projet final du cours *Programming for Data Science* (ESILV).
On applique le processus KDD (Knowledge Discovery in Databases) à un dataset multidimensionnel :
les classements quotidiens de Spotify dans près de 70 pays, de 2017 à 2021.

## Équipe

| Membre | Rôle |
|---|---|
| Adrian Bernard (chef d'équipe) | clustering musical des pays, carte, dashboard |
| Chandra Sukumar | chargement, exploration, requête de regroupement, dépôt GitHub |
| Nesrine Aissa | motifs fréquents, prévision |

## Données

| Dataset | Source | Dans le dépôt ? |
|---|---|---|
| Spotify Charts (`charts.csv`, 3,5 Go) | [Kaggle – dhruvildave/spotify-charts](https://www.kaggle.com/datasets/dhruvildave/spotify-charts) | Non (trop lourd) |
| Natural Earth Admin 0 Countries (1:50m) | [naturalearthdata.com](https://www.naturalearthdata.com/downloads/50m-cultural-vectors/) (domaine public) | Oui, `data/external/` |

Les trois dimensions du dataset :
- **temporelle** : la date du classement (journalière) ;
- **spatiale** : le pays, complété par les coordonnées et la population de Natural Earth ;
- **analytique** : rang, nombre d'écoutes, tendance, titre, artiste.

## Lancer le projet

1. Installer les librairies :
   ```
   pip install -r requirements.txt
   ```
2. Télécharger le dataset depuis Kaggle (bouton *Download*, environ 1 Go zippé) et placer `charts.csv`
   dans `data/raw/charts.csv`.
3. Ouvrir `Bernard_notebook.ipynb` et tout exécuter.
   Au premier lancement, le CSV est converti en Parquet (`data/processed/`, 3 à 4 minutes).
   Les lancements suivants relisent directement le Parquet.

## Organisation du dépôt

```
Bernard_notebook.ipynb     notebook du projet : fonctions + programme principal
Bernard_dashboard.html     copie statique du dashboard
Bernard_slides.pdf         slides de la présentation
data/
  raw/                     charts.csv (non versionné)
  processed/               charts.parquet, créé par le notebook (non versionné)
  external/                second dataset : Natural Earth + table des pays extraite
results/                   résultats exportés par le notebook (CSV)
```

## Ce que fait le notebook

| Étape | Contenu |
|---|---|
| Exploration | dimensions, types, valeurs manquantes et plages de valeurs de chaque colonne |
| Requête 1 – regroupement | les 10 artistes les plus écoutés dans le monde, année par année |
| Second dataset | écoutes quotidiennes du Top 200 pour 1 000 habitants, par pays |
| Requête 2 – motifs fréquents | FP-Growth : quels pays partagent les mêmes tubes (règles d'association pays → pays) |
| Requête 3 – temporelle | prévision des écoutes mondiales hebdomadaires avec STL + ARIMA, comparée à une méthode naïve |
| Requête 4 – spatiale | K-means sur le profil musical des pays, carte des groupes, comparaison avec un DBSCAN géographique |
| Dashboard | application Dash (un onglet par requête) et copie statique `Bernard_dashboard.html` |

## Dashboard

- **Version interactive** : elle se lance à la fin du programme principal du notebook
  (http://127.0.0.1:8050 ; dans Jupyter, elle s'affiche sous la cellule).
  Pour exécuter le notebook sans lancer le serveur, définir la variable d'environnement `RUN_DASHBOARD=0`.
- **Version statique** : `Bernard_dashboard.html`, à ouvrir dans un navigateur. Les graphiques marchent hors
  ligne ; seul le fond des cartes demande une connexion Internet.
