# tree-sitter-carp

[![CI](https://github.com/grammar-grove/tree-sitter-carp/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-carp/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for Carp, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [GrayJack/tree-sitter-carp](https://github.com/GrayJack/tree-sitter-carp) and detached from its fork
network. Upstream changes are merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the
last synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

- `%` is read as unquote everywhere, so `(% a 2)` parses as a call whose head is `%a`, not as an operator named `%`.
- The grammar checks the arity of special forms: `sig` accepts only a function type, and `defn` takes a single body
  expression.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE) for the changes made in Grammar Grove. The upstream grammar is under
[BSD-3-Clause](LICENSE-BSD-3-Clause).
