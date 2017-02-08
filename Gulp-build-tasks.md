## Aliases

The easiest way to understand the aliases is to [peek at the source.](https://github.com/palantir/blueprint/blob/master/gulp/aliases.js)

- :star2: `gulp` &ndash; compiles code and starts docs watching for development
- `gulp build` &ndash; compiles all projects for publishing
- `gulp check` &ndash; lints all source files
- `gulp compile` &ndash; compiles all source code _except_ docs webpack
- `gulp docs` &ndash; generates docs data files (does not compile it)
- `gulp test` &ndash; runs all test suites

## Task groups

The following gulp tasks are defined as "task groups" comprised of a parent task that runs a set of
child tasks for each package. Child tasks are typically determined by the presence of a config
"block" in the package setup in `Gulpfile.js`. See [#617](https://github.com/palantir/blueprint/pull/617) for more information.

Each of the following tasks also provides a `<name>-<package>` subtask for each package. For instance,
`sass` includes `sass-core`, `sass-datetime`, etc.

- `copy` &ndash; copies files, such as resources and HTML files, from source directories to distribution directories.
- `sass` &ndash; compiles `.scss` files to `.css`.
- `tsc` &ndash; compiles `.tsx?` files to `.js`.
- `bundle` &ndash; webpacks `.js` files into one giant `.bundle.js`
- `tslint` &ndash; lints `.tsx?` and `.js` files using TSLint
- `stylelint` &ndash; lints `.scss` files using Stylelint
- `isotest` &ndash; tests isomorphic (server-side) rendering of React components
- `karma` &ndash; runs unit tests and code coverage in Karma & PhantomJS
- `test-dist` &ndash; tests presence of declared "main" distribution files

## Simple Tasks

- `clean` &ndash; deletes generated and distribution directories.
- `icons` &ndash; generates `.ts` and `.scss` files for icon variables
- `karma-unit-<package>` &ndash; watches and re-runs unit tests in Karma & Chrome
- `sass-variables` &ndash; concats & cleans public sass variables files into `variables.{less,scss}`
- `watch` &ndash; starts watchers for all source files, for development
- `webpack-docs` &ndash; compiles `docs` package with webpack & ts-loader
- `webpack-docs-watch` &ndash; watches `docs` package with webpack & ts-loader (for development)
