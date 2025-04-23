**WIP**

## Client Server Architecture

The project should be considered as to have 2 parts: obsidian clients and an LSP server.

- obsidian clients are:
  - Per Workspace, contains options and user functions that are called to customize the obsidian experience.
- the LSP server is:
  - A function in memory that tells the neovim's builtin LSP client to perform various tasks that will facilitate the typing experience of the user

### Why?

The reason to adhere to the LSP spec even if we are in the same neovim process.

**Before:**

- For completion, we need to integrate with completion plugins, notably `nvim-cmp`, `blink.cmp`, this leads us to
  - Unmaintainable code
  - Similar logic implemented many times with different APIs
  - Not working out of the box
- For renaming, we need to 1) find all refs 2) write to buffer/file 3) save them
  - For this we need to have our own async file abstraction

**After:**

- For completion, the server only need to calculate the position, find the note name, and tell the client to make abstract `textEdits`.
- For rename, the server only finds the refs and then tell the client to do the `textEdits`, and lets the client do all the writing.

- In conclusion, this architecture allows us to:

  - Reduce code size
  - Have more readable and declarative code.
  - Be more future-proof.

- Plugins that have similar ideas:

- [otter.nvim](https://github.com/jmbuhr/otter.nvim)
- [none-ls.nvim](https://github.com/nvimtools/none-ls.nvim)
