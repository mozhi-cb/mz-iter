# mz_iter

Higher-order iteration helpers for Mozhi: `map`/`filter`/`reduce` style
transforms and predicates that take arrays and user closures. Every function
validates its arguments and returns a structured `{ok: false, error: ...}`
map for invalid input instead of aborting; on success the transformed value
is returned directly.

## Install

```
mz i github:mozhi-cb/mz-iter@v1.0.0
```

## Quick start

```mozhi
import mz_iter

let doubled = mz_iter.map_arr([1, 2, 3], fn(x) { return x * 2 })
echo(string(doubled))  # [2, 4, 6]

let total = mz_iter.reduce_arr([1, 2, 3], fn(acc, x) { return acc + x }, 0)
echo(string(total))    # 6
```

## API

### any(arr, f) -> bool | {ok: false, error: string}
`true` if `f(x)` is truthy for at least one element (short-circuits).
Errors when `arr` is not an array or `f` is not a function.
Example: `any([1, 2, 3], fn(x) { return x > 2 })` → `true`.

### all(arr, f) -> bool | {ok: false, error: string}
`true` if `f(x)` is truthy for every element (short-circuits); `true` for an
empty array. Errors on invalid arguments.
Example: `all([2, 4], fn(x) { return x % 2 == 0 })` → `true`.

### each(arr, f) -> int | {ok: false, error: string}
Calls `f(x)` once per element and returns the number of elements processed.
Errors on invalid arguments.
Example: `each([1, 2], fn(x) { ... })` → `2`.

### find(arr, f) -> value | null | {ok: false, error: string}
Returns the first element for which `f(x)` is truthy, otherwise `null`.
Errors on invalid arguments.
Example: `find([1, 2, 3], fn(x) { return x > 1 })` → `2`.

### map_arr(arr, f) -> array | {ok: false, error: string}
New array with `f(x)` applied to every element, in order.
Errors on invalid arguments.
Example: `map_arr([1, 2], fn(x) { return x * 2 })` → `[2, 4]`.

### flat_map(arr, f) -> array | {ok: false, error: string}
Maps every element through `f` (which must return an array) and concatenates
the results. Returns an error map if `f` returns a non-array value.
Example: `flat_map([1, 2], fn(x) { return [x, x] })` → `[1, 1, 2, 2]`.

### zip_with(a, b, f) -> array | {ok: false, error: string}
Combines elements of `a` and `b` pairwise with `f(x, y)`, up to the length of
the shorter input.
Example: `zip_with([1, 2], [10, 20], fn(x, y) { return x + y })` → `[11, 22]`.

### chunk_by(arr, f) -> array | {ok: false, error: string}
Splits `arr` into chunks of consecutive elements that share the same key
under `f(x)`; a new chunk starts whenever the key changes. Keys are compared
with `==` (use scalar keys).
Example: `chunk_by([1, 1, 2, 2, 3], fn(x) { return x })` → `[[1, 1], [2, 2], [3]]`.

### filter_arr(arr, f) -> array | {ok: false, error: string}
New array with only the elements for which `f(x)` is truthy.
Example: `filter_arr([1, 2, 3], fn(x) { return x % 2 == 1 })` → `[1, 3]`.

### find_index(arr, f) -> int | {ok: false, error: string}
Index of the first element for which `f(x)` is truthy, or `-1` when no
element matches. Errors on invalid arguments.
Example: `find_index([1, 2, 3], fn(x) { return x > 1 })` → `1`.

### take_while(arr, f) -> array | {ok: false, error: string}
Takes the leading run of elements for which `f(x)` is truthy and stops at the
first failure.
Example: `take_while([1, 2, 3, 1], fn(x) { return x < 3 })` → `[1, 2]`.

### drop_while(arr, f) -> array | {ok: false, error: string}
Drops the leading run of elements for which `f(x)` is truthy and returns the
rest.
Example: `drop_while([1, 2, 3, 1], fn(x) { return x < 3 })` → `[3, 1]`.

### reduce_arr(arr, f, init) -> value | {ok: false, error: string}
Left fold: `acc` starts at `init` and is replaced by `f(acc, x)` for each
element. Returns `init` unchanged for an empty array.
Example: `reduce_arr([1, 2], fn(acc, x) { return acc + x }, 0)` → `3`.

## Testing

```
mz test
```

## License

MIT — see LICENSE.
