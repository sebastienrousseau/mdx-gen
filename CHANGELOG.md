# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Pre-1.0 caveat: cargo treats every `0.x` bump as fully incompatible. Read the
"Breaking changes" section before upgrading.

## [Unreleased]

### Changed

- **The API docs move to docs.mdxgen.com**, on Cloudflare Workers instead
  of GitHub Pages, through the shared `docs.yml` with `host: cloudflare`.
  `/` and `/mdx_gen` answer with a 301 to `/mdx_gen/index.html`, every
  page gets security headers, a missing page gets a 404 status, and
  doc.mdxgen.com answers with a 301 to the same path on docs.mdxgen.com.

## [0.0.8] - 2026-12-01

### Added

- **Config-file support** (#33, `serde` feature, off by default):
  `Serialize` and `Deserialize` on `MarkdownOptions`,
  `SanitizerConfig`, `CustomBlockConfig`, `CustomBlockType` and
  `ColumnAlignment`. Keys are kebab-case (`enable-lazy-images`), every
  key is optional and falls back to the default, and unknown keys are
  errors. `comrak_options` is left out of the serde surface (comrak's
  `Options` is a third-party type that holds callbacks): a
  deserialized value starts from mdx-gen's default comrak options,
  and extensions are set in code. mdx-gen takes no format crate;
  tests load TOML (`toml`) and JSON (`serde_json`), both
  dev-dependencies only. New example: `config_file`.
- **`CachingProcessor`, an opt-in render cache** (#31, `cache`
  feature, off by default, no new dependencies). It owns one
  `MarkdownOptions` and memoises `process` / `process_with_toc`
  output per document: lookup by a 64-bit hash, then a byte-for-byte
  content check, so a collision re-renders instead of returning the
  wrong page. Bounded LRU, `DEFAULT_CAPACITY` 1000 documents
  (`with_capacity` to change it, `0` to disable); hits and misses
  logged at `debug` and counted by `stats()`; `clear()` resets;
  errors are not cached. `Send + Sync`: a `std::sync::Mutex` covers
  lookup and insert only, rendering runs outside it. The issue
  suggested `lru`, `ahash` and `parking_lot`; the standard library
  covers a whole-document cache at this size, so mdx-gen takes no new
  dependency for it. `cargo bench --features cache --bench
  cache_benchmark` compares cached and uncached renders of the
  README: 19.9 ms uncached against 14.3 µs cached (criterion means,
  Apple A18 Pro under heavy shared load). `process_markdown` and
  friends are unchanged.
- **Heading ids for non-Latin scripts, audited** (#34). Tests now pin
  `Heading::{level, text, id}` and the rendered `id="…"` for headings
  in Latin (with diacritics), Cyrillic, Greek, Arabic, Japanese
  (hiragana and kanji), Chinese, Korean and Thai, plus prefixes,
  de-duplication of repeated CJK headings and mixed-script headings.
  **Decision: keep comrak's anchorizer** rather than add a pluggable
  slugifier. The audit showed it is already Unicode-aware (it keeps
  letters, marks and digits in every script and matches GitHub's
  anchors), so none of the feared empty or colliding ids appear for
  real text. The one gap is a heading with no letters at all (emoji
  or punctuation only): with comrak 1.2 its id is `-1` (repeats
  `-2`, `-3`, ...) rather than empty; the README's new "Heading IDs
  for non-Latin content" section documents it.
- **Lazy-loading images** (#32): `MarkdownOptions::with_lazy_images(true)`
  (field `enable_lazy_images`, default `false`) adds
  `loading="lazy"` and `decoding="async"` to every image rendered
  from Markdown, including images inside enhanced tables and figure
  captions. The attributes are written by an `Image` render hook on
  comrak's formatter, so `src`, `alt` and `title` keep comrak's
  escaping. The default sanitizer now allows `loading` and
  `decoding` on `<img>` (ammonia's defaults strip them).

### Security

- **ammonia 4.2.5 or newer**, which fixes a mutation XSS that combined
  MathML and SVG. mdx-gen sanitizes rendered HTML with ammonia, so the
  requirement floor moves from `4.2.4` to `4.2.5`.
- **url 2.5.9** (RUSTSEC-2026-0592, stack overflow in `Url::origin()`
  on nested `blob:` URLs) and **rustix 1.1.6** (RUSTSEC-2026-0486,
  unsound xattr functions) in `Cargo.lock`. `url` reaches mdx-gen
  through ammonia; `rustix` only through dev-dependencies.
- **comrak 1.2 or newer** (Dependabot #64). comrak 1.2.0 fixes
  quadratic-time parsing of escaped pipes in table cells and of
  failing autolinks (GHSA-7f8r-4rh5-vr5h, regressed in 1.0.0), plus
  further quadratic cases in 1.x. mdx-gen renders untrusted Markdown
  with tables and autolinks on, so the requirement floor moves from
  `1.1` to `1.2`.

### Performance

- **Large documents render 38-47% faster** (#29). A stage profile of
  the 100 KB benchmark document (instructions retired over five
  renders) put syntect highlighting at about 81% of the work and
  ammonia sanitizing at about 30% of the total; comrak parsing was
  under 4%. Code blocks are independent, so documents with at least
  8 distinct blocks per worker now highlight them on up to
  `min(cores, 8)` scoped threads before the render; output is
  byte-identical, and smaller documents never start a thread.
  `MarkdownOptions::with_parallel_highlighting(false)` opts out.
  Median of six interleaved runs (each the fastest of several
  renders), `main` against this release, on an Apple A18 Pro that
  other jobs kept at a load average of 150-180 throughout, so the
  absolute times are inflated and noisy:

  | Document | main | 0.0.8 | Change |
  | :--- | ---: | ---: | ---: |
  | 10 KB | 6.92 ms | 7.26 ms | +4.9% (within noise; fastest runs 6.60 vs 6.46 ms) |
  | 100 KB | 83.5 ms | 49.0 ms | -41% |
  | 500 KB | 505 ms | 314 ms | -38% |
  | 1 MiB | 1246 ms | 661 ms | -47% |

  The benchmark group is `cargo bench --bench markdown_benchmark --
  "Large documents"`. Memory: the prepared highlights for a document
  are held until its render finishes, one extra copy of each code
  block's highlighted HTML.

### Changed

- **Breaking for struct literals:** `MarkdownOptions` has two new
  public fields, `parallel_highlighting` (default `true`) and
  `enable_lazy_images` (default `false`). Code that builds it with
  `MarkdownOptions::default()` or `new()` and the builders is
  unaffected; a struct literal that lists every field needs
  `..Default::default()`.
- `html-escape` 0.3.1 and `log` 0.4.35, from Dependabot.
- comrak 0.59.0 (was 0.56), from Dependabot (#54, folded in via
  #55).
- **Breaking for code that names comrak types:** comrak moves from
  0.59 to 1.1 (Dependabot #62). `MarkdownOptions::comrak_options` and
  `with_comrak_options` take comrak 1.x `Options`, so callers that
  build them need comrak 1.x too. Rendered output is unchanged: the
  syntect adapter keeps the same `<pre>`/`<code>` tags and highlighted
  spans, and the full test suite passes as before.
- `regex` 1.13.2, from Dependabot (#61).
- comrak 1.2.0 and the dev-only `toml` 1.2.3, from Dependabot (#64).
  comrak 1.2 never emits an empty header id: a heading with no
  letters, marks or digits now gets `-1` instead of an empty id, and
  repeats get `-2`, `-3`, ... instead of `-1`, `-2`, ... Headings with
  any letter or digit keep the ids they had.
- **Coverage uses tarpaulin's `llvm` engine** in CI
  (`coverage-engine: llvm` on the shared `rust-ci.yml` call). The
  default `ptrace` engine attributes lines through debug info, so a
  dependency-only change could start counting lines such as `impl`
  headers and move the Codecov project figure without a source
  change.
- **Scope decision: mdx-gen is a CommonMark + GFM to HTML library,
  not an MDX compiler** (#30, option A). The README, the crate docs
  and the Cargo `description` now say so and point to the `mdxjs`
  crate for JSX-in-Markdown. The name stays; renaming the crate
  (option C) would strand existing users for no functional gain, and
  embedding an MDX compiler (option B) would put JavaScript-component
  evaluation in front of the sanitizer. A test pins the current
  behaviour: JSX tags are raw HTML and the default sanitizer removes
  them.

### Removed

- The vendored `crates/commons/` copy of euxis-commons 0.0.3 (#56).
  It was excluded from the workspace and nothing built, tested or
  documented it; mdx-gen stopped depending on it in 0.0.6.
  `crates/yaml_safe/` stays parked.

## [0.0.7] - 2026-11-01

### Security

- **ammonia 4.2.4 or newer** for RUSTSEC-2026-0373 (case-sensitive CSS
  `url()` matching), RUSTSEC-2021-0157 (incorrect escaping of CSS
  `url("")` in style attributes), and RUSTSEC-2021-0158 (XSS through SVG
  `animateMotion`, `animateTransform` and `animateColor`). mdx-gen
  sanitizes rendered HTML with ammonia, so the requirement floor moves
  from `4.1` to `4.2.4`, and downstream users cannot resolve an affected
  version through mdx-gen.

### Changed

- **comrak 0.56.0** (was `0.55`) and **html-escape 0.3.0** (was `0.2`),
  aligning the Markdown AST engine with `html-generator` and
  `staticdatagen` so downstream builds compile a single `comrak`
  version.
- **Breaking: the MSRV is now Rust 1.89.0** (was 1.88.0), one floor
  shared with the maintainer's other Rust crates.

## [0.0.6] - 2026-10-09

### Security

- **comrak 0.55.0 for GHSA-xg9p-p4jc-c46g (high).** With
  `extension.autolink` on, comrak 0.54 and earlier linked bare email
  addresses by recursing once per address, so a paragraph of about
  2,000 of them overflowed a 512 KiB thread stack and aborted the
  process (a stack overflow cannot be caught as a panic), and a URL
  followed by many `)` took quadratic time. mdx-gen leaves autolink
  off by default, but callers that turn it on (html-generator does)
  passed both paths through. The floor is now `comrak = "0.55"`, and
  `tests/test_autolink_dos.rs` renders 3,000 bare emails on a 512 KiB
  thread: it aborts on comrak 0.52 and 0.54 and passes on 0.55.
  mdx-gen never set comrak's `tagfilter` (deprecated in 0.55, removed
  in 0.56); raw HTML is still stripped by the ammonia sanitizer unless
  the caller opts in with `with_unsafe_html(true)`.

### Changed

- Bumped `html-escape` 0.2.14 -> 0.2.15 in the minor-and-patch group.
- Lockfile: `ammonia` 4.1.4 -> 4.2.1, `log` 0.4.33 -> 0.4.34 and
  `thiserror` 2.0.20 -> 2.0.21 (Dependabot #49, which proposed
  `ammonia` 4.2.0; 4.2.1 adds the CSS sanitization fix released on
  2026-10-03). The declared requirements are unchanged.

### Fixed

- `cargo test --no-default-features` builds and passes: the `styling`
  and `gallery` examples declare `required-features =
  ["syntax_highlighting"]`, the two tests that assert syntect's class
  spans are gated on that feature, and the README (whose examples use
  it) becomes the crate docs only when the feature is on. The
  `extensions` module docs no longer link to the feature-gated
  `highlight` module, so rustdoc builds without it too.
- `cargo run --example all` no longer tries `blog`, `typed` and
  `site`, which were removed in 0.0.4, so it exits 0.
- `make lint` passes: each integration-test crate has a crate-level
  doc comment, which its `--deny missing_docs` requires.

### Internal

- `deny.toml`: six licence allowances that no dependency uses were
  removed, so `cargo deny check` no longer warns about them.

## [0.0.5] — 2026-07-03

### Security

- **Raw-HTML pass-through is now OFF by default.**
  `MarkdownOptions::default()` and `default_markdown_options()` set
  `allow_unsafe_html = false`, so raw HTML in Markdown input (e.g.
  `<script>alert(1)</script>`) is sanitized with ammonia unless the
  caller explicitly opts in via `with_unsafe_html(true)`. Previous
  releases defaulted to `true`, silently passing attacker-controlled
  HTML through for callers who never touched the knob — despite the
  README documenting a safe default. The internal comrak render pass
  still runs with `render.unsafe = true` (required for mdx-gen's own
  generated markup — alert divs, responsive-table wrappers), but that
  pass-through is scoped to generated output by the ammonia
  allow-list; user-supplied dangerous HTML never survives the safe
  default. Callers who feed **trusted** Markdown and rely on raw HTML
  pass-through must now opt in explicitly:
  `MarkdownOptions::default().with_unsafe_html(true)`.

### Changed

- Sanitizer allow-list: `language-mermaid`, `language-geojson`,
  `language-topojson`, and `language-stl` classes on `<code>` are now
  preserved, so diagram-tagged code blocks keep their styling hook
  under the safe default when `enable_diagrams` is off.

### Fixed

- `unused_imports` warning (`RenderPlugins`) when building with
  `--no-default-features`.
- `test_validation_unknown_syntax_theme` now feature-gated on
  `syntax_highlighting`; it asserted a syntect-only validation check
  and failed under `--no-default-features`.

## [0.0.4] — 2026-04-24

First crates.io-shipping release of the 0.0.x line. `0.0.3` was tagged
locally but never published because the root `mdx-gen` crate depended
on two workspace members (`crates/commons`, `crates/yaml_safe`) that
were set to `publish = false`, so `cargo publish` could not resolve
them on the registry. `0.0.4` removes both dependencies and ships as
a self-contained crate.

### Breaking

- **`yaml_support` feature removed.** `mdx_gen::frontmatter` and the
  three frontmatter-using examples (`blog`, `typed`, `site`) are gone.
  The vendored `crates/yaml_safe/` parser remains on disk as reference
  for the upcoming standalone replacement but is not a workspace
  member and not a dependency of `mdx-gen`.
- **`commons` dependency removed.** The only two modules mdx-gen used
  (`commons::error`, `commons::validation`) have been surgically
  inlined. `ValidationError` and `Validator` are now
  [`mdx_gen::validation::ValidationError`](crate::validation::ValidationError)
  and [`mdx_gen::validation::Validator`](crate::validation::Validator).
  `From<commons::error::CommonError> for MarkdownError` and
  `From<commons::validation::ValidationError> for MarkdownError` are
  gone; `From<ValidationError>` and
  `From<Vec<(String, ValidationError)>>` remain against the inlined
  types. The vendored `crates/commons/` sits on disk as reference.
- **`MarkdownError::FrontmatterError` variant removed** — no longer a
  meaningful failure mode now that frontmatter parsing is out of tree.
- **Workspace shrunk to `members = ["."]`.** `crates/commons` and
  `crates/yaml_safe` are in `exclude`, preserved but not built.

### Fixed

- `cargo publish --dry-run` now succeeds for the root crate — the
  underlying blocker that kept `0.0.3` unpublished.
- Release CI: job-level permissions (`contents` / `id-token` /
  `attestations`) now granted on the reusable-workflow caller so
  `workflow_dispatch` no longer fails at startup.

## [0.0.3] — 2026-04-24

A full rewrite of mdx-gen's internals plus a ground-up refresh of the
developer experience. Replaces the legacy regex-based processing with
an AST-level pipeline, adds a hardened sanitizer, streaming / ToC /
plain-text / mermaid APIs, and vendors the EUXIS `commons` + `yaml_safe`
utilities into a workspace.

### Breaking

- **MSRV raised to 1.88.0** (from 1.85.0). Required by the newly vendored
  `commons` crate (edition 2024). `build.rs`, `Cargo.toml` `rust-version`,
  and the README install note all updated in lockstep.
- **Syntax highlighter switched to class-based output.** Code blocks now
  render as `<span class="…">` tokens instead of inline
  `style="color:#…"`. Callers must serve a matching stylesheet — generate
  one with the new `mdx_gen::theme_css(theme_name)` helper. CSS that
  targeted the old inline-style output needs to switch to syntect's
  [`ClassStyle::Spaced`](https://docs.rs/syntect/latest/syntect/html/enum.ClassStyle.html)
  class names.
- **Sanitizer no longer permits `style` on any tag.** With class-based
  highlighting nothing in the pipeline emits `style="…"` any longer, and
  the global allowance was a clickjacking / UI-redress vector for raw
  HTML in untrusted Markdown. Opt back in (trusted content only) via
  `SanitizerConfig::with_generic_attribute("style")`.
- **Frontmatter requires `---` at byte 0.** Leading whitespace before the
  opening delimiter no longer triggers detection — matches Jekyll, Hugo,
  and most CommonMark front-matter consumers. Strip leading whitespace
  upstream if you depended on the previous forgiving behaviour.
- **`MarkdownOptions::validate` signature change.** Now returns
  `Result<(), Vec<(String, ValidationError)>>` and runs nine consistency
  checks via `commons::validation::Validator`; every failing check
  surfaces with its field name. The pipeline converts the resulting
  `Vec` into a single `MarkdownError::InvalidOptionsError` via a new
  `From` impl so `process_markdown` callers see the same error shape.
- **`MarkdownOptions::default()` is now internally consistent.** Default
  comrak options enable `extension.table = true` to match the default
  `enable_enhanced_tables = true`. Previously the combination tripped
  `validate()` and required callers to either disable enhanced tables
  or wire comrak tables by hand.

### Added

- **AST-level processing pipeline.** Parse → custom-block transform →
  diagram transform → ToC collection → table enhancement → comrak render
  → sanitize. Every transformation happens on the comrak AST rather than
  as post-render regex on HTML.
- `process_markdown_to_writer<W: Write>(content, &mut writer, options)`
  — streams rendered HTML directly into any `std::io::Write` sink,
  skipping the intermediate `String` allocation. Sanitised path uses
  `ammonia::Document::write_to()` end-to-end.
- `process_markdown_with_toc(content, options) -> (String, Vec<Heading>)`
  and the streaming variant `process_markdown_with_toc_to_writer`. Both
  return a document-order outline alongside the HTML, with anchor ids
  that match what comrak renders, including dedup suffixes (`-1`, `-2`).
- `process_markdown_to_plain_text` — AST-walking text extractor for
  search indexes, excerpts, reading-time calculation. Captures inline
  code and fenced code-block literals; inserts space separators between
  structural elements.
- `Heading { level, text, id }` and the building-block walker
  `collect_headings(root, prefix)`.
- `SanitizerConfig` — typed extension point for the ammonia allow-list
  (extra tags, per-tag attributes, generic attributes, per-tag allowed
  classes) without leaking `ammonia::Builder` through the public API.
  Per-tag class restriction correctly swaps the tag out of the permissive
  default mode.
- `theme_css(theme_name) -> Option<String>` for generating a stylesheet
  matched to the class-based highlighter output.
- `SyntectAdapter::theme_name()` so callers can recover the resolved
  theme after fallback.
- `MarkdownError::IoError(std::io::Error)` with `From` impls for `?`
  propagation through writer-based entry points.
- **Mermaid diagram rendering.** Fenced code blocks tagged `mermaid` are
  rewritten into sanitizer-safe `<pre class="mermaid">…</pre>` containers
  that a small client-side JS module hydrates into inline SVG at
  page-load time. Mirrors how github.com renders mermaid in READMEs.
  Enable with `MarkdownOptions::with_diagrams(true)`; embed
  `mdx_gen::hydration_script_html()` once per page. New `mdx_gen::diagrams`
  module + `examples/diagrams.rs` showcase all nine mermaid kinds —
  flowchart, sequence, ER, class, state, gantt, git graph, user journey,
  pie — each with a "when to use" blurb.
- **Comprehensive `MarkdownOptions::validate`.** Nine consistency checks:
  1. `enable_enhanced_tables = true` requires `comrak.extension.table`.
  2. `syntax_theme` (if set) must be a bundled syntect theme.
  3. `syntax_theme` set with `enable_syntax_highlighting = false` is
     rejected (silent no-op otherwise).
  4. `sanitizer_config` set with `allow_unsafe_html = true` is rejected
     (sanitizer would never run).
  5. `header_ids` prefix rejects whitespace and HTML-breaking characters
     (`"`, `'`, `<`, `>`, `&`, `=`).
  6. `sanitizer_config.extra_tags` / `extra_tag_attributes` must use
     valid HTML tag / attribute names.
  7. `sanitizer_config.extra_generic_attributes` must be valid HTML
     attribute names.
  8. `sanitizer_config.extra_allowed_classes` tags must be valid; class
     values must be non-empty without whitespace or quotes.
  9. `custom_block_config.class_overrides` values must be non-empty
     without whitespace/quotes; `title_overrides` values must be
     non-blank.
- **Vendored `crates/commons/`** — EUXIS ecosystem shared utilities
  (error, validation, time, retry, fs, env, logging, collections, config,
  id). `publish = false` so mdx-gen can evolve against the source without
  a separate registry release. Pulled in with `error` + `validation`
  features only for now.
- **Vendored `crates/yaml_safe/`** — replaces the previous in-tree YAML
  parser. Adds block-style sequences under mapping keys, literal/folded
  block scalars, anchors + aliases + merge keys (`<<`), and multi-document
  YAML (`DocumentIter`). The frontmatter examples switched to idiomatic
  block YAML accordingly.
- `impl From<commons::error::CommonError> for MarkdownError` — the
  EUXIS-wide error type flows through `?` into mdx-gen's `Result` types.
  Domain-specific variants stay intact (`InvalidInput`/`Parse` →
  `ParseError`, `Io` → `IoError`, rest → `ConversionError` with Display
  preserved).
- `impl From<commons::validation::ValidationError> for MarkdownError`
  for the validation bridge.
- `fuzz/` workspace with three `libfuzzer-sys` targets
  (`process_markdown`, `custom_blocks`, `sanitize_roundtrip`). Run with
  `cargo +nightly fuzz run <target>` from `fuzz/`.
- **18 standalone examples in `examples/`** covering every public
  surface: `basic`, `quickstart`, `blog`, `typed`, `docs`, `alerts`,
  `cms`, `security`, `site`, `diagrams`, `styling`, `gallery`,
  `streaming`, `pipe`, `search`, `bulk`, `errors`, plus an `all` runner.
- `examples/support.rs` — shared spinner + checkmark helper for example
  output, ported from the noyalib idiom.
- Sanitizer allow-list extended with `pre.mermaid` so mermaid containers
  survive `allow_unsafe_html = false`.

### Changed

- `comrak` 0.50 → 0.52. The deprecated `extension.header_ids` field is
  now `extension.header_id_prefix`; mdx-gen forwards the value
  transparently.
- `criterion` (dev-dep) 0.5 → 0.8. `criterion::black_box` deprecated in
  favour of `std::hint::black_box`; the bench was updated.
- Default features now include `yaml_support` so `cargo run --example
  blog` works out of the box. Use `--no-default-features` for a minimal
  build.
- **CDN host migrated** from `https://kura.pro/mdx-gen/images/` to
  `https://cloudcdn.pro/mdx-gen/v1/` across `src/lib.rs` (favicon +
  logo), `README.md`, and `TEMPLATE.md`.
- Closed PR #17 (pre-release proposal to add commons) — the vendored +
  migrated form landed directly on this branch.

### Performance

- `ammonia::Builder` constructed once per process via
  `LazyLock<Builder<'static>>` instead of per-call. The configuration is
  all `'static` strs, so `Builder::clean(&self, …)` reuses a single
  builder for every default-config sanitize.
- Table enhancement moved to AST-level (a pre-render pass over comrak
  nodes) rather than post-render regex on rendered HTML.
- Literal-string `<table>` / `</table>` regex replacements switched to
  `str::replace`. The capturing `<td …>` rewrite stays as a regex — it
  genuinely needs pattern capture.
- Pipeline body factored into a private `pipeline()` helper so every
  public entry point shares one implementation.

### Security

- `cargo-fuzz` scaffolding for ongoing parser hardening. 0 crashes
  across ~2.3 M iterations on the initial smoke run.
- `style` attribute removed from the default sanitizer allow-list (see
  Breaking). Regression test asserts a `position:fixed` overlay is
  stripped.
- Input size cap (`DEFAULT_MAX_INPUT_SIZE = 1 MiB`, overridable via
  `with_max_input_size`). Oversized input returns
  `MarkdownError::InputTooLarge`.
- Math (`extension.math_dollars`) and footnote (`extension.footnotes`)
  output survive sanitization — verified by regression tests that feed
  real comrak output through the default sanitizer.
- `examples/security.rs` — dedicated red-team scenario covering XSS via
  `<script>`, `on*` event handlers, clickjacking via inline style,
  `javascript:` / `data:` URLs, oversized input via the cap, and deeply
  nested blockquote bombs.

### Tests & coverage

- **857 tests pass** across the workspace (`cargo test --workspace
  --all-features`): mdx-gen lib + integration + doc-tests, `commons`
  unit + env integration (13 tests in `crates/commons/tests/
  env_mutation.rs`, isolated from the library's `forbid(unsafe_code)`),
  `yaml_safe` unit + integration + coverage suite.
- **Workspace line coverage: 95.64 %** (`cargo llvm-cov --workspace
  --all-features`). Every file sits at ≥ 95 % except the explicitly
  excluded `yaml_safe/src/de.rs` (85.71 %, the upstream parser).

### CI / tooling

- `rust-toolchain.toml` pins `stable` with `clippy` + `rustfmt`
  components.
- `.githooks/pre-push` runs `cargo fmt --check`, `cargo clippy
  --all-targets --all-features --workspace -- -D warnings`, and `cargo
  test --workspace --all-features --no-fail-fast` before every push.
  Opt-in: `git config core.hooksPath .githooks`.
- Workflow consolidation: old per-job `.github/workflows/{audit,check,
  coverage,document,lint,release,test}.yml` replaced with a single
  `ci.yml` that delegates to the centralised `sebastienrousseau/
  pipelines/.github/workflows/rust-ci.yml`.
- **GitHub Pages migrated to Actions-based deployment** via the shared
  `docs.yml` pipeline with `cname: doc.mdxgen.com`. The `gh-pages`
  branch is retired.
- `codecov.yml` — project and patch checks marked `informational: true`
  until the first upload on `main` establishes a baseline; targets
  (90 % project / 85 % patch) stay in place for post-merge tightening.

### Internal

- `#![deny(missing_docs)]` enforced on the public crate; every public
  item carries a docstring.
- `deny.toml` added for `cargo-deny` (license allow-list, advisory deny
  + `yanked = "deny"`, wildcard bans, crates.io-only sources).

### Closed

- Closed 8 stale Dependabot PRs (#17, #19–#26). Two (`comrak`,
  `criterion`) applied here; six obsoleted by the consolidated CI
  workflow + dropped `toml` dependency on `feat/v0.0.3`.

[Unreleased]: https://github.com/sebastienrousseau/mdx-gen/compare/v0.0.8...HEAD
[0.0.8]: https://github.com/sebastienrousseau/mdx-gen/compare/v0.0.7...v0.0.8
[0.0.7]: https://github.com/sebastienrousseau/mdx-gen/compare/v0.0.6...v0.0.7
[0.0.6]: https://github.com/sebastienrousseau/mdx-gen/compare/v0.0.5...v0.0.6
[0.0.5]: https://github.com/sebastienrousseau/mdx-gen/compare/v0.0.4...v0.0.5
[0.0.4]: https://github.com/sebastienrousseau/mdx-gen/compare/v0.0.3...v0.0.4
[0.0.3]: https://github.com/sebastienrousseau/mdx-gen/releases/tag/v0.0.3
