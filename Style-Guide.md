This is a rough sketch of the scijs style guide. Once complete, this will become the README for scijs/contributing.

## README sections

- Introduction
- Examples
- Installation
- API ("Usage"?)
- Contributing
- License
- Authors

## Licensing/Attribution

- Unless otherwise specified: &copy; 201X. Scijs Authors. MIT License.

## Package naming

- `ndarray-` for ndarray-compatible modules, `scijs-` for everything else.

## Testing

- [`mocha`](https://mochajs.org/) or [`tape`](https://github.com/substack/tape)
 - pros? cons? comparison? `tape` is great but the resulting tests always strike me as kinda dense, but maybe that's an unrelated style issue.