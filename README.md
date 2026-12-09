# @avikalpa/environment

Is this code running in Node, a browser page or a worker? Every library ends up answering that,
usually by sniffing `window` and getting web workers or bundler shims wrong. This package answers it
once, with no dependencies and nothing to configure, by checking the globals each runtime actually
provides:

- `isNode`: `true` in Node.js.
- `isBrowser`: `true` in browser main thread.
- `isWorker`: `true` in web worker/service worker-like runtimes.
- `runtime`: `'node' | 'browser' | 'worker' | 'unknown'`.

## Install

```bash
npm i @avikalpa/environment
```

## Usage

```js
import { isBrowser, isNode, runtime } from '@avikalpa/environment';

if (isBrowser) {
  // browser-only code
}
```

CommonJS works too:

```js
const Environment = require('@avikalpa/environment');

if (Environment.isBrowser) {
  // browser-only code
}

if (Environment.isNode) {
  // node-only code
}

console.log(Environment.runtime);
```

## Runtime Table

| Environment | isNode | isBrowser | isWorker | runtime |
| --- | --- | --- | --- | --- |
| Node.js | true | false | false | `node` |
| Browser main thread | false | true | false | `browser` |
| Worker | false | false | true | `worker` |
| Unknown/other | false | false | false | `unknown` |

## Test

```bash
bun test
```

## License

MIT; see [`LICENSE`](./LICENSE). Also: [`CHANGELOG.md`](./CHANGELOG.md),
[`CONTRIBUTING.md`](./CONTRIBUTING.md), [`SECURITY.md`](./SECURITY.md).
