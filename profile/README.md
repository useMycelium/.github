# Mycelium

**Find the input that changes what your code does.**

A fee refactor can pass a test on $10.00 and still drop the fee on $3.34 from one cent to zero. Mycelium compares the two versions and shows the input and both results. For supported Rust functions, Lean can also check that the translated models agree.

### Start here

- [Mycelium Core](https://github.com/useMycelium/mycelium-core) · Run the CLI locally or add a comparison to a pull request.
- [Compare Rust versions](https://usemycelium.tech/advisor?tab=compare) · Try a fee regression or an equivalent rewrite in your browser.
- [Rattle Studio](https://usemycelium.tech/rattle) · Compile a Rattle Solana program, check sample outputs and review a Devnet deployment.

### Run the fee example

With Bun and Lean 4.14.0 installed, try the following commands.

```sh
git clone https://github.com/useMycelium/mycelium-core.git
cd mycelium-core
bun src/cli.ts compare examples/before.rs examples/regression.rs
```

```text
COUNTEREXAMPLE amount=334 -> result=before=1, after=0
```

The example intentionally exits with code 1. Use `examples/refactor.rs` as the second file to try an equivalent change.

[Website](https://usemycelium.tech) · [Contact](mailto:founder@usemycelium.tech)
