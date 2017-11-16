## ⚠️ Deprecation notice

Blueprint's build system no longer uses Gulp as of https://github.com/palantir/blueprint/pull/1741. Please use NPM scripts listed in the root `package.json` and in each package's `package.json` for development workflows.

## Aliases

The easiest way to understand the aliases is to [peek at the source](https://github.com/palantir/blueprint/blob/master/gulp/aliases.js).

- :star2: `gulp` &ndash; Compiles code and starts docs watching for development.
- `gulp build` &ndash; Compiles all projects for publishing.
- `gulp check` &ndash; Lints all source files.
- `gulp compile` &ndash; Compiles all source code _except_ docs Webpack.
- `gulp docs` &ndash; Generates docs data files (does not compile it).
- `gulp test` &ndash; Runs all test suites. You must run `build` first or the `test-dist` tasks will fail.

## Task groups

The following Gulp tasks are defined as "task groups" comprised of a parent task that runs a set of
child tasks for each package. Child tasks are typically determined by the presence of a config
"block" in the package setup in `Gulpfile.js`. See [#617](https://github.com/palantir/blueprint/pull/617) for more information.

Each of the following tasks also provides a `<name>-<package>` subtask for each package. For instance,
`sass` includes `sass-core`, `sass-datetime`, etc.

- `copy` &ndash; Copies files, such as resources and HTML files, from source directories to distribution directories.
- `sass` &ndash; Compiles `.scss` files to `.css`.
- `tsc` &ndash; Compiles `.tsx?` files to `.js`.
- `bundle` &ndash; Bundles `.js` files into one giant `.bundle.js` with Webpack.
- `tslint` &ndash; Lints `.tsx?` and `.js` files using TSLint.
- `stylelint` &ndash; Lints `.scss` files using Stylelint.
- `isotest` &ndash; Tests isomorphic (server-side) rendering of React components.
- `karma` &ndash; Runs unit tests and code coverage in Karma & Phantom.
- `test-dist` &ndash; Tests presence of declared "main" distribution files created by `gulp build`.

## Simple tasks

- `clean` &ndash; Deletes generated and distribution directories.
- `icons` &ndash; Generates `.ts` and `.scss` files for icon variables
- `karma-unit-<package>` &ndash; Watches and re-runs unit tests in Karma & Chrome
- `sass-variables` &ndash; Concats & cleans public Sass variables files into `variables.{less,scss}`.
- `watch` &ndash; Starts watchers for all source files, for development.
- `webpack-docs` &ndash; Compiles `docs` package with Webpack & ts-loader.
- `webpack-docs-watch` &ndash; Watches `docs` package with Webpack & ts-loader (for development).
