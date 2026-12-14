# ₿ Crypto Website Automation

Ce projet consiste à automatiser la collecte de données depuis un site de cryptomonnaies afin d’analyser l’évolution du marché et de suivre les performances des actifs.

Il met en pratique le **web scraping**, l’**automatisation de tâches** et l’**analyse de données** en Python.


## 📁 Structure du Projet

```
crypto-website-automation/
├── .gitattributes
├── Crypto Website Automation.ipynb
├── Crypto Website Automation.pdf
├── LICENSE
├── README.md
├── data/
│   └── API.csv
└── streamlit/
    ├── .streamlit/
    │   └── secrets.toml
    ├── app.py
    └── requirements.txt

```


## 🛠️ Technologies Utilisées

* **Python**
* **BeautifulSoup** (web scraping)
* **Requests** (requêtes HTTP)
* **Pandas** (analyse de données)
* **Datetime** (gestion du temps)
* **Jupyter Notebook**


## 🎯 Objectifs du Projet

- ✔️ Extraire des données depuis un site de cryptomonnaies
- ✔️ Automatiser la collecte de données
- ✔️ Stocker les données dans un fichier exploitable
- ✔️ Suivre l’évolution des prix et tendances
- ✔️ Préparer les données pour analyse


## 🔍 Données Collectées

Le script permet de récupérer des informations telles que :

* Nom de la cryptomonnaie
* Prix
* Variation (%)
* Volume ou market cap (selon implémentation)
* Date de collecte


## ⚙️ Fonctionnement

1. Envoi d’une requête HTTP vers le site cible
2. Parsing du HTML avec **BeautifulSoup**
3. Extraction des données pertinentes
4. Nettoyage et structuration des données
5. Sauvegarde dans un fichier CSV
6. Automatisation possible pour suivi continu


## 📊 Analyse des Données

Une fois les données collectées :

* Création de DataFrames avec **Pandas**
* Analyse des tendances
* Tri et filtrage des cryptos
* Comparaison des performances


## ▶️ Comment Exécuter le Projet

1. Installer les dépendances :

```bash
pip install requests beautifulsoup4 pandas
```

2. Lancer le notebook :

```bash
jupyter notebook
```

3. Ouvrir :

```bash
Crypto Website Automation.ipynb
```


## ⚠️ Bonnes Pratiques

* Respecter les conditions d’utilisation des sites
* Limiter la fréquence des requêtes
* Utiliser des headers (User-Agent)
* Éviter le scraping intensif


## 📈 Améliorations Possibles

* Automatisation avec planification (cron / scheduler)
* Visualisation des données (matplotlib, seaborn)
* Alertes sur variations de prix
* Intégration avec une API crypto (plus fiable que scraping)
* Dashboard interactif


## 💡 Compétences Démontrées

- ✔️ Web Scraping
- ✔️ Automatisation Python
- ✔️ Manipulation de données avec Pandas
- ✔️ Analyse de données
- ✔️ Structuration de datasets
- ✔️ Data tracking


## 👤 Auteur

**Alex Alkhatib**
Ingénieur en Intelligence Artificielle — Passionné par la Data et l’automatisation.


## 📄 Licence

MIT License — Copyright (c) 2026 Alex Alkhatib
