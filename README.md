# Analyses-ventes
Analyse Statistique des Ventes et Comportement Client (Librairie en ligne)
Voici une proposition de fichier **README.md** complet, scannable et professionnel pour le projet d'analyse des ventes de la librairie **Lapage**. Il intègre la dimension technique, le nettoyage des données et la posture de conseil stratégique attendue face au CODIR.

---

# 📝 README.md

# Lapage — Analyse Exploratoire des Ventes En Ligne & Corrélations Clients (Librairie)

## 📌 Présentation du Projet

**Lapage** est une librairie historiquement physique qui a opéré sa transformation digitale il y a deux ans en ouvrant un site de commerce électronique. Face au succès grandissant du catalogue en ligne, l'équipe Marketing — composée d'Annabelle (responsable Marketing) et de Julie (Business Intelligence Analyst) — souhaite faire un point global sur l'activité.

En tant que Data Analyst, la mission consiste à auditer la base de données transactionnelle, calculer les indicateurs clés de performance (KPI) et analyser le comportement de la clientèle en ligne. Ce travail de synthèse fournira des orientations stratégiques (offres ciblées, adaptation des prix, segmentation) à Sylvain, le nouveau responsable commercial, lors d'une restitution synthétique de 15 minutes devant le Comité de Direction (CODIR).

---

## 🎯 Objectifs & Phases du Projet

### Phase 1 : Nettoyage & Préparation des Données

* **Data Cleaning (Optionnel mais recommandé) :** Traitement des anomalies, détection des doublons, gestion des dates et cohérence des types.
* **Jointures :** Consolidation des fichiers clients, produits et ventes pour obtenir une table maîtresse exploitable.

### Phase 2 : Analyse des Indicateurs de Ventes (Demande d'Annabelle)

* **KPIs Globaux :** Chiffre d'affaires global, évolution des ventes dans le temps (utilisation de moyennes mobiles pour lisser la tendance).
* **Analyse Produits :** Identification des tops/flops références, répartition du CA par catégorie de livres.
* **Analyse de Concentration :** Application de la courbe de Lorenz et calcul de l'indice de Gini pour mesurer l'égalité ou la concentration des ventes de produits.

### Phase 3 : Analyse du Comportement Client & Corrélations (Demande de Julie)

* **Analyses Bivariées :** Étude des relations entre le profil sociodémographique des clients et leurs habitudes d'achat.
* **Tests Statistiques & Corrélations :**
* *Genre vs Catégorie de livres achetés* (Test de $\chi^2$ d'indépendance).
* *Âge vs Montant total des achats* (Coefficient de corrélation de Pearson/Spearman).
* *Âge vs Fréquence d'achat* (Fréquence mensuelle ou panier moyen).
* *Âge vs Taille du panier moyen*.



---

## 📁 Structure des Données sources

Le jeu de données se divise en 3 fichiers principaux (période couvrant les 2 ans d'activité du site) :

* `customers.csv` : Référentiel des clients (Identifiant unique `client_id`, sexe, année de naissance).
* `products.csv` : Catalogue des produits (Identifiant unique `id_prod`, prix unitaire, catégorie).
* `transactions.csv` : Journal des ventes en ligne (Identifiant de session, `id_prod`, `client_id`, date de la transaction).

---

## 🛠️ Stack Technique

* **Langage Principal :** **Python** (ou **R** selon votre choix final).
* **Manipulation de Données :** `Pandas`, `NumPy`.
* **Analyse Statistique :** `SciPy.stats` (pour les tests de $\chi^2$ et de corrélation), `Statsmodels`.
* **Visualisation (Dataviz) :** `Matplotlib`, `Seaborn` (Courbe de Lorenz, Boxplots, Graphiques de tendances).
* **Environnement :** Jupyter Notebook (`.ipynb`).

---

## 📉 Focus Méthodologique & Tests Statistiques

Pour répondre aux questions de Sylvain (CODIR) et de Julie (BI), les choix méthodologiques suivants sont appliqués :

* **Moyenne Mobile :** Utilisée pour lisser les variations saisonnières à court terme (ex: pics de ventes le week-end) et faire ressortir la tendance de fond du chiffre d'affaires sur les deux ans.
* **Test du Chi-Deux ($\chi^2$) :** Sélectionné pour croiser deux variables qualitatives (Genre et Catégorie de livre). Il permet de valider si un genre est statistiquement plus enclin à acheter une catégorie spécifique de livres.
* **Anova ou Corrélation :** Choix des coefficients (Pearson pour les relations linéaires ou Spearman si non-linéaires) pour comprendre l'impact de l'âge sur le volume financier généré.

---

## 🚀 Structure des Livrables

Le projet est packagé sous la forme d'une archive `Titre_du_projet_Nom_Prénom.zip` contenant :

1. **Le Notebook d'Analyse :** `Nom_Prénom_1_notebook_mmaaaa.ipynb` – Code source commenté et documenté regroupant le nettoyage, les calculs de KPI et les tests statistiques.
2. **Le Support de Présentation CODIR :** `Nom_Prénom_1_support_mmaaaa.pdf/.pptx` – Support de 15 minutes maximum, vulgarisé, sans jargon technique superflu, orienté vers la prise de décision stratégique.

---

## 👥 Équipe Projet

* **Annabelle** : Responsable Marketing (Cadrage macro et indicateurs de performance).
* **Julie** : Business Intelligence Analyst (Supervision de l'analyse comportementale et statistique).
* **Sylvain** : Responsable Commercial / Sponsor CODIR (Destinataire final des préconisations business).
* **Moi** : Data Analyst en charge de l'étude de bout en bout.
