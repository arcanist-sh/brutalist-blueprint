+++
title = "Getting started"
description = "Install acme and compile a first program."
weight = 1
+++

acme is fictional, so these commands are too. The page shows how the theme sets headings, code
blocks and tables.

## Install

```sh
curl -fsSL https://example.com/acme/install.sh | sh
acme --version
```

## Compile a program

```rust
fn main() {
    print("hello, world")
}
```

```sh
acme build main.acme -o hello && ./hello
```

## Commands

| Command | What it does |
|---|---|
| `acme build` | Compile to a native binary |
| `acme run` | Compile and run |
| `acme fmt` | Format source files |
| `acme test` | Run the tests |
