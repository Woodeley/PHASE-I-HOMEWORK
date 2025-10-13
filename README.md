#  Project Woodeley — Phase 1

##  Présentation du projet

Dans le cadre de sa stratégie de diversification, l’entreprise **Woodeley** envisage d’investir dans le **secteur aéronautique**.
Afin de minimiser les risques liés à cette nouvelle activité, une **analyse de données** a été menée pour **identifier les avions les plus sûrs et les plus fiables**.

L’objectif de cette première phase est de :

* Explorer et nettoyer la base de données `AviationData.csv`
* Identifier les variables pertinentes pour l’étude
* Réaliser une première analyse descriptive et visuelle des accidents aériens

---

##  Objectifs spécifiques

1. Charger et explorer le jeu de données (dimensions, types de variables, valeurs manquantes, doublons).
2. Nettoyer les données : suppression des colonnes/lignes incomplètes et des doublons.
3. Créer des variables dérivées pertinentes (ex. `MakeModel`, `Year`, `Decade`).
4. Réaliser une **analyse exploratoire (EDA)** sur :

   * La répartition des accidents par type de moteur
   * Le niveau de dommages selon le type de moteur
   * L’évolution des accidents par décennie

---

##  Technologies utilisées

* **Python**
* **Pandas** : manipulation des données
* **NumPy** : traitement numérique
* **Matplotlib** et **Seaborn** : visualisation graphique

---

## Étapes principales

### 1. Importation et inspection des données

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

df = pd.read_csv('AviationData.csv', encoding='ISO-8859-1', low_memory=False)
df.info()
```

### 2. Nettoyage des données

* Suppression des colonnes avec plus de 50 % de valeurs manquantes
* Élimination des doublons
* Conversion des formats (`Event.Date` → datetime, `Total.Fatal.Injuries` → numérique)

### 3. Création de nouvelles variables

```python
df['MakeModel'] = df['Make'].astype(str).str.strip() + " " + df['Model'].astype(str).str.strip()
df['Year'] = pd.to_datetime(df['Event.Date'], errors='coerce').dt.year
df['Decade'] = (df['Year'] // 10) * 10
```

### 4. Visualisation

####  Relation entre type de moteur et niveau de dommages

```python
sns.countplot(data=df, x='Engine.Type', hue='Aircraft.damage')
```

#### Nombre d’accidents par type de moteur spécifique

```python
types_moteur_cibles = ['Electric', 'Geared Turbofan', 'UNK']
df_filtre = df[df['Engine.Type'].isin(types_moteur_cibles)]
sns.barplot(x=df_filtre['Engine.Type'].value_counts().index,
            y=df_filtre['Engine.Type'].value_counts().values)
```

####  Nombre d’accidents par décennie

```python
moyenne_par_decennie = df['Decade'].value_counts().sort_index()
moyenne_par_decennie.plot(kind='bar', color='lightseagreen')
```

---

## Interprétation des résultats

* Les **types de moteurs "Electric" et "Geared Turbofan"** affichent un **faible nombre d’accidents**, indiquant une meilleure fiabilité.
* Le **nombre d’accidents a fortement diminué après les années 2000**, témoignant d’une amélioration globale de la sécurité aérienne.
* Toutefois, il est recommandé de compléter l’analyse avec d’autres variables (âge de l’appareil, conditions météorologiques, maintenance).

---

## Conclusion

Cette première phase du projet a permis :

* D’établir une **base de données propre et exploitable**,
* De dégager des **tendances significatives sur la sécurité aérienne**,
* Et de préparer le terrain pour une **analyse approfondie dans la phase 2**, centrée sur la fiabilité et la performance des modèles d’avions.

---

## Etudiant

**Don-Woodeley Victor**
Bootcamp Data Science & IA — 📅 *Phase 1 – Août 2025*

---

Souhaites-tu que je te le mette directement au **format `.md`** (prêt à déposer sur GitHub) ?
