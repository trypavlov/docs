# Trig docs

The source of docs.trig.ai, built with Mintlify. Customers read it, and the Trig Agent answers their questions from the pages under `assignments/`.

## Preview

Install the [Mintlify CLI](https://www.npmjs.com/package/mint) and run it where `docs.json` is:

```
npm i -g mint
mint dev
```

Open `http://localhost:3000`. If it won't start, run `mint update`.

## Publishing

Mintlify publishes `main` as soon as a pull request merges. Run `mint validate` and `mint broken-links` before you open one.

`CLAUDE.md` holds the style guide and explains how the pages feed the Trig Agent. Read it before writing.
