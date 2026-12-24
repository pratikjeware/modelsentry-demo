# ModelSentry demo

This repository shows the [ModelSentry](https://github.com/pratikjeware/modelsentry) GitHub
Action. A pull request here adds a pickle that runs a command when it is loaded, and the
action blocks it.

The pickle is harmless: its command only creates an empty file named `modelsentry_canary`.
Still, do not load it.

- [The blocked pull request](https://github.com/pratikjeware/modelsentry-demo/pull/1)
- [The workflow](.github/workflows/modelsentry.yml)
- [How to set up the action](https://github.com/pratikjeware/modelsentry/blob/main/docs/github-action.md)
