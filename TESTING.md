# Test report

Tested by **Chaitanya Dhamdhere** on 2026-12-02, from this repository's own code.

| | |
|---|---|
| Machine | macOS 27.2.1, Apple Silicon (arm64) |
| Toolchain | Node v24.14.0, Go go1.26.3, Python 3.12 (uv), npm 11.9.0 |
| Overall | **Build, tests and lint passed** |

## Results

| Step | Result | Time | Command |
|---|---|---|---|
| install | PASS | 26s | `npm ci --no-audit --no-fund` |
| build | PASS | 0s | `npm run build 2>&1 \| tail -5` |
| test | PASS | 23s | `npm test 2>&1 \| tail -20` |

## What this means

`npm ci`, `npm run build` and `npm test` pass, and the post-test lint (Prettier and ESLint with zero warnings allowed) is clean.

## Output

<details><summary>install — PASS</summary>

```text
@google-cloud/storage-mcp:build: > tsc --noemit && node build.js
@google-cloud/storage-mcp:build: 
@google-cloud/backupdr-mcp:build: 
@google-cloud/backupdr-mcp:build: > @google-cloud/backupdr-mcp@0.1.0 build
@google-cloud/backupdr-mcp:build: > tsc --noemit && node build.js
@google-cloud/backupdr-mcp:build: 
@google-cloud/gcloud-mcp:build: 
@google-cloud/gcloud-mcp:build: > @google-cloud/gcloud-mcp@0.5.3 build
@google-cloud/gcloud-mcp:build: > tsc --noemit && node build.js
@google-cloud/gcloud-mcp:build: 
 Tasks:    4 successful, 4 total
Cached:    0 cached, 4 total
  Time:    5.227s 
added 644 packages in 26s
```

</details>

<details><summary>build — PASS</summary>

```text
Tasks:    4 successful, 4 total
Cached:    4 cached, 4 total
  Time:    150ms >>> FULL TURBO
```

</details>

<details><summary>test — PASS</summary>

```text
 ...cp/src/utility |   70.93 |    50.79 |      64 |   70.93 |                   
  ...nt_factory.ts |   88.63 |      100 |    87.5 |   88.63 | 54-58             
  ...e_detector.ts |   74.61 |     31.7 |     100 |   74.61 | ...91-195,199-200 
  gcs_helpers.ts   |   23.33 |      100 |       0 |   23.33 | ...67,70-78,82-86 
  index.ts         |     100 |      100 |     100 |     100 |                   
  logger.ts        |   71.25 |    72.72 |      60 |   71.25 | ...04-112,115-119 
  user_agent.ts    |     100 |      100 |     100 |     100 |                   
-------------------|---------|----------|---------|---------|-------------------
> @google-cloud/gcloud-mcp-servers@0.1.0 posttest
> npm run lint
> @google-cloud/gcloud-mcp-servers@0.1.0 lint
> prettier --check . && eslint . --max-warnings 0
Checking formatting...
All matched files use Prettier code style!
```

</details>


## Agent Stack guide check

`@google-cloud/gcloud-mcp` exists on npm (0.5.3); `init --agent=gemini-cli` matches the README.
