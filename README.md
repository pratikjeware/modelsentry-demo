# ModelSentry demo

This repository shows the [ModelSentry](https://github.com/pratikjeware/modelsentry) GitHub
Action. A pull request here adds a pickle that runs a command when it is loaded, and the
action blocks it.

The pickle is harmless: its command only creates an empty file named `modelsentry_canary`.
Still, do not load it.
