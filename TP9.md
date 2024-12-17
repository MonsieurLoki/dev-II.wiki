# Classe Fraction Test

## Lien classe fraction avec l'outil Pydoc
[Lien](https://github.com/MonsieurLoki/dev-II/blob/TP9/fractionPydoc.py)

## Lien des tests unitaires
[Lien](https://github.com/MonsieurLoki/dev-II/blob/TP9/testsUnitairesFraction.py)

## Tableau Excel
[tests_values_fractions.xlsx](https://github.com/MonsieurLoki/dev-II/raw/refs/heads/TP9/tests_values_fractions.xlsx)

## Code Coverage 
![image](https://github.com/user-attachments/assets/684a77bc-c470-474a-82d6-b5151f6fc2ee)

## Analyse Code Coverage

### Taux Global de Couverture : **74%**

#### `fraction.py`
- **Couverture : 60%**
  - La majorité des fonctionnalités de base comme le constructeur, les opérations mathématiques (`__add__`, `__sub__`, etc.) et les vérifications (`is_zero`, `is_integer`, etc.), sont bien couvertes.
  - Cependant, certaines parties du code notamment les branches spécifiques ou les cas limites ne sont pas testées :
    - **Cas non testés :**
      - Gestion des très grandes fractions.
      - Gestion des erreurs ou des comportements inattendus.

#### `testsUnitairesFractions.py`
- **Couverture : 85%**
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


