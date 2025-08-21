## Create new mapping

```lua
vim.api.nvim_create_autocmd("User", {
  pattern = "ObsidianNoteEnter",
  callback = function(ev)
    vim.keymap.set("n", "<leader>ch", "<cmd>Obsidian toggle_checkbox<cr>", {
      buffer = ev.buf,
      desc = "Toggle checkbox",
    })
  end,
})
```

Or with the callback module:

```lua
require("obsidian").setup {
  callbacks = {
    enter_note = function(_, note)
      vim.keymap.set("n", "<leader>ch", "<cmd>Obsidian toggle_checkbox<cr>", {
        buffer = note.bufnr,
        desc = "Toggle checkbox",
      })
    end,
  },
}
```

## Remove default mapping

```lua
vim.api.nvim_create_autocmd("User", {
  pattern = "ObsidianNoteEnter",
  callback = function(ev)
    vim.keymap.del("n", "<CR>", { buffer = ev.buf })
  end,
})
```

Or with the callback module like above.


## Motion functions

For now this plugin provides two functions, `smart_action` and `nav_link`, for example, to remap latter, do:

```lua
require("obsidian").setup {
    callbacks = {
        enter_note = function(_, note)
            vim.keymap.set("n", "<Tab>", function () require("obsidian.api").nav_link("next") end, {
                buffer = note.bufnr,
                desc = "Go to next link"
            })
            vim.keymap.set("n", "<S-Tab>", function () require("obsidian.api").nav_link("prev") end, {
                buffer = note.bufnr,
                desc = "Go to previous link"
            })
        end
    },

}
```