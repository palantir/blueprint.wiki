### EditorConfig

[EditorConfig](http://editorconfig.org/) ensures consistent settings across editors: indent size, trailing newlines, trimming final whitespace, etc. It's the first step in ensuring consistent code output.

Install the plugin for your editor of choice. Our [`.editorconfig`](https://github.palantir.build/elements/blueprint/blob/develop/.editorconfig) file should kick in once you do.

### 🌟  Visual Studio Code

[VS Code](https://code.visualstudio.com/) is Microsoft's latest entrant in its grand old Visual Studio line. It's free, mostly open-source, and Electron-based (like Atom, only much faster). It supports a huge library of extensions and developing your own is easy and well-documented.

Best of all, it has ridiculously powerful first-class TypeScript support including __full IDE-style autocomplete__!

We suggest the following extensions to get the most out of Blueprint development:

- [EditorConfig for VS Code](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig)
- [stylelint](https://marketplace.visualstudio.com/items?itemName=shinnn.stylelint) & [TSLint](https://marketplace.visualstudio.com/items?itemName=eg2.tslint) for realtime linting feedback
- [vscode-icons](https://marketplace.visualstudio.com/items?itemName=robertohuertasm.vscode-icons) to bring the file explorer to life
- [Blueprint syntax theme](https://marketplace.visualstudio.com/items?itemName=giladgray.theme-blueprint) to really _embrace_ the ecosystem 😄 

### Atom

Atom is a powerful, fully customizable editor from GitHub. It is fully open-source and has an enormous extension catalog. Unfortunately, its performance is pretty spotty (I switched to VSCode one day and haven't looked back once).

Suggested extensions:

- [atom-typescript](https://atom.io/packages/atom-typescript) for the complete TypeScript experience.
- [Linter](https://atom.io/packages/linter) and various relevant linters: 
  - linter-stylelint
  - linter-tslint

### Vim

Suggested plugins:

- [syntastic](https://github.com/scrooloose/syntastic) (tslint, scss-lint, eslint)
- [tsuquyomi](https://github.com/Quramy/tsuquyomi) (TS compiler services)
- [YouCompleteMe](https://github.com/Valloric/YouCompleteMe) (autocomplete)
