# Misaki-RS

[![Crates.io](https://img.shields.io/crates/v/misaki-rs)](https://crates.io/crates/misaki-rs)
[![CI](https://github.com/MicheleYin/misaki-rs/actions/workflows/ci.yml/badge.svg)](https://github.com/MicheleYin/misaki-rs/actions/workflows/ci.yml)


**misaki-rs** is a self-contained Rust port of the [Misaki](https://github.com/hexgrad/misaki) G2P (Grapheme-to-Phoneme) engine, with its English pipeline brought to feature parity with Misaki 0.9.4.

It is designed for TTS models like **Kokoro**, providing Part-of-Speech-aware phonemization for US and British English.

## Features

- **Self-Contained**: All lexicons, dictionaries, and Part-of-Speech tagger weights are embedded directly into the binary at compile time. No external resource files are required at runtime.
- **Misaki Compatibility**: Ports Misaki 0.9.4's English phonemization behavior, including its spaCy-compatible tokenizer, normalization, and POS tagger.
- **POS-Aware Phonemization**: Handles heteronyms (words with different pronunciations based on context, e.g., *object* as a noun vs. verb).
- **Multi-Dialect Support**: Supports both **US English** (en-us) and **British English** (en-gb).
- **Morphological Stemming**: Intelligent handling of suffixes (plurals, past tense, continuous tense). Other rules may be added in the future. Currently those are:
    -  s plural stemming
    - ed past tense stemming
    - ing continuous tense stemming
- **Number Conversion**: Automatically converts numeric values into their spoken word equivalents.
- **Optional espeak fallback** (feature `espeak`, enabled by default): Uses [espeak-ng](https://github.com/espeak-ng/espeak-ng) for out-of-vocabulary words.
- **Optional silver / British lexicons** (features `silver` and `gb`, enabled by default): leave them out of slim or GPL-cautious builds (see [#34](https://github.com/MicheleYin/misaki-rs/issues/34)).


## Cargo features

| Feature | Default | Effect |
|---------|---------|--------|
| `espeak` | yes | Link `espeak-rs` and use espeak-ng for OOV words |
| `silver` | yes | Embed `us_silver.json` (and `gb_silver.json` when `gb` is on) |
| `gb` | yes | Embed British lexicons and enable `Language::EnglishGB` |

`us_gold.json` is always embedded. Plain `misaki-rs = "0.12.0"` gets the full default bundle. Runtime clearing of `lexicon.silvers` does not shrink the binary — disable the `silver` / `gb` features instead.

## Unknown words and fallback

With the default `espeak` feature enabled, an out-of-vocabulary word is sent to espeak-ng and its IPA output is converted to the engine's phoneme set. If espeak is disabled or unavailable, unresolved words keep `None` phonemes and the assembled phoneme string uses the configured unknown marker (`G2P::unk`, ❓ by default). You can provide a different fallback with `G2P::with_fallback`.


## Testing espeak

To check that the espeak fallback is working, run the espeak-enabled tests:

```bash
cargo test test_ebook_with_espeak -- --nocapture
```

Without a fallback, an out-of-vocabulary word remains unresolved and uses `G2P::unk` in the assembled phoneme string. It is not spelled letter-by-letter.

## Rust and Python comparison samples

These US English samples were rerun with Rust and Python Misaki 0.9.4. Rust's default features enable espeak plus silver and GB lexicons; build with `--no-default-features --features "silver,gb"` to keep full lexicons without espeak. In Python, `fallback=None` disables fallback and `espeak.EspeakFallback` enables it. The phoneme strings below match in both implementations and fallback modes.

For words in the lexicon, enabling fallback does not change the result:

### “Please read the report I read yesterday.”

- Rust, no espeak: `plˈiz ɹˈid ðə ɹəpˈɔɹt ˌI ɹˈɛd jˈɛstəɹdˌA.`
- Rust, espeak: `plˈiz ɹˈid ðə ɹəpˈɔɹt ˌI ɹˈɛd jˈɛstəɹdˌA.`
- Python, no fallback: `plˈiz ɹˈid ðə ɹəpˈɔɹt ˌI ɹˈɛd jˈɛstəɹdˌA.`
- Python, espeak: `plˈiz ɹˈid ðə ɹəpˈɔɹt ˌI ɹˈɛd jˈɛstəɹdˌA.`

### “They record a record every week.”

- Rust, no espeak: `ðˌA ɹəkˈɔɹd ɐ ɹˈɛkəɹd ˈɛvəɹi wˈik.`
- Rust, espeak: `ðˌA ɹəkˈɔɹd ɐ ɹˈɛkəɹd ˈɛvəɹi wˈik.`
- Python, no fallback: `ðˌA ɹəkˈɔɹd ɐ ɹˈɛkəɹd ˈɛvəɹi wˈik.`
- Python, espeak: `ðˌA ɹəkˈɔɹd ɐ ɹˈɛkəɹd ˈɛvəɹi wˈik.`

### “qzxwv”

- Rust, no espeak: `❓`
- Rust, espeak: `kjˌuzˌiˈɛksdˌʌbᵊljˌuvˈi`
- Python, no fallback: `❓`
- Python, espeak: `kjˌuzˌiˈɛksdˌʌbᵊljˌuvˈi`

## Installation

Add this to your `Cargo.toml`:

```toml
[dependencies]
misaki-rs = "0.12.0"
```

**No espeak, full US+GB lexicons** (parity / lexicon-only builds):

```toml
[dependencies]
misaki-rs = { version = "0.12.0", default-features = false, features = ["silver", "gb"] }
```

**Minimal / GPL-cautious** (US gold only — about ~10 MB less JSON; no silver, no British, no espeak):

```toml
[dependencies]
misaki-rs = { version = "0.12.0", default-features = false }
```

> Note: bare `default-features = false` used to keep all dictionaries while only dropping espeak. From 0.12.0 it is US-gold-only; re-enable `silver` and/or `gb` explicitly if you still want them without espeak. Plain `misaki-rs = "0.12.0"` is unchanged.

## Quick Start

```rust
use misaki_rs::{G2P, Language};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let g2p = G2P::new(Language::EnglishUS);
    let (phonemes, tokens) = g2p.g2p("Hello, world! 123")?;
    println!("US Phonemes: {}", phonemes);

    let g2p_gb = G2P::new(Language::EnglishGB);
    let (phonemes_gb, _) = g2p_gb.g2p("The schedule is full.")?;
    println!("GB Phonemes: {}", phonemes_gb);

    Ok(())
}
```

## Custom OOV fallback

If you want to override the default out-of-vocabulary behavior, inject your own fallback implementation by implementing the `Fallback` trait and passing it to `G2P::with_fallback`.

```rust
use misaki_rs::{fallback::FallbackError, Fallback, G2P, Language};

struct CustomFallback;

impl Fallback for CustomFallback {
    fn phonemize(&self, word: &str) -> Result<String, FallbackError> {
        // Replace this with your own phoneme generation logic.
        Ok(format!("custom:{word}"))
    }
}

fn main() {
    let g2p = G2P::with_fallback(Language::EnglishUS, Some(Box::new(CustomFallback)));
    let (phonemes, _) = g2p.g2p("qzxwv");
    println!("{}", phonemes);
}
```

This is useful when you want a custom pronunciation source, a dictionary lookup, or a second-pass rule engine for unknown words instead of the built-in `espeak` fallback.

## Pronunciations

The original misaki project had very few words and some were not pronunced correctly. Here I updated the original pronunciation dict to include more words and correct pronunciations using eSpeak.

## Misaki parity

The English pipeline is tested against Misaki 0.9.4 using frozen differential fixtures. **US and British** phoneme output and per-token phoneme attribution each match on 122 adversarial examples, 700 prose examples, and 900 held-out examples. The spaCy-compatible tokenizer and POS tagger are also checked against 20,959 tokens across 822 sentences.

Run the lexicon-pinned parity suite (espeak off, silver+gb on) with:

```bash
cargo test --no-default-features --features "silver,gb"
```

See [PARITY.md](PARITY.md) for the test methodology and coverage details.

## Continuous integration

Every pull request and push to `main` runs GitHub Actions (`.github/workflows/ci.yml`):

- `cargo test --no-default-features --workspace --all-targets` plus `--doc` — stock misaki 0.9.4 parity gate (lib, integration, bins, doctests)
- Same suite with default features and espeak-ng installed, plus `cargo build --examples`

Codacy quality analysis on PRs is unchanged (Codacy GitHub App). CI adds the library test gates Codacy does not run. Mark the CI jobs as required checks in branch protection if you want merges blocked on failures.

## Scope

This repository aims to provide a lightweight and efficient alternative to ONNX-based phonemizers for Rust applications. It eliminates the need for external C++ dependencies or large model files by porting the logic and data into native Rust.

## License

This project is based on the original Misaki library. See the original repository for licensing details regarding the underlying dictionary data.
