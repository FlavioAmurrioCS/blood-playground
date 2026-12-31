# blood-playground

[![test](https://github.com/FlavioAmurrioCS/blood-playground/actions/workflows/main.yaml/badge.svg)](https://github.com/FlavioAmurrioCS/blood-playground/actions/workflows/main.yaml)

Experiments with the [Blood](https://github.com/anomalyco/blood) programming
language. Blood is pre-alpha, so any new version can break the code here.

## Run the code

Blood needs Clang 16 or newer, and macOS 15 on Apple Silicon or Linux. On
macOS, the Xcode Command Line Tools include Clang. mise installs Blood itself.

```sh
mise install
mise run test         # every test
blood run hello.main  # the hello program
```

## Add an experiment

The repository is a Blood workspace, with one package per folder.

1. Copy `hello/` to a new folder.
2. Change the name in its `package.blood` and the namespace in `main.blood`.
3. Add the folder to `members` in `workspace.blood`.

`blood guide` explains the language, and `blood guide list` shows every topic.

## Development

`.config/mise/config.toml` pins the tools.

```sh
mise install
mise run setup  # sync vale styles, install the git hooks
mise run lint   # every pre-commit hook on every file
mise run check  # type-check every package
mise run build  # build bin/hello
```

## License

`blood-playground` is distributed under the terms of the [MIT](LICENSE) license.
