# Rattle et Rust en parallèle

[Langrify](README.fr.md)  /  [English](RATTLE-VS-RUST.md) · [简体中文](RATTLE-VS-RUST.zh-CN.md) · [Español](RATTLE-VS-RUST.es.md) · [Português do Brasil](RATTLE-VS-RUST.pt-BR.md) · **Français**

Dans l’expérience du maximum, Rattle vérifie une postcondition avant l’exécution. Le programme Rust teste la même règle avec des assertions pour chaque paire d’octets. [24 paires en huit thèmes](https://langrify.com/fr/rattle-vs-rust/)

## [Combien de paires peut-on tester ?](https://langrify.com/fr/rattle-vs-rust/#maximum)

Deux `u8` donnent 256 × 256 = 65 536 paires. Inversez la comparaison de `max`. L’assertion Rust échoue pour `(0, 1)` avec le résultat `0`. Rattle ne peut pas prouver que le résultat est supérieur ou égal aux deux entrées.

## [Supprimez `ensures`](https://langrify.com/fr/rattle-vs-rust/#case-without-contract)

Gardez la branche erronée et supprimez la postcondition. Le vérificateur perd la règle qui révélait le défaut. Rétablissez la condition, corrigez le code et testez `(5, 5)`.

## [Indice 2](https://langrify.com/fr/rattle-vs-rust/#bounds)

Dans un tableau à deux éléments, seuls 0 et 1 sont valides. Autoriser 2 fait échouer la preuve de bornes en Rattle. Le programme Rust déclenche un panic à la lecture de cet indice.

## [`255 + 1`](https://langrify.com/fr/rattle-vs-rust/#overflow)

Comparez les compilations Rust. L’addition contrôlée déclenche un panic. Avec `-C overflow-checks=no`, l’octet revient à 0. Quelle borne permettrait d’ajouter un sans risque en Rattle ?

[Rust · Verus · Kani · Dafny · Lean](https://langrify.com/fr/rattle-alternatives/) · [Performances de Rattle](BENCHMARKS.fr.md)
