**WIP**

The project should be considered as to have 2 parts: obsidian clients and an LSP server.

- obsidian clients are:
  - Per Workspace, contains options and user functions that are called to customize the obsidian experience.
- the LSP server is:
  - A function in memory that tells the neovim's builtin LSP client to perform various tasks that will facilitate the typing experience of the user

## Why?

The reason to adhere to the LSP spec even if we are in the same neovim process.

The server only need to calculate the and tell the client to make abstract `textEdits`, instead of integrating with everything completion plugin, or do the manual labor of reading and writing to buffers and files when renaming.

- Reduce code size
- Have more readable and declarative code.
- Be more future-proof.

Plugins that have similar ideas: [copilot-lsp](https://github.com/copilotlsp-nvim/copilot-lsp), [otter.nvim](https://github.com/jmbuhr/otter.nvim)
