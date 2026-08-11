# Tatrapay+ Node.js SDK

[![Release](https://img.shields.io/github/v/release/tatrabanka/tatrapayplus-node)](https://img.shields.io/github/v/release/tatrabanka/tatrapayplus-node)
[![Build status](https://img.shields.io/github/actions/workflow/status/tatrabanka/tatrapayplus-node/node.js.yml?branch=main)](https://github.com/tatrabanka/tatrapayplus-node/actions/workflows/node.js.yml?query=branch%3Amain)
[![codecov](https://codecov.io/gh/tatrabanka/tatrapayplus-node/branch/main/graph/badge.svg)](https://codecov.io/gh/tatrabanka/tatrapayplus-node)
[![Commit activity](https://img.shields.io/github/commit-activity/m/tatrabanka/tatrapayplus-node)](https://img.shields.io/github/commit-activity/m/tatrabanka/tatrapayplus-node)
[![License](https://img.shields.io/github/license/tatrabanka/tatrapayplus-node)](https://img.shields.io/github/license/tatrabanka/tatrapayplus-node)

Node.js SDK for Tatrapay+ payment gateway.

- **Github repository**: <https://github.com/tatrabanka/tatrapayplus-node/>
- **Documentation** <https://sdk.tatrabanka.sk/docs/libraries/node/v1.0.0>

Types of application are generated automatically from swagger structure via [openapi-typescript](https://openapi-ts.dev/introduction).

# Type generation

To generate new types after OpenAPI structure has been changed please run
```
npx openapi-typescript ./tatrapayplus_api_sandbox.json -o ./src/paths.d.ts
```

# Logging

`TBPlusLogger` is exported from the package and can be subclassed to customize log output:

```typescript
import { TBPlusSDK, TBPlusLogger } from "@tatrabanka/tatrapayplus-node";

class ConsoleLogger extends TBPlusLogger {
  protected writeLine(line: string): void {
    console.log("[ConsoleLogger]", line);
  }
}

const logger = new ConsoleLogger();
const sdk = new TBPlusSDK(API_KEY, API_SECRET, {}, logger);
```

Pass `false` to the logger constructor to disable masking of sensitive fields:

```typescript
const logger = new TBPlusLogger(false);
```