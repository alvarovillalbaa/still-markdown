# Five ways to write in Still

These are repeatable workflows for the [full editor](https://still-markdown.vercel.app/). All five work in guest mode. The [downloadable sample](index.html) separately demonstrates source editing, rendering and export in a temporary tab.

## 1. Take a travel journal home

Create a new page and write a heading for each day. Select a line and choose **Quote** for a passage you want to remember. Use **Show contents** to jump between days, then **Page options → Export Markdown**. Open the downloaded file in a text editor. Your headings and quote travel with the text.

## 2. Run a meeting from a checklist

Switch to **Markdown source**, paste this agenda, then switch back.

```md
## Release review
- [x] Reproduce the issue
- [ ] Verify on a narrow screen
- [ ] Assign a release owner
```

Check a task and return to source to see its marker. Export the page before sharing it with the team. Guest mode has no shared workspace.

## 3. Preserve a technical specification

Drop a UTF-8 Markdown file containing a custom footnote or HTML extension onto the editor. Open **Markdown source** and update only the line you intend to change. Export and compare the file with the original. Raw HTML is escaped for display. A rich edit can normalize unsupported syntax, so stay in source mode when that syntax matters.

## 4. Draft a release note without distractions

Create a page, enter **Focus mode** and write the first draft. Leave focus mode and choose **Page options → Make a copy**. Shorten the copy for a public announcement. Search for a phrase in each version using **Find a page**, then export the two drafts separately.

## 5. Move a small research notebook between devices

Export each important page on the first device. Transfer the files through your preferred channel, then use **Import Markdown** on the destination. Check the titles and a few distinctive lines before deleting any old copies. Limit each batch to 50 files and each page to 1 MiB. A device recovery JSON archive is for manual recovery and cannot be imported as Markdown.

If a save warning appears, export the work before leaving the tab. [Read about device recovery](../results/2026/10-27/draft-recovery.md).
