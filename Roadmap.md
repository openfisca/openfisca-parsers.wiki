# Buts du projet

* Séparer la définition des règles de calcul des impôts de leur calcul.
* Intégrer les règles du calculateur des impôts sur le revenu et l'ISF de Bercy.

# Ce qui est déjà fait

* Parser le langage M pour produire un AST M ([source](https://git.framasoft.org/openfisca/calculette-impots-m-language-parser))

# Ce qui est en cours

* Définir la structure de l'ASG OpenFisca.
* Parser le code OpenFisca-France (Python + numpy) et produire un ASG OpenFisca. ([branche ast](https://github.com/openfisca/openfisca-parsers/tree/ast))

# Ce qui reste à faire (par ordre de priorité)

* Transformer l'AST M simplifié en un ASG OpenFisca.
* Sérialiser/désérialiser l'ASG OpenFisca (en utilisant le [JSON Graph Format](https://github.com/jsongraph/json-graph-specification)).
* Ecrire une implémentation de l'ASG OpenFisca (implémenter un parcours de graphe et un dictionnaire de fonctions)
* Merger les deux ASG OpenFisca.
* Par Travis, automatiser la mise à jour de l'ASG OpenFisca lors d'une modification du code M ou du code numpy.
* Définir un DSL en bijection avec l'ASG OpenFisca. Ecrire un parseur (avec [OHM](https://github.com/cdglabs/ohm), [PEG.js](https://github.com/pegjs/pegjs) ?). Ecrire un sérialiseur ASG -> DSL.
* Définir et implémenter un système de commentaires libres type key/value qui permette pour une formule de revenir à son origine juridique.