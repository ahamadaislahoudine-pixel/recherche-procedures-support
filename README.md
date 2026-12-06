# Quelle procédure ouvrir pour ce ticket ? Recherche documentaire pour un support client 🔎

Un agent de support dispose de **20 procédures internes**. Pour chaque ticket client, le système doit proposer **la bonne procédure dans les premières positions**, sinon l'agent applique la mauvaise règle. Ce projet construit et évalue un **moteur de recherche** (TF-IDF, LSA et leur combinaison), puis vérifie si les réponses envoyées au client sont réellement **justifiées par les documents**. C'est la brique « retrieval » d'un système RAG.

## 🛠️ Méthodes
- **Similarité cosinus** et **classement** codés à la main, avec des tests unitaires (vecteurs nuls, égalités de scores, invariance d'échelle).
- **TF-IDF** (mots et bigrammes, tf sous-linéaire) et **LSA** (SVD tronquée à 24 axes), appris sur 240 tickets historiques et 20 procédures.
- **Évaluation** : rang de la bonne procédure, **Hit@1** et **Hit@3** sur les seules requêtes couvertes, et requêtes hors catalogue traitées à part.
- **Protocole honnête** : choix de la méthode **figé sur 8 requêtes de développement**, puis une seule évaluation sur **20 requêtes de test**.

## ✅ Résultats

| Méthode | Dév. Hit@1 | Dév. Hit@3 | **Test Hit@1** | **Test Hit@3** |
|---|---|---|---|---|
| **TF-IDF (retenue)** | 7/7 | 7/7 | **15/17** | **17/17** |
| LSA (24 axes) | 2/7 | 4/7 | 6/17 | 14/17 |
| Mélange 0,75 TF-IDF + 0,25 LSA | 5/7 | 7/7 | 15/17 | 15/17 |

- **Afficher 3 procédures** fait passer la bonne réponse de 15/17 à **17/17**.
- Le mélange a la **même Hit@1** que TF-IDF, mais **pas sur les mêmes tickets** : le taux agrégé cache cette différence, que seule l'analyse requête par requête révèle.
- **LSA donne des scores trompeurs** : en moyenne 0,85 de similarité entre deux tickets sans rapport, car la formule de politesse commune domine les axes.
- **Audit des réponses** : un brouillon transforme « plus de 48 heures » en « 48 heures ou plus » et invente une approbation. Un autre refuse une indemnisation que **aucune procédure ne traite**. Les deux réponses sont réécrites en citant la phrase applicable, ou en signalant la preuve manquante.

![Rang de la bonne procédure par requête](figures/rangs_test.png)

## ▶️ Reproduire
```bash
pip install -r requirements.txt
jupyter notebook Lab2_Procedure_Retrieval_complete.ipynb
```
Le fichier `Lab2_Data_EN.zip` doit rester à côté du notebook.

## 👤 Auteur
**Islahoudine Ahamada** — Master Mathématiques appliquées, Université Côte d'Azur
[LinkedIn](https://www.linkedin.com/in/ahamada-islahoudine-979ab328a/)

*TP du cours AI & Language (M2 Ingénierie Mathématique, Université Côte d'Azur, 2026-2027). Données fictives fournies par le cours.*
