# `next start` crashes with `--disallow-code-generation-from-strings`

An empty App Router app. The crash comes from the `send@0.18` that is compiled into Next.js: it calls `new Function` while it loads.

```sh
npm install
npm run build
npm start              # works
npm run start:no-eval  # EvalError, the server never starts listening
```

Without building anything:

```sh
node --disallow-code-generation-from-strings -e 'require("next/dist/compiled/send")'
```
