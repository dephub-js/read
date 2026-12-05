# @dephub/read 📖

> Lightweight async file-reading utility built on native `node:fs/promises`.

[![NPM version](https://img.shields.io/npm/v/@dephub/read.svg?style=flat)](https://npmjs.org/package/@dephub/read)
[![ESM-only](https://img.shields.io/badge/ESM-only-brightgreen?style=flat)](https://nodejs.org/)

## Features ✨

- 📖 Reads file contents asynchronously as a string
- 🔤 Supports configurable character encodings (defaults to `'utf-8'`)
- 📦 Zero runtime dependencies — wraps native `node:fs/promises`
- ⚡ Built for modern ESM-only Node.js environments
- 🔷 Full TypeScript support with named and default exports

---

## Installation 📦

- npm: `npm install @dephub/read`
- pnpm: `pnpm add @dephub/read`
- yarn: `yarn add @dephub/read`
- bun: `bun add @dephub/read`

---

## Usage 🎯

### API 🧩

```ts
import { readFile } from '@dephub/read';

// Read file with default 'utf-8' encoding
const content = await readFile('config.json');
const data = JSON.parse(content);

// Read file with explicit encoding
const rawText = await readFile('notes.txt', 'utf8');
```

### Available exports

| Category | Functions              |
| -------- | ---------------------- |
| **Core** | `readFile` (`default`) |

---

## License 📄

MIT License – see [LICENSE](LICENSE) for details.

**Author:** Estarlin R ([estarlincito.com](https://estarlincito.com))
