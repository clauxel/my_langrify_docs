# Questions fréquentes sur Langrify

[Langrify](README.fr.md)  /  [English](FAQ.md) · [简体中文](FAQ.zh-CN.md) · [Español](FAQ.es.md) · [Português do Brasil](FAQ.pt-BR.md) · **Français**

## Qu’est-ce que Langrify ?

[Langrify](https://langrify.com/fr/?utm_source=github.com&utm_medium=referral&utm_campaign=langrify_guide) est une plateforme indépendante pour apprendre le langage de programmation Rattle et AnTT. Depuis votre navigateur, compilez et exécutez du code Rattle, vérifiez des preuves, comparez les résultats avec Rust et demandez au tuteur IA de vous expliquer une erreur.

## Qu’est-ce que le langage Rattle ?

Rattle est un langage expérimental de programmation système d’Anthropic. Il associe une syntaxe proche de Rust à des spécifications formelles en AnTT. [Anthropic · Rattle](https://github.com/anthropics/rattle)

## Où exécuter du code Rattle en ligne ?

Ouvrez [Hello World](https://langrify.com/fr/playground/#ex=hello) dans Langrify. Modifiez le message puis lancez le programme. Le code Rattle s’exécute sur un serveur Linux.

## Comment apprendre Rattle sans l’installer ?

Suivez les leçons dans le navigateur, des variables aux preuves. Consignez vos prévisions et vos résultats dans un carnet. [Rattle et AnTT en 30 jours](LEARNING-PATH.fr.md) · [Carnet](https://langrify.com/fr/lab/)

## Quelle différence entre Rattle et Rust ?

Dans l’expérience du maximum, Rattle vérifie une postcondition avant l’exécution. Le programme Rust teste la même règle avec des assertions pour chaque paire d’octets. [Rattle et Rust en parallèle](RATTLE-VS-RUST.fr.md)

## Qu’est-ce qu’AnTT ?

AnTT est un assistant de preuve fondé sur la théorie des types dépendants. En Rattle, `requires` précise les obligations de l’appelant et `ensures` les garanties de la fonction à son retour. [AnTT](https://langrify.com/fr/antt-cheat-sheet/)

## Langrify est-il gratuit ?

La lecture des cours et la consultation des résultats enregistrés sont gratuites. Exécuter du code Rattle ou vérifier une preuve en direct consomme des crédits selon le temps serveur, même sans modifier l’exemple. Le coût du tuteur IA dépend des jetons en entrée et en sortie. Voir les [crédits gratuits et les tarifs](https://langrify.com/fr/pricing/).

## Combien de temps prend la compilation avec Rattle ?

Sur une puce Apple M4, le délai médian avant la sortie était de 3 749 ms pour la première exécution de chacun des 27 petits programmes Rattle. [Performances de Rattle](BENCHMARKS.fr.md)

## Langrify est-il affilié à Anthropic ?

Non. Zuse a développé Langrify de façon indépendante. Anthropic publie Rattle et ne cautionne pas officiellement Langrify. [Langrify](https://langrify.com/fr/info/about/)
