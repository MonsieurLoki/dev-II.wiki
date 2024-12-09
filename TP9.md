# Classe Fraction Test

## Lien classe fraction avec l'outil Pydoc
[Lien](https://github.com/MonsieurLoki/dev-II/blob/TP9/fractionPydoc.py)

## Lien des tests unitaires
[Lien](https://github.com/MonsieurLoki/dev-II/blob/TP9/testsUnitairesFraction.py)

## Code Coverage 
![image](https://github.com/user-attachments/assets/504efa5c-38ee-49eb-a8e4-89c079fe4edc)

## Analyse Code Coverage

### Taux Global de Couverture : **61%**

#### `fraction.py`
- **Couverture : 60%**
  - La majorité des fonctionnalités de base comme le constructeur, les opérations mathématiques (`__add__`, `__sub__`, etc.) et les vérifications (`is_zero`, `is_integer`, etc.), sont bien couvertes.
  - Cependant, certaines parties du code notamment les branches spécifiques ou les cas limites ne sont pas testées :
    - **Cas non testés :**
      - Gestion des très grandes fractions.
      - Gestion des erreurs ou des comportements inattendus.

#### `testsUnitairesFractions.py`
- **Couverture : 62%**
  - Les tests couvrent correctement la majorité des méthodes mais des cas plus spécifiques ou rares pourraient être ajoutés :
    - **Améliorations suggérées :**
      - Ajouter des tests pour les fractions négatives ou nulles.
      - Tester des cas de puissances complexes dans `__pow__`.
      - Ajouter des scénarios supplémentaires pour `is_adjacent_to`, notamment avec des fractions non adjacentes ou des cas limites.

---

## Synthèse

### Forces
- Les tests couvrent bien les fonctionnalités principales, notamment :
  - Les opérations mathématiques.
  - La conversion des fractions (`as_mixed_number`, `__str__`).

### Faiblesses
- Avec **61% de couverture** certains cas limites et branches spécifiques ne sont pas testés, comme par exemple:
  - Les exceptions.
  - Les scénarios extrêmes.

### Recommandations
1. Ajouter des tests pour les cas limites.
2. Cibler les lignes non couvertes via le rapport HTML.
3. Tester davantage les exceptions et les scénarios complexes.

