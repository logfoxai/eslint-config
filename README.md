# @logfox/eslint-config

The ESLint rules shared by Logfox repos (ESLint 10 flat config, TypeScript).

## Install

```sh
npm i -D --save-exact eslint @logfox/eslint-config
```

## Use

`eslint.config.mjs`:

```js
import logfox from '@logfox/eslint-config';

export default [
    ...logfox,
    {
        ignores: ['config/**', 'scripts/**'],
    },
];
```

Add repo-specific overrides after `...logfox`. Change shared rules here, not in each repo.
