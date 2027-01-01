## Intro

My ESLint config for TS+React projects.


## Install

```sh
npm i @nighttrax/eslint-config-tsx
```


## Use

```js
import { defineConfig } from "eslint/config";
import { nighttraxReact } from "@nighttrax/eslint-config-tsx";

export default defineConfig(
  nighttraxReact(),
  // other configs
);
```
