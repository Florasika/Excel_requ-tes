# ⚡ Jour 6 / 10 — Power Query : Fusion automatique de 3 CSV

> **Série : 10 Days of Excel** · Jour 6/10  
> Concepts : Power Query · Fusion de tables · Jointure · Colonnes calculées · Actualisation

---

## 📁 Fichiers du projet

```
Jour6-PowerQuery/
│
├── ventes_pq.csv          ← 25 ventes (id, date, id_produit, id_client, qté, prix)
├── produits_pq.csv        ← 5 produits (id, nom, catégorie, fournisseur, coût)
├── clients_pq.csv         ← 9 clients (id, nom, ville, région, segment)
└── power_query_jour6.xlsx
    ├── DONNÉES BRUTES      ← Aperçu des 3 sources séparées
    ├── RÉSULTAT FUSIONNÉ   ← Table finale avec marge calculée
    └── GUIDE POWER QUERY   ← 7 étapes pour recréer le flux
```

---

## 🔑 Les 7 étapes Power Query

### Étape 1 — Importer ventes.csv
```
Données → Obtenir des données → À partir d'un fichier → CSV
Sélectionner ventes.csv → Transformer les données
Renommer la requête : "Ventes"
```

### Étape 2 — Importer produits.csv
```
Même opération → Renommer : "Produits"
Fermer et charger dans → Connexion seule (pas de tableau visible)
```

### Étape 3 — Importer clients.csv
```
Même opération → Renommer : "Clients"
Fermer et charger dans → Connexion seule
```

### Étape 4 — Fusionner Ventes + Produits
```
Ouvrir requête "Ventes"
Accueil → Fusionner les requêtes
Table droite : "Produits" | Clé : id_produit = id_produit
Type : Jointure gauche (toutes les ventes, même sans produit trouvé)
Développer : nom_produit, categorie, fournisseur, cout_achat
```

### Étape 5 — Fusionner avec Clients
```
Dans la même requête → Fusionner à nouveau
Table : "Clients" | Clé : id_client = id_client
Développer : nom, ville, region, segment
```

### Étape 6 — Colonnes calculées
```
Ajouter une colonne → Colonne personnalisée

Montant : [quantite] * [prix_unitaire]
Marge   : ([quantite] * [prix_unitaire]) - ([quantite] * [cout_achat])

Changer le type → Nombre décimal
```

### Étape 7 — Charger et actualiser
```
Accueil → Fermer et charger → Dans la feuille de calcul

Pour actualiser quand les CSV changent :
CTRL+ALT+F5  ou  Données → Actualiser tout

Automatisation : Données → Requêtes → Propriétés → Actualiser toutes les N minutes
```

---

## 📊 Résultat obtenu

La table finale contient **12 colonnes** :

| Colonne | Source | Type |
|---------|--------|------|
| id_vente | ventes.csv | Texte |
| date | ventes.csv | Date |
| nom_produit | produits.csv | Texte |
| categorie | produits.csv | Texte |
| nom_client | clients.csv | Texte |
| region | clients.csv | Texte |
| segment | clients.csv | Texte |
| quantite | ventes.csv | Entier |
| prix_unitaire | ventes.csv | Décimal |
| cout_achat | produits.csv | Décimal |
| **montant** | **Calculée** | Décimal |
| **marge** | **Calculée** | Décimal |

---

## 💡 Le M Language — sous le capot

Chaque étape Power Query génère du code M automatiquement.
Pour le voir : **Affichage → Éditeur avancé**

```m
let
    Source = Csv.Document(File.Contents("ventes.csv")),
    Headers = Table.PromoteHeaders(Source),
    Fusion  = Table.NestedJoin(Headers, "id_produit",
                               Produits, "id_produit", "Produits"),
    Expand  = Table.ExpandTableColumn(Fusion, "Produits",
                               {"nom_produit","categorie","cout_achat"}),
    Montant = Table.AddColumn(Expand, "montant",
                               each [quantite]*[prix_unitaire])
in
    Montant
```

---

## 💡 Astuces Power Query

- **Connexion seule** : charger une table sans l'afficher dans Excel
  → Réduit le poids du fichier, la table reste disponible pour les fusions
- **Jointure gauche** : garde toutes les lignes de la table de gauche
  → Équivalent du `LEFT JOIN` en SQL
- **Actualiser tout** : CTRL+ALT+F5
  → Relit tous les CSV et recalcule tout automatiquement
- **Pas de doublons** : Accueil → Supprimer les doublons (en 1 clic)
