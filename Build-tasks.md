## Gulp build system

Gulp tasks are split up into task groups with their own `.js` file in the `gulp/` folder. `Gulpfile.js` contains configuration options for the various sub-projects.

### Task groups

#### `gulp/copy.js`

- Copies files like `README.md`, `package.json`, etc. from source directories (`blueprint*/`) to distribution directories.

#### `gulp/dist.js`

- Stages distributions of Blueprint packages. Registers `build-dist` for each project, which depends on Sass and TypeScript compilation as necessary. Also applies some simple transforms to generate our published variables files.

#### `gulp/docs.js`

- Generates [KSS documentation](https://github.com/kss-node/kss-node) and other data files used to power the docs React application (such as TypeScript interfaces and package versions).

#### `gulp/examples.js`

TODO

#### `gulp/hygiene.js`

- Lints build system code and cleans build directories.

#### `gulp/karma.js`

- Configures tests to run in [Phantom](http://phantomjs.org/) and Chrome via the Karma test runner.
- Reports code coverage info to `coveralls.palantir.build`.

#### `gulp/sass.js`

- Compiles and lints Sass code.
- Transpiles `variables.less` file from Sass variables.
- Generates icon-related variables from `docs/src/icons.json`.

#### `gulp/typescript.js`

- Compiles and lints TypeScript code.
- Bundles CommonJS modules into a browser-ready global package and its associated typings (via [global-typings-bundler](https://github.com/palantir/global-typings-bundler)).

#### `gulp/webpack.js`

- Use Webpack to bundle individual files into one giant global module.
- `util/webpack-config.js` provides helpers for generating Webpack configuration objects.

### Aliases

Helpful task aliases to use while developing Blueprint:

- `gulp` (default) builds the project and starts the dev server.
- `gulp watch` starts the dev server.
- `gulp check` lints everything.
- `gulp compile` compiles source code.
- `gulp docs` compiles docs.
- `gulp karma` runs all unit tests.
  - `gulp karma-<project-name>` runs unit tests for just one project.
  - `gulp karma-unit-<project-name>` runs unit tests in a real browser (Chrome).
- `gulp build-dist` builds the distribution packages into `dist/`.