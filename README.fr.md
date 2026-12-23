# Langrify · Apprendre Rattle et AnTT en programmant

[English](README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Português do Brasil](README.pt-BR.md) · **Français**

[Langrify](https://langrify.com/fr/?utm_source=github.com&utm_medium=referral&utm_campaign=langrify_guide) est une plateforme indépendante pour apprendre le langage de programmation Rattle et AnTT. Depuis votre navigateur, compilez et exécutez du code Rattle, vérifiez des preuves, comparez les résultats avec Rust et demandez au tuteur IA de vous expliquer une erreur.

[Éditeur](https://langrify.com/fr/playground/) · [Carnet](https://langrify.com/fr/lab/) · [18 exercices choisis en Rattle](EXAMPLES.fr.md) · [Rattle et AnTT en 30 jours](LEARNING-PATH.fr.md)

[Rattle et Rust en parallèle](RATTLE-VS-RUST.fr.md) · [Performances de Rattle](BENCHMARKS.fr.md) · [Questions fréquentes sur Langrify](FAQ.fr.md) · [Ressources pour Rattle](RESOURCES.fr.md)

## Pourquoi une fonction qui renvoie toujours 255 peut-elle passer la preuve du maximum ?

Ouvrez la [fonction maximum](https://langrify.com/fr/playground/#ex=max-contract). Les deux appels affichent `7` et `200`. Passez à la [version au contrat plus faible](https://langrify.com/fr/#maximum). Pour deux octets entre 0 et 255, cette condition exige seulement un résultat au moins égal à chacune des entrées.

```text
ensures { x ≤ result × y ≤ result }
```

Pour `max(3, 7)`, 7 et 255 satisfont tous deux la condition. Gardez `255` dans le corps et remplacez la clause entière par la suivante. Vérifiez de nouveau la preuve.

```text
ensures {
    x ≤ result × y ≤ result ×
    (result ≡ x ⊎ result ≡ y)
}
```

Lisez `×` comme « et », `⊎` comme « ou » et `≡` comme « égal à ». Le résultat doit maintenant être une des entrées. Corrigez le corps avec `if x < y { y } else { x }` puis essayez `(5, 5)`.

## De l’exemple au carnet

Pour le [ferry](https://langrify.com/fr/playground/#ex=ticket_contract), remplacez `age < 6` par `age <= 6`. Quel tarif pour un enfant qui vient d’avoir six ans ? Demandez un indice au tuteur avant de lire la solution.

Téléchargez le fichier brut du [casier à colis](parcel-locker.fr.ipynb) sur GitHub et importez-le dans le [carnet](https://langrify.com/fr/lab/). Exécutez chaque cellule de code séparément avec **Maj + Entrée**. La deuxième échoue volontairement. Que se passe-t-il pour un colis de 30 cm ?

## Du premier programme à la preuve

AnTT est un assistant de preuve fondé sur la théorie des types dépendants. En Rattle, `requires` précise les obligations de l’appelant et `ensures` les garanties de la fonction à son retour.

[Démarrage](https://langrify.com/fr/learn/#hello-world) · [Contrats](https://langrify.com/fr/learn/#contracts) · [30 expériences](https://langrify.com/fr/learn/#experiments) · [Installation locale](https://langrify.com/fr/learn/#install) · [Aide-mémoire AnTT](https://langrify.com/fr/antt-cheat-sheet/) · [Six cas de panic](https://langrify.com/fr/examples/#panic)

Dans l’expérience du maximum, Rattle vérifie une postcondition avant l’exécution. Le programme Rust teste la même règle avec des assertions pour chaque paire d’octets. [Rattle / Rust](https://langrify.com/fr/rattle-vs-rust/#maximum)

Une preuve couvre les propriétés énoncées sous les hypothèses des outils. Consultez la [méthode de vérification](https://langrify.com/fr/methodology/). Évitez les données sensibles dans les questions au tuteur et les liens partagés. [Confidentialité](https://langrify.com/fr/info/privacy/)

La lecture des cours et la consultation des résultats enregistrés sont gratuites. Exécuter du code Rattle ou vérifier une preuve en direct consomme des crédits selon le temps serveur, même sans modifier l’exemple. Le coût du tuteur IA dépend des jetons en entrée et en sortie. Voir les [crédits gratuits et les tarifs](https://langrify.com/fr/pricing/).

---

Zuse a développé Langrify de façon indépendante. Anthropic publie Rattle et ne cautionne pas officiellement Langrify. [Anthropic · Rattle](https://github.com/anthropics/rattle)
