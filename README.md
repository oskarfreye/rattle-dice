# dice

A small program on a proved random number generator, for the programs that every Rattle 0.1.x has to keep building ([#794](https://github.com/rattle-foundation/rattle/issues/794)).

- `rand/` is `@rattlebell/rand` 0.1.1 from [rattlebell/fundamentals](https://github.com/rattlebell/fundamentals/tree/e85c81d/packages/rand), written by iOSonntag. No line of code or proof is changed. `lemmas/` lies in `specs/Lemmas/` here, where `cargo rattle` looks for it.
- `demo/` rolls dice, shuffles cards and prints the first words of the generator. `demo/src/tests.rt` is the package's own test, without the part that needs a helper from that repository.

```sh
cargo rattle prove
cargo rattle test
cargo rattle run     # prints expected.txt
```

No network, no files, no dependency but `std`. Apache-2.0.
