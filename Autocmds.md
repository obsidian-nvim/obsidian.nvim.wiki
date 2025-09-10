## Conventions

Autocmd events provide by this plugin follows following conventions:

1. Corresponds to Vim autocmd if reasonable, like `BufWritePost` in a vault will trigger `ObsidianNoteWritePost`.
2. Events with the class name should have an instance of that class attached as data, `ObsidianSetWorkspacePost` has a `Workspace` object attached.

## Events

| name                    | triggered by                       |
| ----------------------- | ---------------------------------- |
| `ObsidianNoteEnter`     | `BufEnter`                         |
| `ObsidianNoteLeave`     | `BufLeave`                         |
| `ObsidianNoteWritePost` | `BufWritePost`                     |
| `ObsidianNoteWritePre`  | `BufWritePre`                      |
| `ObsidianNoteWritePre`  | `BufWritePre`                      |
| `ObsidianNoteWritePre`  | `BufWritePre`                      |
| `ObsidianWorkspaceSet`  | When you enter or switch workspace |

## How to use

```lua
vim.api.create_autocmd("User", {
   pattern = "ObsidianNoteEnter",
   callback = function(ev)
      local note = ev.data.note
      --- anything you want to do
   end,
})
```

## Example

### Format code blocks

```lua
vim.api.nvim_create_autocmd("User", {
   pattern = "ObsidianNoteWritePost",
   callback = function(ev)
      require("conform").format({
         bufnr = ev.buf,
         formatters = { "prettier", "injected" },
      })
   end,
})
```

### Turn off spell based on frontmatter

```lua
vim.api.nvim_create_autocmd("User", {
   pattern = "ObsidianNoteEnter",
   callback = function(ev)
      local note = ev.data.note
      if note and note.metadata and note.metadata.spell == false then
         vim.wo.spell = false
      end
   end,
})
```
