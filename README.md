# Mini-projet : calcul de réduction

Programme Python en ligne de commande qui calcule le prix final d’un produit après remises.

## Fichiers

| Fichier | Rôle |
|---|---|
| `mini_projet.py` | Programme principal |
| `test_mini_projet.py` | Tests unitaires (`unittest`) |

## Prérequis

Python 3.6 ou plus récent. Aucune bibliothèque à installer.

## Utilisation

```bash
python mini_projet.py
```

Le programme demande le prix, le statut étudiant, les années de fidélité et un code promo facultatif. Il affiche le détail des remises, puis propose un nouveau calcul.

## Règles de réduction

Les remises se cumulent et les pourcentages portent sur le prix initial.

| Condition | Remise |
|---|---|
| Étudiant | 10 % |
| Fidélité de 5 ans ou plus | 15 % |
| Prix strictement supérieur à 100 € | 5 € |
| Code `PROMO10` | 10 % |

La réduction ne peut pas dépasser le prix.

### Exemple

Pour 150 €, étudiant, 5 ans de fidélité, sans code : 15 + 22,50 + 5 = **42,50 €** de réduction, soit un prix final de **107,50 €**.

### Variante exclusive

La fonction `reduction_exclusive()` applique une seule remise : 10 % si étudiant, sinon 5 % à partir de 3 ans de fidélité, sinon 2 %. Elle est testée, mais le programme principal ne l’utilise pas.

## Tests

```bash
python -m unittest -v test_mini_projet
```

Les tests couvrent les combinaisons de conditions, les seuils (100 €, 4 ans), le code promo et la variante exclusive. Ils ne couvrent pas les saisies au clavier.

## Pistes d’amélioration

- Fixer une réduction maximale (par exemple 30 %).
- Gérer plusieurs codes promo avec un dictionnaire.
- Utiliser le module `decimal` pour des montants exacts.
