## Intro

My ESLint config for TS projects.


## Install

```sh
npm i @nighttrax/eslint-config-ts
```


## Use

```js
import { defineConfig } from "eslint/config";
import { nighttraxTS } from "@nighttrax/eslint-config-ts";

export default defineConfig(
  nighttraxTS(),
  // other configs
);
```
