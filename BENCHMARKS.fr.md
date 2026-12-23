# Performances de Rattle

[Langrify](README.fr.md)  /  [English](BENCHMARKS.md) · [简体中文](BENCHMARKS.zh-CN.md) · [Español](BENCHMARKS.es.md) · [Português do Brasil](BENCHMARKS.pt-BR.md) · **Français**

Sur une puce Apple M4, le délai médian avant la sortie était de 3 749 ms pour la première exécution de chacun des 27 petits programmes Rattle. [Protocole de mesure](https://langrify.com/fr/rattle-benchmarks/) · 2026-12-22

## Apple M4

Filtrez les [43 exécutions](https://langrify.com/records/rattle-times.csv.txt) sur `round = 1` et calculez séparément la médiane de chaque colonne. Le total inclut les frais de gestion de l’exécution et diffère de la somme des médianes.

| `mir` (ms) | `theorem` (ms) | `interpret` (ms) | Total (ms) |
| ---: | ---: | ---: | ---: |
| 406 | 3076 | 214 | 3749 |

## [Cloudflare · Linux x86-64](https://langrify.com/fr/rattle-benchmarks/#cloudflare)

Rattle `3237c14` · 2 vCPU · 8 GiB RAM

Chaque cellule donne la médiane de trois exécutions avec les bibliothèques déjà chargées. Le réseau et le démarrage du conteneur sont exclus. `theorem` comprend le lancement du processus, la construction de la preuve et sa vérification.

| Programme | `mir` (ms) | `theorem` (ms) | `interpret` (ms) |
| --- | ---: | ---: | ---: |
| [Hello minimal](https://langrify.com/fr/playground/#ex=hello_mir) | 119 | 4188 | 68 |
| [500 lignes · Somme](https://langrify.com/fr/playground/#ex=fare_sum) | 117 | 9706 | 67 |
| [1 000 lignes · 99 trajets](https://langrify.com/fr/playground/#ex=fare_routes) | 121 | 11172 | 118 |

Deux programmes de 500 lignes additionnaient 270 tarifs. Le calcul billet par billet a atteint la limite de 48 secondes pour la preuve lors d’un essai. Le calcul par trajet a passé la vérification et affiché `2350`. Pour reproduire l’expérience, indiquez aussi l’algorithme et l’environnement.
