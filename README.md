# 🔍 TP5 – Système de Recherche d'Information (SRI)

> Mini-projet – Département Informatique  
> Matière : Techniques d'Indexation  
> Date : Avril 2026

---

## 📁 Structure du projet

```
TP5_MINI_PROJET/
│
├── indexation/
│   ├── __init__.py
│   ├── extracteur.py        # Extraction du texte brut (PDF, TXT, HTML, DOCX)
│   ├── preprocesseur.py     # Nettoyage du texte (stopwords, stemming, tokenisation)
│   └── indexeur.py          # Construction de l'index TF-IDF
│
├── modeles/
│   ├── __init__.py
│   ├── booleen_classique.py # Modèle booléen : ET, OU, NON
│   ├── booleen_etendu.py    # Modèle booléen étendu : p-norm (p=2)
│   ├── flou_lukasiewicz.py  # Modèle flou : opérateurs de Lukasiewicz
│   ├── flou_kraft.py        # Modèle flou : min-max de Kraft
│   └── vectoriel.py         # Modèle vectoriel : Cosinus, Dice, Jaccard, Overlap, Euclidienne, Produit scalaire
│
├── interface/
│   ├── __init__.py
│   └── app.py               # Interface graphique Tkinter
│
├── collections/             # Vos documents (PDF, DOCX, TXT, HTML) — min. 40 fichiers
│
├── main.py                  # Point d'entrée principal
└── README.md                # Ce fichier
```

---

## ⚙️ Prérequis et installation

### Python requis
- Python 3.8 ou supérieur

### Installer les dépendances

Ouvrez le **Terminal** dans PyCharm et exécutez :

```bash
pip install PyPDF2 python-docx nltk beautifulsoup4
```

### Télécharger les ressources NLTK (une seule fois)

```bash
python -c "import nltk; nltk.download('stopwords'); nltk.download('punkt')"
```

---

## ▶️ Lancement du programme

### Depuis PyCharm

1. Ouvrez le projet : `File → Open → dossier TP5_MINI_PROJET`
2. Ajoutez vos documents dans le dossier `collections/`
3. Faites un clic droit sur `main.py` → **Run 'main'**

### Depuis le terminal

```bash
cd TP5_MINI_PROJET
python main.py
```

> **Note :** L'indexation se lance automatiquement au démarrage. Plus vous avez de documents, plus elle prend de temps (normal).

---

## 📄 Collection de documents

Le dossier `collections/` doit contenir **au minimum 40 documents** répartis en 4 types :

| Type    | Extension       | Bibliothèque utilisée  |
|---------|-----------------|------------------------|
| PDF     | `.pdf`          | PyPDF2                 |
| Word    | `.docx`         | python-docx            |
| Texte   | `.txt`          | built-in Python        |
| Web     | `.html` / `.htm`| BeautifulSoup4         |

Vous pouvez utiliser des cours, articles ou tout document personnel en rapport avec l'informatique.

---

## 🧠 Architecture du système

Le pipeline de traitement suit ces étapes dans l'ordre :

```
Document (PDF / TXT / HTML / DOCX)
         │
         ▼
  [extracteur.py]
  Extraction du texte brut
         │
         ▼
  [preprocesseur.py]
  1. Mise en minuscules
  2. Tokenisation (découpage en mots)
  3. Suppression des stopwords (fr + en)
  4. Stemming optionnel (racine des mots)
         │
         ▼
  [indexeur.py]
  Calcul des poids TF-IDF
  Construction de l'index inversé
         │
         ▼
  [modeles/*.py]
  Calcul des scores selon le modèle choisi
         │
         ▼
  [interface/app.py]
  Affichage des résultats triés par pertinence décroissante
```

---

## 🔎 Modèles de recherche implémentés

### 1. Booléen Classique (`booleen_classique.py`)

Retourne 1 (pertinent) ou 0 (non pertinent) selon les opérateurs logiques.

| Opérateur | Signification                              | Exemple              |
|-----------|--------------------------------------------|----------------------|
| `ET`      | Les deux termes doivent être présents      | `python ET machine`  |
| `OU`      | Au moins un des termes doit être présent   | `réseau OU internet` |
| `NON`     | Le premier présent, le second absent       | `java NON python`    |

**Syntaxe :** écrire les opérateurs en MAJUSCULES.

---

### 2. Booléen Étendu (`booleen_etendu.py`)

Extension du modèle booléen avec des scores continus entre 0 et 1 grâce à la **p-norme** (p=2).

- **OU étendu :** `( Σ xᵢᵖ / n )^(1/p)` → se rapproche du maximum
- **ET étendu :** `1 - ( Σ (1-xᵢ)ᵖ / n )^(1/p)` → se rapproche du minimum

> Avantage : plus nuancé que le booléen classique, les documents partiellement pertinents obtiennent un score intermédiaire.

---

### 3. Flou Lukasiewicz (`flou_lukasiewicz.py`)

Logique floue avec les opérateurs de Łukasiewicz :

| Opérateur | Formule              |
|-----------|----------------------|
| ET flou   | `max(0, a + b - 1)`  |
| OU flou   | `min(1, a + b)`      |
| NON flou  | `1 - a`              |

> Particulièrement adapté aux requêtes combinées où les termes se renforcent mutuellement.

---

### 4. Flou Kraft – Min-Max (`flou_kraft.py`)

Logique floue classique basée sur le minimum et le maximum :

| Opérateur | Formule         |
|-----------|-----------------|
| ET flou   | `min(a, b)`     |
| OU flou   | `max(a, b)`     |
| NON flou  | `1 - a`         |

> Plus conservateur que Lukasiewicz : l'ET retourne le score du terme le moins pertinent.

---

### 5. Modèle Vectoriel (`vectoriel.py`)

Les documents et la requête sont représentés comme des **vecteurs TF-IDF**. La pertinence est mesurée par la similarité entre ces vecteurs.

| Méthode          | Formule résumée                              | Caractéristique                         |
|------------------|----------------------------------------------|-----------------------------------------|
| **Cosinus**      | `q·d / (‖q‖ × ‖d‖)`                         | Standard, insensible à la longueur      |
| **Jaccard**      | `‖q∩d‖ / ‖q∪d‖`                             | Pénalise les termes hors requête        |
| **Dice**         | `2‖q∩d‖ / (‖q‖ + ‖d‖)`                      | Favorise les petits recouvrements       |
| **Overlap**      | `‖q∩d‖ / min(‖q‖, ‖d‖)`                     | Favorise la couverture complète         |
| **Euclidienne**  | `1 / (1 + √Σ(qᵢ-dᵢ)²)`                     | Distance dans l'espace vectoriel        |
| **Prod. scalaire** | `Σ qᵢ × dᵢ`                              | Favorise les documents longs            |

---

## 🖥️ Utilisation de l'interface

1. **Saisir une requête** dans le champ de texte en haut
2. **Choisir un modèle** parmi les boutons radio
3. **Appuyer sur Entrée** ou cliquer sur **Rechercher**
4. Les résultats s'affichent triés par **score décroissant**
5. Chaque résultat montre :
   - Le nom et le type du document
   - Le score de pertinence en pourcentage
   - Un extrait contenant les termes recherchés
   - Une barre de pertinence visuelle
6. **Cliquer sur un résultat** pour ouvrir le document directement

---

## 💡 Exemples de requêtes

```
# Terme simple (tous les modèles)
intelligence

# Requête booléenne (booléen classique, étendu, flou)
machine ET apprentissage
réseau OU internet
python NON java

# Requête multi-termes (modèle vectoriel)
algorithme tri données
```

---

## 🐛 Problèmes fréquents

| Problème | Solution |
|----------|----------|
| `ModuleNotFoundError: PyPDF2` | `pip install PyPDF2` |
| `ModuleNotFoundError: docx` | `pip install python-docx` |
| `LookupError: stopwords` | `python -c "import nltk; nltk.download('stopwords')"` |
| `No module named 'indexation'` | Vérifiez que `__init__.py` existe dans chaque sous-dossier |
| Aucun résultat affiché | Vérifiez que des fichiers existent dans `collections/` |
| Interface qui ne s'ouvre pas | Vérifiez que Tkinter est installé (`pip install tk`) |

---

## 📊 Analyse comparative des modèles

| Modèle             | Type de score | Opérateurs | Rapidité | Précision |
|--------------------|---------------|------------|----------|-----------|
| Booléen classique  | Binaire (0/1) | ET/OU/NON  | ⚡⚡⚡      | ⭐⭐        |
| Booléen étendu     | Continu [0,1] | ET/OU      | ⚡⚡⚡      | ⭐⭐⭐       |
| Flou Lukasiewicz   | Continu [0,1] | ET/OU/NON  | ⚡⚡⚡      | ⭐⭐⭐       |
| Flou Kraft         | Continu [0,1] | ET/OU/NON  | ⚡⚡⚡      | ⭐⭐⭐       |
| Cosinus            | Continu [0,1] | Espace vectoriel | ⚡⚡  | ⭐⭐⭐⭐⭐    |
| Jaccard            | Continu [0,1] | Espace vectoriel | ⚡⚡  | ⭐⭐⭐⭐     |
| Dice               | Continu [0,1] | Espace vectoriel | ⚡⚡  | ⭐⭐⭐⭐     |

> **Recommandation :** Utilisez le **Cosinus** pour les requêtes générales — c'est le modèle le plus robuste et le plus utilisé en recherche d'information.

---

## 👤 Auteurs

Projet réalisé dans le cadre du cours **Techniques d'Indexation**  
Département Informatique – 2025/2026
