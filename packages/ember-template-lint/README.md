# @ijlee2-frontend-configs/ember-template-lint

The package provides a configuration for [`ember-template-lint`](https://github.com/ember-template-lint/ember-template-lint#rules).

1. [Usage](#usage)
    - [Customization](#customization)
1. [License](#license)


## Usage

> [!TIP]
> 
> With `@ijlee2-frontend-configs/eslint-ember`, you can use `eslint` to lint templates in `*.{gjs,gts}`. If you don't have any `*.hbs` files, you can uninstall `ember-template-lint` and `@ijlee2-frontend-configs/ember-template-lint`, then remove `lint:hbs` and `lint:hbs:fix` scripts.

Install these packages as development dependencies:

- `@ijlee2-frontend-configs/ember-template-lint`
- `ember-template-lint`

Afterwards, create the file `.template-lintrc.cjs`.

```js
'use strict';

module.exports = require('@ijlee2-frontend-configs/ember-template-lint');
```


### Customization

Import the configuration, then export the modified object. See [`ember-template-lint` documentation](https://github.com/ember-template-lint/ember-template-lint?tab=readme-ov-file#rules) for more information.

```js
'use strict';

const baseConfiguration = require('@ijlee2-frontend-configs/ember-template-lint');

module.exports = {
  ...baseConfiguration,
  rules: {
    ...baseConfiguration.rules,
    'no-bare-strings': true,
  },
};
```


## Contributing

See the [Contributing](../../CONTRIBUTING.md) guide for details.


## License

This project is licensed under the [MIT License](./LICENSE.md).
