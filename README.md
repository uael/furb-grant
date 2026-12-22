# furb-grant

A limit of spend for [furb](https://github.com/uael/furb). It pauses a chain when its answers cost more than the dollars
that you give, or when one answer fills more of the window of the model than you allow.

furb carries this kit, so you install nothing to use it. A chain loads it when its work needs it:

```python
await skill("grant")
```

A later word then sets the limit:

- `grant(5)` pauses the chain when its answers cost 5 dollars from now on.
- `grant(share=0.5)` pauses it when one answer reads half of the window of its model.
- `grant(5, 0.5)` does both.

Each answer tells the model the dollars so far. A pause holds until you wake the chain, and a new `grant` takes the
place of the one before it.

[`grant.pyi`](grant.pyi) is the contract: it says each law of the limit.

## Run another version

Clone this repository, change it, and give its folder in `.furb/config.json` of your project. It then plays in place of
the one that furb carries:

```json
{ "skills": { "grant": "path/to/furb-grant" } }
```

## Test a change

The suite runs in a clone of furb, on the engine and the helpers of furb. Commit your change, then run these commands
in the clone of furb:

```sh
rm -r .agents/skills/grant && mkdir .agents/skills/grant
git -C path/to/furb-grant archive HEAD | tar -x -C .agents/skills/grant
cargo xtask test python -- .agents/skills/grant --no-cov
```

Each sentence of `grant.pyi` has one test in `test/`, whose docstring is that sentence. The workflow of this
repository runs the same suite on the commit of furb that `FURB` names there.

## Give a change to furb

furb carries a copy of this repository at one commit. After a change lands here, name its commit in
[`.agents/skills/pins.toml`](https://github.com/uael/furb/blob/main/.agents/skills/pins.toml) of furb, and run
`cargo xtask pins --fetch` there.

## License

[AGPL-3.0-only](LICENSE), as furb.
