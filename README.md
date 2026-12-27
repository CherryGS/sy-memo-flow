# Memo Flow for SiYuan

[简体中文](README_zh_CN.md) · Desktop app and desktop web · `sy-memo-flow`

Browse the lists in your Daily Notes as a single feed grouped by date. Find a line you wrote this morning or a reading list from last month. **Each memo is a list item in the original Daily Note.** Open the note in SiYuan to keep working on the same blocks.

![Memo Flow in dark mode with dated groups, tags and a nested bookshop list](screenshots/feed-en.png)

## First steps

1. Enable **Memo Flow** in SiYuan. Open it from the top bar.
2. Click the gear beside the search field. Choose a **Writable notebook**. SiYuan saves this choice in the current workspace. Leave it unset to browse and search without writing.
3. Open today’s Daily Note in that notebook. If it doesn’t exist, create it in SiYuan, then click **Refresh** in Memo Flow.
4. Click **New memo** beside **Today**. Type a line, press `Esc` to return to the preview, then open the Daily Note to see the new list item.

![Settings for the writable notebook, date order and memo order](screenshots/settings-en.png)

The feed includes Daily Notes from all open notebooks. You can add, edit and delete memos only in existing Daily Notes in the selected notebook. Writing uses the native editor in SiYuan **3.9.1**. Finish editing and resolve any unconfirmed changes before switching notebooks.

## How a note becomes a feed

Memo Flow reads the date from SiYuan’s Daily Note attributes. It uses the **first top-level list** in each note. Each direct item becomes one memo. Headings are fine. Lists inside quotes or super blocks don’t count.

```markdown
## Quick notes

- Visit the bookshop on Saturday
  - Find a walking guide
  - Browse the photography shelf
- Repot the mint

## Tomorrow

- Pick up a parcel
```

This note contributes two memos. Both errands at the bookshop stay together. The parcel belongs to a second list and stays out of the feed.

The feed covers the 30 most recent distinct Daily Note dates. In settings, **Date order** controls which day appears first. **Memo order** controls the order within each day. Neither setting rearranges the original list.

## Find an older memo

Type keywords in **Search memos** to search Daily Notes across all dates, including those outside the recent feed. SiYuan’s keyword search can find text in a paragraph or nested list. Each matching memo appears once. Expand a long memo to see highlighted text below the fold.

![Search results for “bookshop” with highlights on three dates](screenshots/search-en.png)

Use **Clear search** to return to your previous reading position. Click **Refresh** to repeat the current search after changes to the original notes.

## Capture and edit

| Task | How |
| --- | --- |
| Add a memo for today | Click **New memo** beside today’s date or double-click blank space in the feed. The double-click always targets today. |
| Add a memo for an earlier day | Click **Add memo** beside its date. **Back to reading** returns to your position before the first jump, even after several additions. |
| Edit a memo | Click the text. SiYuan saves to the Daily Note as you type. Press `Enter` for a paragraph within the memo. Press `Esc` or click outside the card to leave. |
| Insert a tag or reference | Type `#`, `((` or `[[` and pick a tag, block or document from SiYuan’s suggestions. Select text to format it. |
| Delete a memo | Hover over an editable card, click the delete button in the upper right and check the confirmation. Deleting a memo removes every paragraph and nested item in it. |

New items go at the end of the first top-level list when it is an ordinary bullet list. If there is no top-level list, Memo Flow creates one at the beginning of the note. Leaving a new item blank keeps an **(Empty memo)** that you can fill in later.

### Why can’t I add a memo?

- Check that the writable notebook is selected and open in SiYuan.
- The notebook needs exactly one Daily Note for that date. Create missing notes in SiYuan. With multiple notes on one date, you can still edit existing memos with a verified source.
- If the first list is a task list, numbered list or folded list, use the original note. Memo Flow won’t skip ahead to a later list.

## Undo and recovery

**Undo and redo follow the history of the entire Daily Note.** The short-lived undo button after deletion reverses the note’s latest change. If someone edits it after the deletion, their edit may be undone first. Use **Go to memo** to inspect the affected item.

Avoid editing the same memo in two windows at once. Switching notebooks cannot recall writes already sent to SiYuan. A final check runs before deletion, but content added immediately after that check can also be deleted and may be unrecoverable through undo. Other plugins and unfamiliar native commands can act beyond the current card.

If a write is unconfirmed, keep the window open. Use **Retry** to check the source again, or **Copy text and refresh** to keep your text. **Refresh without copying** discards unconfirmed input on a successful reload. If you are unsure whether a memo was added, refresh and inspect the original note before trying again.

## Manual installation

1. Download [package.zip](https://github.com/CherryGS/sy-memo-flow/releases/latest/download/package.zip) from the [latest release](https://github.com/CherryGS/sy-memo-flow/releases/latest).
2. Extract it into `data/plugins/sy-memo-flow/` in your SiYuan workspace. Check that `plugin.json` and `index.js` sit directly inside that folder.
3. Reload SiYuan and enable **Memo Flow**. The interface follows SiYuan’s language and uses Simplified Chinese for Chinese locales and English otherwise.

## Feedback

[Open an issue](https://github.com/CherryGS/sy-memo-flow/issues) with your SiYuan and plugin versions, platform and steps to reproduce the problem. Remove private note content from examples and screenshots.

## License

Memo Flow is closed source. You may use the plugin and redistribute the complete, unchanged official `package.zip`. See the [license](LICENSE) for details. Third-party components retain their own licenses.
