An arena's segments may contain out-of-bounds bytes that haven't been allocated yet for use. These bytes should be trimmed off as part of the process of preparing a message. A typical use case for populating an arena and grabbing its bytes follows:

```js
import { Limited } from "@capnp-js/base-arena";
import { Builder } from "@capnp-js/builder-arena";
import { trim } from "@capnp-js/memory";

import { SomeStruct } from "./path/to/my/schema.capnp-b";

const arena = Builder.fresh(32, new Limited(1<<26, 64));
const ss = arena.initRoot(SomeStruct);
// Do some stuff with `ss`.

const bytes = arena.segments.map(trim);
```
