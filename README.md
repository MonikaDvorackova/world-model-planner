# World Model Planner

[![CI](https://github.com/MonikaDvorackova/world-model-planner/actions/workflows/ci.yml/badge.svg)](https://github.com/MonikaDvorackova/world-model-planner/actions/workflows/ci.yml) · [MIT license](LICENSE)

## Overview

A Rust implementation of a cross-entropy-method planner over a fixed, hand-specified linear dynamics surrogate. Optimizes action sequences and adds a simple uncertainty penalty to predicted cost.

## Quickstart

```sh
cargo run --release
```

## Verification

```sh
cargo test --all-targets
```

## Scope and limitations

Fixed linear surrogate; no model training or real-environment validation.

## Portfolio

Part of the [engineering prototype collection](https://github.com/MonikaDvorackova/MonikaDvorackova/blob/main/ENGINEERING.md).
