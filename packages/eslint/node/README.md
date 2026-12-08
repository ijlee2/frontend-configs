# @ijlee2-frontend-configs/eslint-node

The package provides a configuration for [`eslint`](https://eslint.org/docs/latest/rules/) (Node projects).

1. [Usage](#usage)
    - [Customization](#customization)
1. [License](#license)


## Usage

Install these packages as development dependencies:

- `@ijlee2-frontend-configs/eslint-node`
- `eslint`
- `typescript` (optional)

Afterwards, create the file `eslint.config.{mjs,mts}`.

```js
// For a JavaScript project
export { default } from '@ijlee2-frontend-configs/eslint-node/javascript';

// For a TypeScript project
export { default } from '@ijlee2-frontend-configs/eslint-node/typescript';
```

> [!IMPORTANT]
>
> In TypeScript projects, using `@ijlee2-frontend-configs/eslint-node` with `@ijlee2-frontend-configs/typescript` may cause the following error:
>
>    ```sh
>    Resolve error: File '@tsconfig/strictest/tsconfig' not found.
>      at resolveExtends
>      at _parseTsconfig
>      ...
>    ```
>
> If this happens, please use `publicHoistPattern` or a similar option to install `@tsconfig/*` packages.


### Customization

Import the configuration, then export the modified object. See [`eslint` documentation](https://eslint.org/docs/latest/use/configure/configuration-files#configuration-objects) for more information.

```js
import baseConfiguration from '@ijlee2-frontend-configs/eslint-node/typescript';

export default [
  ...baseConfiguration,
  {
    files: ['**/*.ts'],
    rules: {
      '@typescript-eslint/no-explicit-any': 'off',
    },
  },
];
```


## Contributing

See the [Contributing](../../../CONTRIBUTING.md) guide for details.


## License

This project is licensed under the [MIT License](./LICENSE.md).
