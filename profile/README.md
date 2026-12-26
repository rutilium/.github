<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rutilium/.github/main/profile/logos/rutilium-logo-fond-sombre.svg"><img src="https://raw.githubusercontent.com/rutilium/.github/main/profile/logos/rutilium-logo.svg" alt="Rutilium" width="360"></picture>
</p>

<p align="center"><strong>Un navigateur web écrit en Rust, de l'analyseur HTML au moteur JavaScript.</strong></p>

Rutilium réécrit en Rust chaque bloc d'un navigateur moderne : analyse HTML, DOM, style,
mise en page, texte, peinture, rendu par le processeur graphique, réseau et moteur JavaScript.
Aucune dépendance C ou C++ n'est compilée, et `unsafe` est interdit dans 20 crates sur 22.
Cible actuelle : Windows.

> [!WARNING]
> **Rutilium est une pré-alpha.** Ce n'est pas encore un navigateur de tous les jours :
> beaucoup de sites réels ne s'affichent pas correctement, les cookies ne survivent pas à la
> fermeture et le bac à sable n'est pas terminé. Aucune version n'est publiée ; il se compile
> depuis les sources. Ne l'utilisez pas pour des données sensibles.

## Les quatre projets

| | Projet | Rôle |
|---|---|---|
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rutilium/.github/main/profile/logos/rutilium-logo-fond-sombre.svg"><img src="https://raw.githubusercontent.com/rutilium/.github/main/profile/logos/rutilium-logo.svg" alt="Rutilium" width="150"></picture> | [`rutilium`][rutilium] | Le navigateur : fenêtre, onglets, espaces, vue scindée, et toute la chaîne de rendu, du HTML à l'image. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rutilium/.github/main/profile/logos/anatase-logo-fond-sombre.svg"><img src="https://raw.githubusercontent.com/rutilium/.github/main/profile/logos/anatase-logo.svg" alt="Anatase" width="150"></picture> | [`anatase`][anatase] | Le moteur JavaScript : analyseur, bytecode à registres, interpréteur, ramasse-miettes, modules, expressions rationnelles, `Temporal`. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rutilium/.github/main/profile/logos/brookite-logo-fond-sombre.svg"><img src="https://raw.githubusercontent.com/rutilium/.github/main/profile/logos/brookite-logo.svg" alt="Brookite" width="150"></picture> | [`brookite`][brookite] | Le moteur CSS : syntaxe, sélecteurs, cascade. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rutilium/.github/main/profile/logos/sagenite-logo-fond-sombre.svg"><img src="https://raw.githubusercontent.com/rutilium/.github/main/profile/logos/sagenite-logo.svg" alt="Sagenite" width="150"></picture> | [`sagenite`][sagenite] | Le réseau : HTTP/1.1, HTTP/2, TLS, cookies. |

Le rutile, l'anatase et la brookite sont trois formes cristallines du dioxyde de titane ;
la sagénite est un rutile en fines aiguilles.

**Un seul dépôt pour l'instant.** Les quatre projets vivent aujourd'hui dans
[`rutilium/oxyde`][depot], l'ancien nom du projet. Les trois moteurs y sont des crates
du dossier `crates/` ; ils n'ont pas encore de dépôt à eux et en sortiront à terme.

## Où en est Rutilium

L'avancement se lit dans les suites de tests publiques, pas à l'œil. Chiffres des rapports
publiés dans le dépôt, à la date de chaque rapport :

| Mesure | Résultat |
|---|---|
| [test262][test262] (conformité ECMAScript, `anatase`) | 48 501 tests réussis sur 48 795 (99,4 %) |
| [Web Platform Tests, `dom/`][wpt-dom] | 540 fichiers entièrement réussis sur 774 (69,8 %) |
| [Web Platform Tests, `html/`][wpt-html] | 2 398 fichiers sur 7 308 (32,8 %) |
| [Web Platform Tests, mise en page CSS][wpt-css] | 587 fichiers sur 2 269 (25,9 %) |
| [Web Platform Tests, tests de référence de `css/`][wpt-reference] | 3 485 tests sur 7 210 (48,3 %) |
| [50 sites courants][sites], page d'accueil jugée sur capture | 19 lisibles (15 novembre 2026) |

Pour les Web Platform Tests, le taux compte les fichiers dont tous les sous-tests passent :
c'est le plus sévère des deux taux publiés. Les autres mesures et les écarts connus sont dans
le dossier [`conformance/`][conformance]. Trois paliers sont définis dans la
[feuille de route][feuille-de-route] (alpha, bêta, 1.0) ; l'alpha n'est pas encore atteint.

## Essayer et contribuer

Il faut Windows et Rust 1.90 ou plus récent. Depuis une copie du [dépôt][depot] :

```bash
cargo run --release -p rutilium -- https://example.com
```

Le [README][readme] décrit l'architecture et les avertissements,
[CONTRIBUTING.md][contribuer] la méthode de travail, et [SECURITY.md][securite] la façon de
signaler une faille. Rutilium est distribué sous licence BSD à trois clauses.

<!-- Adresse du dépôt : à changer ici seulement, le jour où il sera renommé ou scindé. -->
[depot]: https://github.com/rutilium/oxyde
[readme]: https://github.com/rutilium/oxyde#readme
[rutilium]: https://github.com/rutilium/oxyde/tree/main/crates/rutilium
[anatase]: https://github.com/rutilium/oxyde/tree/main/crates/anatase
[brookite]: https://github.com/rutilium/oxyde/tree/main/crates/brookite
[sagenite]: https://github.com/rutilium/oxyde/tree/main/crates/sagenite
[conformance]: https://github.com/rutilium/oxyde/tree/main/conformance
[test262]: https://github.com/rutilium/oxyde/blob/main/conformance/test262.md
[wpt-dom]: https://github.com/rutilium/oxyde/blob/main/conformance/wpt.md
[wpt-html]: https://github.com/rutilium/oxyde/blob/main/conformance/wpt-html.md
[wpt-css]: https://github.com/rutilium/oxyde/blob/main/conformance/wpt-css.md
[wpt-reference]: https://github.com/rutilium/oxyde/blob/main/conformance/wpt-reference.md
[sites]: https://github.com/rutilium/oxyde/blob/main/conformance/sites.md
[feuille-de-route]: https://github.com/rutilium/oxyde/blob/main/docs/FEUILLE-DE-ROUTE.md
[contribuer]: https://github.com/rutilium/oxyde/blob/main/CONTRIBUTING.md
[securite]: https://github.com/rutilium/oxyde/blob/main/SECURITY.md
