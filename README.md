# Obsidian + Neovim Workflow

This guide provides a comprehensive overview of how to use your Obsidian vault with Neovim for a powerful and efficient note-taking and knowledge management workflow.

## Keymaps

The following keymaps are configured in `obsidian.lua` for easy access:

| Keymap        | Command                  | Description                   |
|---------------|--------------------------|-------------------------------|
| `<leader>on`  | `:ObsidianNew`           | Create a new note.            |
| `<leader>ot`  | `:ObsidianToday`         | Create or open today's note.  |
| `<leader>of`  | `:ObsidianQuickSwitch`   | Fuzzy find and switch notes.  |
| `<leader>os`  | `:ObsidianSearch`        | Search for text in notes.     |
| `<leader>ol`  | `:ObsidianLink`          | Create a link to another note.|
| `<leader>ob`  | `:ObsidianBacklinks`     | Show backlinks for this note. |
| `<leader>oo`  | `:ObsidianOpen`          | Open the current note in Obsidian. |
| `<leader>og`  | `:ObsidianTags`          | Search for notes by tag.      |
| `<leader>oc`  | `:ObsidianDailies`       | Fuzzy find daily notes.       |

## Day-to-Day Usage

Your daily workflow will primarily revolve around creating and linking notes.

### Creating New Notes

1.  **Fleeting Notes**: Use `<leader>on` to create a new note. It will be saved in the `05 - Fleeting/` directory. This is for quick ideas and thoughts that you'll organize later.
2.  **Daily Notes**: Use `<leader>ot` to create or open your daily note. This is your home base for journaling, daily tasks, and capturing time-sensitive information.

### Organizing Notes

Periodically, review the notes in your `05 - Fleeting/` directory and move them to more permanent locations:

*   `01 - Projects/`: For notes related to specific projects.
*   `02 - Areas/`: For broad areas of your life or work.
*   `03 - Resources/`: For reference material.
*   `04 - Permanent/`: For well-developed, "evergreen" notes.

## To-Do Lists

You can create to-do lists in any note using Markdown syntax.

*   **Create a to-do item**: `- [ ] Your task here`
*   **Create a completed item**: `- [x] Your completed task`

You can use a plugin like `todo-comments.nvim` (which you already have in your config) to quickly find all to-do items across your vault.

## Journaling

The daily note is the perfect place for journaling.

1.  **Open your daily note**: Use `<leader>ot`.
2.  **Start writing**: The template provides a "Journal" section. You can add timestamps and write your thoughts.

The `(TEMPLATE) Daily.md` template is set up to automatically include the date and a "Journal" section.

## Creating Links

Linking notes is a core feature of Obsidian.

1.  **From Neovim**: Use `<leader>ol` to search for a note and insert a link to it.
2.  **Manually**: You can also create links manually using the `[[Note Name]]` syntax.

## Rendering Markdown in Neovim

While Neovim is a text editor, you can get a good "preview" of your markdown in several ways:

1.  **Syntax Highlighting**: The `nvim-treesitter` plugin (already in your config) provides excellent syntax highlighting for Markdown, making it easy to read.
2.  **Conceal**: You can configure Neovim to "conceal" the Markdown syntax for links and other elements, making them look more like the rendered output.
3.  **Markdown Previewer**: For a true rendered preview, you can use a plugin like `markdown-preview.nvim` or an external tool like `glow`.

    *   **`glow`**: A command-line markdown reader. Install it (`sudo apt install glow`) and then you can use `:!glow %` in Neovim to view the current file.
    *   **`markdown-preview.nvim`**: This plugin opens a live preview in your web browser.
