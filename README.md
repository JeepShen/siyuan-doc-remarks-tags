# Document Remarks & Tags

A SiYuan plugin that shows the block remarks (memo) and tags of the current document in a right-side panel, similar to Feishu document comments. It is designed for private deployments and works in the browser frontend.

## Features

- Uses a native SiYuan dock panel, with the same icon style as the **Backlinks** sidebar button. It docks on the right by default and sits side by side with the editor.
- Show/hide the panel from the dock bar icon or the top bar icon.
- Two tabs: **Remarks** and **Tags**.
- Remarks list shows the block excerpt and the memo content. Click an item to scroll to and flash the block.
- Tags list groups tags of the current document with occurrence counts. Click a tag to jump to its first block and flash all matching blocks.
- Drag the dock icon to move it between the left and right sides, or choose the initial dock position in settings (takes effect after restart).
- Settings: show panel on load, dock position, show/hide remarks, show/hide tags, panel width.
- Automatically refreshes when switching documents and when document data changes.
- Supports `desktop`, `mobile`, `browser-desktop`, `browser-mobile` frontends.

## Install (private deployment / browser / offline)

> In an offline environment do **not** use the online Marketplace install entry and do not enter any "marketplace URL". SiYuan will try to reach the network and report `invalid marketplace url`. Use the folder method below instead.

1. Copy this folder into the workspace on the machine that runs the SiYuan kernel (for browser access this is still the server-side workspace):

   ```
   <workspace>/data/plugins/doc-remarks-tags
   ```

   `plugin.json`, `index.js`, `index.css`, `i18n/`, `icon.png` must be directly inside the folder. Do not add an extra nested folder.

2. Restart the SiYuan kernel (restart the container for Docker). Refreshing the browser is not enough because the plugin list is scanned by the kernel.

3. Open SiYuan in the browser, go to **Settings → Marketplace → Downloaded**, find **Document Remarks & Tags** and enable it.

4. Hard refresh the browser page (Ctrl+F5) so `index.js` / `index.css` are loaded.

No build step is required: the plugin is plain CommonJS JavaScript and is loaded directly by SiYuan.

## Usage

- Click the comment button on the right edge (or the top bar icon) to open the panel.
- Use the header buttons to refresh, switch the dock position, open settings, or close the panel.
- Click a remark card to locate the corresponding block.
- Click a tag to locate the first block with that tag; all blocks with the tag are flashed briefly.

## Settings

- **Show panel**: automatically open the panel after loading.
- **Dock position**: right (default) or left.
- **Show remarks / Show tags**: toggle each section.
- **Panel width**: 280 - 560 px.

## Data source

The plugin reads the current document ID from the active editor and queries the SiYuan SQL API:

- remarks: `blocks.memo`
- tags: `blocks.tag`

No kernel plugin or external service is required, which keeps it suitable for private browser deployment.

## License

MIT
