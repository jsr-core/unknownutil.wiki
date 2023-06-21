## Guide from v2 to v3

### Real world examples

- https://github.com/vim-denops/denops.vim/pull/261/commits/16455a3342d7739bc282f52337bbec6981d0331a
- https://github.com/vim-denops/deno-denops-std/pull/215/commits/ef32620ed276b5e4de977b20505245a546cf6061
- https://github.com/lambdalisue/gin.vim/pull/87/commits/d8ae09da315fd0577ccc35cff518ec98a01aaee2

### Use `assert` function with corresponding `is*` predicate functions instead of `assert*`

#### Before

```ts
import { assertString } from "https://deno.land/x/unknownutil@v2.1.1/mod.ts";

const x: unknown = "Hello";
assertString(x);
```

#### After

```ts
import { is, assert } from "https://deno.land/x/unknownutil@v3.0.0/mod.ts";

const x: unknown = "Hello";
assert(x, is.String);
```

### Use `ensure` function with corresponding `is*` predicate functions instead of `ensure*`

#### Before

```ts
import { ensureString } from "https://deno.land/x/unknownutil@v2.1.1/mod.ts";

const x: unknown = "Hello";
const _ = ensureString(x);
```

#### After

```ts
import { is, ensure } from "https://deno.land/x/unknownutil@v3.0.0/mod.ts";

const x: unknown = "Hello";
const _ = ensure(x, is.String);
```

### Use `maybe` function with corresponding `is*` predicate functions instead of `maybe*`

#### Before

```ts
import { maybeString } from "https://deno.land/x/unknownutil@v2.1.1/mod.ts";

const x: unknown = "Hello";
const _ = maybeString(x) ?? "default";
```

#### After

```ts
import { is, maybe } from "https://deno.land/x/unknownutil@v3.0.0/mod.ts";

const x: unknown = "Hello";
const _ = maybe(x, is.String) ?? "default";
```

### Use `is.ArrayOf` function instead of the second argument of `isArray`

#### Before

```ts
import {
  isArray,
  isString,
} from "https://deno.land/x/unknownutil@v2.1.1/mod.ts";

const x: unknown = ["a", "b", "c"];
if (isArray(x, isString)) {
  // ...
}
```

#### After

```ts
import { is } from "https://deno.land/x/unknownutil@v3.0.0/mod.ts";

const x: unknown = ["a", "b", "c"];
if (is.ArrayOf(is.String)(x)) {
  // ...
}
```

### Use `is.Record` function instead of `isObject`

#### Before

```ts
import { isObject } from "https://deno.land/x/unknownutil@v2.1.1/mod.ts";

const x: unknown = { a: "a", b: "b", c: "c" };
if (isObject(x)) {
  // ...
}
```

#### After

```ts
import { is } from "https://deno.land/x/unknownutil@v3.0.0/mod.ts";

const x: unknown = { a: "a", b: "b", c: "c" };
if (is.Object(x)) {
  // ...
}
```

### Use `is.RecordOf` function instead of the second argument of `isObject`

#### Before

```ts
import {
  isObject,
  isString,
} from "https://deno.land/x/unknownutil@v2.1.1/mod.ts";

const x: unknown = { a: "a", b: "b", c: "c" };
if (isObject(x, isString)) {
  // ...
}
```

#### After

```ts
import { is } from "https://deno.land/x/unknownutil@v3.0.0/mod.ts";

const x: unknown = { a: "a", b: "b", c: "c" };
if (is.ObjectOf(is.String)(x)) {
  // ...
}
```

### Use `is.*Of` functions instead of `isLike`

#### Before

```ts
import { isLike } from "https://deno.land/x/unknownutil@v2.1.1/mod.ts";

const a: unknown = ["a", 0, "b"];
if (isLike(["", 0, ""], a)) {
  // ...
}

const c: unknown = { foo: "foo", bar: 100 };
if (isLike({ foo: "", bar: 0 }, a)) {
  // ...
}
```

#### After

```ts
import { is } from "https://deno.land/x/unknownutil@v3.0.0/mod.ts";

const a: unknown = ["a", 0, "b"];
if (is.TupleOf([is.String, is.Number, is.String])(x)) {
  // ...
}

const c: unknown = { foo: "foo", bar: 100 };
if (is.ObjectOf({ foo: is.String, bar: is.Number })(a)) {
  // ...
}
```

## Guide from v1 to v2

1. Replace `ensure` or `assert` to corresponding specific functions (e.g.
   `ensureString` or `assertNumber`)
2. Rename `xxxxxNone` to `xxxxxNullish` (e.g. `isNone` to `isNullish`)
3. Rename `ensureXXXXX` to `assertXXXXX` (e.g. `ensureString` to `assertString`)
4. Rename `assumeXXXXX` to `ensureXXXXX` (e.g. `assumeNumber` to `ensureNumber`)