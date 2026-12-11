# AGENTS.md

`@raghav-56/flexoki-mcp-server` is a stdio MCP server that generates Flexoki theme setup (CSS, theme scripts, Tailwind v3 and v4 config, example components) for web projects. The README lists the tools, resources and prompts it exposes and the client configs.

## Layout

- `src/index.ts`: the stdio entry point. `src/server.ts` registers everything.
- `src/tools/`, `src/resources/`, `src/prompts/`: one module per MCP surface.
- `src/utils/`: code generation, templates, input validation, formatting, and `packageInfo.ts`, which reads the server version from `package.json`.
- `tests/`: `node:test` suites run through `tsx`. `server.integration.test.ts` starts `src/index.ts` as a child process and talks to it over stdio with the SDK client.
- `mcp.json`: example client configs, not used by the build.

## Test

Use Node 22 (verified with 22.24). The package itself declares Node 18 or newer, but `npm test` relies on `node --test` expanding `tests/**/*.test.ts` itself (npm's shell finds no match and passes it through) and on `--import`, so use Node 22 or later for development.

```sh
npm ci
npm run check                              # tsc --noEmit over src/
npx tsc -p tests/tsconfig.json             # type-checks the tests too
npm test                                   # 33 tests, about 5 s
npm run build                              # compiles src/ to dist/
```

There is no CI, so run these before you open a PR. To smoke-test the built server, pipe an MCP `initialize` request into `node dist/index.js`. It answers on stdout and logs to stderr. `npm run dev` runs the same server from source with `tsx`. Both wait on stdin, so they look idle when started by hand.

## Rules

- Do not run `npm publish` or `npm install -g` unless the user asks. Publishing releases the package to the public npm registry, and a global install changes the machine-wide `flexoki-mcp-server` command.
- When you add or rename a tool, resource or prompt, update the README lists and the Mermaid diagram, and cover it in `tests/server.integration.test.ts`.
- Validate tool input with the zod schemas in `src/utils/validation.ts`. `tests/tool-input-validation.test.ts` covers the rejection paths.
- Bump `version` in `package.json` only as part of a release the user asked for. The server reports that version to clients.
