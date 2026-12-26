<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rutilium/.github/main/profile/logos/rutilium-logo-fond-sombre.svg"><img src="https://raw.githubusercontent.com/rutilium/.github/main/profile/logos/rutilium-logo.svg" alt="Rutilium" width="360"></picture>
</p>

<p align="center"><strong>A web browser written in Rust, from the HTML parser to the JavaScript engine.</strong></p>

Rutilium rewrites every building block of a modern browser in Rust: HTML parsing, DOM, style,
layout, text, painting, GPU rendering, networking and the JavaScript engine. No C or C++
dependency is compiled in, and `unsafe` is forbidden in 20 of its 22 crates.
Current target: Windows.

> [!WARNING]
> **Rutilium is pre-alpha.** It is not a daily-driver browser yet: many real websites do not
> render correctly, cookies do not survive a restart and the sandbox is not finished. No
> release has been published; it is built from source. Do not use it for sensitive data.

## The four projects

| | Project | Role |
|---|---|---|
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rutilium/.github/main/profile/logos/rutilium-logo-fond-sombre.svg"><img src="https://raw.githubusercontent.com/rutilium/.github/main/profile/logos/rutilium-logo.svg" alt="Rutilium" width="150"></picture> | [`rutilium`][rutilium] | The browser: window, tabs, spaces, split view, and the whole rendering pipeline, from HTML to pixels. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rutilium/.github/main/profile/logos/anatase-logo-fond-sombre.svg"><img src="https://raw.githubusercontent.com/rutilium/.github/main/profile/logos/anatase-logo.svg" alt="Anatase" width="150"></picture> | [`anatase`][anatase] | The JavaScript engine: parser, register-based bytecode, interpreter, garbage collector, modules, regular expressions, `Temporal`. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rutilium/.github/main/profile/logos/brookite-logo-fond-sombre.svg"><img src="https://raw.githubusercontent.com/rutilium/.github/main/profile/logos/brookite-logo.svg" alt="Brookite" width="150"></picture> | [`brookite`][brookite] | The CSS engine: syntax, selectors, cascade. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rutilium/.github/main/profile/logos/sagenite-logo-fond-sombre.svg"><img src="https://raw.githubusercontent.com/rutilium/.github/main/profile/logos/sagenite-logo.svg" alt="Sagenite" width="150"></picture> | [`sagenite`][sagenite] | The network stack: HTTP/1.1, HTTP/2, TLS, cookies. |

Rutile, anatase and brookite are three crystal forms of titanium dioxide; sagenite is rutile
grown as fine needles.

**One repository for now.** The code of all four projects currently lives in
[`rutilium/oxyde`][depot], named after the project's former name. The three engines are
crates in its `crates/` folder and will move to repositories of their own later.

## Where Rutilium stands

Progress is read from public test suites, not judged by eye. Figures from the reports
published in the repository, as of the date of each report:

| Measure | Result |
|---|---|
| [test262][test262] (ECMAScript conformance, `anatase`) | 48,501 of 48,795 tests pass (99.4%) |
| [Web Platform Tests, `dom/`][wpt-dom] | 540 of 774 files pass entirely (69.8%) |
| [Web Platform Tests, `html/`][wpt-html] | 2,398 of 7,308 files (32.8%) |
| [Web Platform Tests, CSS layout][wpt-css] | 587 of 2,269 files (25.9%) |
| [Web Platform Tests, `css/` reference tests][wpt-reference] | 3,485 of 7,210 tests (48.3%) |
| [50 popular websites][sites], home page judged from a screenshot | 19 readable (15 November 2026) |

For the Web Platform Tests, the rate counts files in which every subtest passes: it is the
stricter of the two published rates. The other measures and the known gaps are in the
[`conformance/`][conformance] folder. The [roadmap][feuille-de-route] defines three
milestones (alpha, beta, 1.0); alpha has not been reached yet. The reports and the
documentation are currently written in French.

## Try it and contribute

You need Windows and Rust 1.90 or later. From a checkout of the [repository][depot]:

```bash
cargo run --release -p rutilium -- https://example.com
```

The [README][readme] describes the architecture and the caveats,
[CONTRIBUTING.md][contribuer] how the work is done, and [SECURITY.md][securite] how to
report a vulnerability. Rutilium is released under the BSD 3-Clause license.

<!-- Repository address: change it here only, the day the repository is renamed or split. -->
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
