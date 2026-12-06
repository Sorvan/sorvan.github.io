# Sundered Souls Patch Notes

The patch notes site for Sundered Souls, hosted with GitHub Pages at https://patchnotes.playsunderedsouls.com.

## Adding a new patch

1. Make a new file in the `_patches` folder, named after the version with dashes, like `v0-2-1-0.md`.
2. Start the file with this block, filled in for the new patch:

   ```
   ---
   title: v0.2.1.0
   subtitle: Optional Patch Name
   dates: 12/06/2026 - 12/12/2026
   date: 2026-12-12
   summary: "One sentence that shows on the home page and in Discord link previews."
   ---
   ```

   `date` is the release date. The home page sorts patches by it, newest first. Leave out `subtitle` if the patch has no name.
3. Paste the notes below that block in Markdown. Google Docs can export Markdown with File > Download > Markdown (.md).
4. Commit and push. GitHub rebuilds the site in a minute or two.

The new patch gets its own page at `https://patchnotes.playsunderedsouls.com/patches/<file name>/`, and it shows up on the home page automatically.

## Formatting tips

- `## Heading` starts a new section.
- `**Label**` on its own line makes an orange sub-label, like **Weapons** or **Warrior**.
- Start a bullet with `- `. Indent 4 spaces to nest one bullet under another.
- A line that starts with `+` or `-` as text (not a bullet) needs a backslash in front, like `\+10% to any stat`.
- `{: .sign}` on the line under a paragraph styles it as a signature.
