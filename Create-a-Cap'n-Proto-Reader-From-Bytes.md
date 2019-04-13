There's a [segmentize](https://github.com/capnp-js/memory/blob/master/src/segmentize.js) function in `@capnp-js/memory` to convert `$ReadOnlyArray<BytesB>` to `Array<SegmentB>`, and arena construction methods will accept `Array<SegmentB>` types. Borrowing heavily from the [plugin's asynchronous read from stdin](https://github.com/capnp-js/plugin/blob/master/src/bin/flow.js), a typical use case for initializing an arena and reading from it looks like the following:

```js
import { Reader } from "@capnp-js/reader-arena";
import { segmentize } from "@capnp-js/memory";
import { create as createBytes } from "@capnp-js/bytes";

import { SomeStruct } from "./path/to/my/schema.capnp-r";

const bytes = [ createBytes(16), createBytes(24) ];
// Populate `bytes`.
// Typically `bytes` is obtained by reading from a network API or a file system API.
// See the aforementioned plugin code for an example of obtaining `bytes` from stdin.

const segments = bytes.map(segmentize);
const arena = Reader.limited(segments, 1<<26, 64);
const root = arena.getRoot();

if (root !== null) {
  // The first 8 bytes from `bytes[0]` were intialized to zero by `createBytes`.
  // This block, therefore, remains unexecuted.

  const ss = root.getAs(SomeStruct);
  // Do some stuff with `ss`.
}
```
