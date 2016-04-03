This is a rough sketch of the scijs style guide. Once complete, this will become the README for scijs/contributing.

TO DO: integrate polishing guidelines at: https://github.com/scijs/contributing/issues/26

## Semver

- Follow [semver](http://semver.org/)
- Dependencies should have version `>= 1`
- All dependencies should use caret `^`
- When published, your package should have version `>= 1.0.0`

## package.json
- Include issue URL
- Include repo URL
- Include keywords
 - Guidelines (`"scijs"`, `"linearalgebra"` vs. `"linear-algebra"` vs. `"linear algebra"`?)
- License (= MIT, see below)
- cwise dependency as browserify transform:
 - `"browserify": {"transform": ["cwise"]}

## Design

- How much to include in a single repo. Are we happy with lots of functions in the root directory so that they can be included in a `ndarray-blas-level1/axpy`-style format? My feeling is that separate repos are more intellectually satisfying but cause big maintenance headaches.

## Badges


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
- Under what circumstances is it reasonable (or even preferable) to harvest code from netlib or other sources? Can GPL-like or patented code be used as long as large caveats are noted?

## Package naming

- `ndarray-` for ndarray-compatible modules, `scijs-` for everything else.

## Error handling

- Bad input: `throw new Error('message with meaningful details about the bad input, i.e. "Expected a String for xxx but got an Array.")
- Failed execution (e.g. divide by zero): Where applicable, return early with falsey output but do not throw an exception.

## ndarray-specific concerns

- How and when should functions accept ndarrays vs. plain arrays. This is one of the biggest sticking points. Let's develop guidelines that steer these decisions.
- Priorities:
 - Should handle (relatively inefficient) `get`/`set` format first
 - Should then optimize for non-get-set ndarrays

## Testing

- [`mocha`](https://mochajs.org/) or [`tape`](https://github.com/substack/tape)
 - pros? cons? comparison? `tape` is great but the resulting tests always strike me as kinda dense, but maybe that's an unrelated style issue.
- `.travis.yml`: Should contain the following node versions, at least. Some dev dependencies may fail for very old version of node (< 0.8). Should this be dealt with somehow?

```yaml
language: node_js
node_js:
  - "5"
  - "5.1"
  - "4"
  - "4.2"
  - "4.1"
  - "4.0"
  - "0.12"
  - "0.11"
  - "0.10"
  - "iojs"
```

## Benchmarks

- Style decisions that heavily obfuscate (i.e. manual pointers for ndarrays or dynamic code evaluation) should be motivated and validated by numbers, not random ideas.
- Preferred utility? Is [`scijs-benchmark`](https://github.com/rreusser/scijs-benchmark) valid at all? Should we just use [Benchmarkjs](https://benchmarkjs.com/) like everyone else?