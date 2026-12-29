# Memo Flow for SiYuan

[简体中文](README_zh_CN.md) · [Download the plugin](https://github.com/CherryGS/sy-memo-flow/releases/latest/download/package.zip) · [Report an issue](https://github.com/CherryGS/sy-memo-flow/issues)

Memo Flow brings the lists in your SiYuan Daily Notes together in a feed grouped by date. Both the feed and the quick memo window use **SiYuan’s native editor** to edit the original blocks in your Daily Notes.

## Features

- **Native editing.** Most everyday SiYuan editing commands work here. Format selected text, insert tags and block references, edit nested lists or right-click to open SiYuan’s native menus.
- **Capture an idea.** Press `Alt+Q` to write or `Alt+W` to continue your latest memo, even with SiYuan minimized.
- **Search across days.** Find a whole reading list with just the word “bookshop.”
- **Jump to the original.** Open the day’s note from a card and see the list item highlighted in context.

> [!WARNING]
> **Edits and deletions change the original Daily Note.** Deleting a memo removes all its paragraphs and nested items. Undo follows the history of the entire note, so it may undo a more recent edit from another window first.

![Daily Notes grouped by date, with a bookshop visit and its reading list on one card](screenshots/feed-en.png)

## Quick start

Use the SiYuan desktop app or desktop web interface. **Writing currently requires SiYuan 3.9.1.** You can browse and search without choosing a writable notebook.

1. Download `package.zip` from the [latest release](https://github.com/CherryGS/sy-memo-flow/releases/latest). Extract it to `data/plugins/sy-memo-flow/` in your SiYuan workspace. Check that `plugin.json` and `index.js` sit directly in that folder.
2. Reload SiYuan, enable the plugin and click **Memo Flow** in the top bar. The feed shows memos from all open notebooks.
3. Click the gear beside the search field and choose a **Writable notebook**. You can add, edit and delete memos in that notebook only.
4. Click **New memo** beside **Today**, type “Visit the bookshop on Saturday” and press `Esc` to return to the preview. Hover over the card and click **Open in Daily Note** in the upper right to see the original list item highlighted.

If today’s Daily Note is missing, your first memo creates it using the notebook’s Daily Note path and template. Browsing, searching and refreshing never create notes.

![Memo Flow settings with the writable notebook selector at the bottom](screenshots/settings-en.png)

## Move a quick note into today’s Daily Note

Right-click one document in the tree and choose **Plugins → Move to today’s memos**. Check the title, writable notebook and date before confirming. The source can be in another open notebook. If today’s Daily Note is missing, confirmation creates it.

The entire body becomes one new memo in its original order, keeping block IDs, tags and nested content. The list item stores the original title in `custom-memo-flow-title`. Other document attributes stay behind. The plugin skips Daily Notes, empty documents, documents with children and documents with indexed references or `siyuan://blocks/` links to the document itself. References to body blocks still work. External and unindexed links cannot be checked.

**The plugin deletes the original document after verifying the move.** Finish editing in other windows first. Changes between the last check and deletion could be lost. If the result is uncertain, inspect both documents before retrying. `Ctrl+Z` cannot undo the move and may undo an earlier action that created the entire list. Before moving, the plugin asks SiYuan to save a history version. SiYuan can report success without saving it. Check data history if you need the original, but recovery is not guaranteed.

## Quick memo shortcuts

Keep the SiYuan desktop app running, even if it’s minimized. These global shortcuts open a small editor in the center of your screen. You can remap them in SiYuan’s keyboard shortcut settings. They’re unavailable on the web.

| Shortcut | Command | What opens |
| --- | --- | --- |
| `Alt+Q` | Quick memo | A new memo for today. If today’s last memo contains just one blank paragraph, it reopens that memo. |
| `Alt+W` | Edit latest memo | The last memo on the most recent day with entries, looking back from today. This includes blank memos. If none exist, you’ll see a message. |

Both commands use the original list order in the writable notebook, regardless of how you sort the feed. If you left a blank memo yesterday and haven’t written anything today, `Alt+W` returns to yesterday and `Alt+Q` starts today’s first memo.

Press `Ctrl+Enter` or `Esc` to finish. The window closes once SiYuan confirms the edit. If suggestions are open, `Esc` dismisses them first. Closing keeps blank memos. While you’re editing, either shortcut brings you back to the same window.

## What appears in the feed?

Memo Flow reads the date from SiYuan’s Daily Note attributes. It uses the **first top-level list** in each note. Each direct item becomes a memo, including its paragraphs and nested lists. Headings can precede the list. Lists inside quotes or super blocks don’t count.

```markdown
## Quick notes

- Visit the bookshop on Saturday
  - Find a walking guide
  - Browse the photography shelf
- Repot the mint

## Tomorrow

- Pick up a parcel
```

This note contributes **two memos**. The walking guide and photography books stay with the bookshop visit. The mint gets its own card. The parcel belongs to the second list and stays out of the feed.

**New memo** and **Add memo** append to the first list. If there’s no top-level list, Memo Flow creates a bullet list at the start of the note. Memos, tags and block references stay in the original Daily Note. You can still edit them in SiYuan after disabling the plugin.

## Find and edit memos

Search covers all open notebooks, including dates you haven’t loaded. In the example above, searching for “photography” brings up the entire bookshop memo. Each memo appears once. Use **Clear search** to return to your previous reading position.

![Three memos matching “bookshop” with highlights and the nested reading list intact](screenshots/search-en.png)

| Task | What to do |
| --- | --- |
| Write about today | Click **New memo** or double-click blank space in the feed. A double-click always targets today, even when you’re reading older notes. |
| Add to an earlier day | Click **Add memo** beside the date. After several additions, **Back to reading** returns you to where you were before the first jump. |
| Edit text or add a reference | Click the text. SiYuan saves as you type. In a plain paragraph, press `Enter` to start another paragraph. Type `#`, `((` or `[[` for tags and references. Press `Esc` or click outside the card to leave. |
| See changes from another window | Click **Refresh**. If you’re searching, this repeats the current search. |
| Delete a memo | Hover over an editable card, click the delete button in the upper right and check the contents before confirming. |

The feed starts with the 30 most recent Daily Note dates. Scroll down to load 30 more, or scroll up if you’ve put the oldest dates first. You can also click **Load older memos**.

**Date order** and **Memo order** affect only the feed. Long memos show three lines by default. Set **Min. preview height** in pixels or clear it to restore the default.

## FAQ

### Why can I read memos but not add one?

Check your SiYuan version and make sure the writable notebook is selected and open. Adding to a past date requires an existing Daily Note. If the notebook has several Daily Notes for that date, adding a memo is disabled. If the first list is a task list, numbered list or folded list, edit the original note. Memo Flow won’t skip to the next list.

### Where do embedded results come from?

Cards show read-only results for embedded SQL queries. Click a result to open its source block or **Open in Daily Note** to locate the memo itself. JavaScript embeds and further embeds inside query results appear as placeholders.

### How do I keep an unconfirmed edit?

Keep the window open. If you have unsaved text, follow the message you see.

- **Could not read the Daily Note.** Click **Copy current text** to back up your work, then click **Retry**.
- **Editing stopped.** Choose **Copy text and refresh** to keep your text. **Refresh without copying** discards unconfirmed input on a successful reload.

If you’re unsure whether a memo was added, refresh and check the original note before trying again.

### Which actions need extra care?

- Memo Flow limits some commands that could affect other memos. To merge two memos or change their order in the note, choose **Open in Daily Note**.
- Avoid editing the same memo in two windows. Content added after the final deletion check can be deleted too, and undo may not restore it.
- Resolve pending edits before switching notebooks. Switching cannot recall writes already sent to SiYuan.
- Check the scope of commands from other plugins and unfamiliar SiYuan commands. They can affect content outside the current card.

## Feedback and license

[Open an issue](https://github.com/CherryGS/sy-memo-flow/issues) with your SiYuan and plugin versions, platform and steps to reproduce the problem. Remove private note content from examples and screenshots.

Memo Flow is closed source. You may install and use it and redistribute the complete, unchanged official `package.zip`. See the [license](LICENSE) for details. Third-party components retain their own licenses.
