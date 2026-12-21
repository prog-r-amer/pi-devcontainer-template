## Usage

Requires the [Dev Container CLI](https://github.com/devcontainers/cli) (`npm install -g @devcontainers/cli`).

From the root of the project you want to add the dev container to, run:

```bash
devcontainer templates apply --workspace-folder . \
  --template-id ghcr.io/prog-r-amer/pi-devcontainer-template/pi-devcontainer:latest
```

This creates a `.devcontainer/` folder in your project. Open the project in VS Code and run **Dev Containers: Reopen in Container**, or start it with `devcontainer up --workspace-folder .`.
