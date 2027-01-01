## 0.1.0-alpha.101 - 2027-01-01

### New Features

- **Properties Sidebar**:
  - **Workspace Duplicate Keys Audit**: A new collapsible "Duplicate Keys" section helps you find notes containing duplicate or case-conflicting frontmatter keys (such as `status` and `Status`) across your entire vault.
  - **Conflict Breakdown & Quick Navigation**: Expand any duplicate property group to see affected files, occurrence counts, and exact casing variants, with one-click jump-to-file navigation.
  - **Search & Filter Support**: The duplicate keys section automatically filters based on your sidebar search query, making it easy to audit specific metadata across large vaults.

### Improvements

- **Properties Widget**:
  - **Visual Duplicate Warnings**: Notes with duplicate frontmatter keys now feature amber warning indicators and descriptive tooltips in the editor header, making metadata issues immediately visible.
  - **Real-Time Key Validation**: Adding or renaming a property now validates keys in real time, alerting you with inline messages and visual highlights if a key already exists (case-insensitively).
  - **Non-Destructive Frontmatter Handling**: Files with pre-existing duplicate keys are safely preserved verbatim upon loading until you explicitly choose to rename or remove them.

### Fixes

- **Properties Widget**:
  - **Accidental Key Collisions**: Blocked the submission of duplicate property names when adding or renaming keys, preventing silent YAML overwrites and conflicting metadata.

## 0.1.0-alpha.100 - 2026-12-31

### New Features

- **Terminal Tabs (Main Window & VaporNote)**:
  - **Integrated Terminal Tabs**: Open full terminal sessions directly as tabs inside both the Main Window and VaporNote, alongside your notes, PDFs, and web pages.
  - **New Terminal Commands**: Added **New Terminal Tab** (opens in whichever window is currently active), **New Terminal Tab in Main Window**, and **New Terminal Tab in VaporNote**. The existing floating command has been renamed to **New Floating Tab** for clarity.
  - **Open from Home View**: `Cmd/Ctrl+Click` or middle-click the Terminal card on the Home tab to open it as a tab instead of launching the floating terminal.
  - **Built-in Find Bar**: Press `Cmd/Ctrl+F` in any terminal tab to search across scrollback output—including wrapped lines and wide/CJK characters—with a Match Case (`Aa`) toggle, match counter, `Enter` / `Shift+Enter` navigation, and automatic pre-fill from selected text.
  - **Working Directory Persistence**: Terminal tabs automatically track their current directory (via OSC 7 and OS process detection on macOS/Linux) and restore it when reopening your workspace or restoring a closed tab. If a saved directory no longer exists, tabs fall back cleanly to your workspace folder or home directory.
  - **Tab Context Menu & Dynamic Titles**: Right-click inside a terminal tab for Copy, Paste, Select All, Clear Buffer, Find, New Terminal Tab, and Close Tab. Tab titles also update dynamically to reflect your active shell or running command.
  - **Quick Process Restart**: When a shell or process exits, the exit code is displayed in the terminal—press `Enter` to restart the session immediately.

### Improvements

- **Floating Terminal Theme Sync & Polish**:
  - **Automatic Light & Dark Theme Matching**: The floating terminal and terminal tabs now share a unified color palette that automatically syncs with Mirage's theme—updating live when you switch between light and dark modes.
  - **Refined Chrome & Cross-Platform Fonts**: Updated terminal headers, backgrounds, borders, cursor accent colors, and slimmer scrollbars for a more cohesive look, and expanded the default monospace font stack (`Menlo`, `Monaco`, `Cascadia Code`, `Fira Code`, `Consolas`, `DejaVu Sans Mono`) for crisp rendering across macOS, Windows, and Linux.
  - **Updated Context Menu Shortcut Hint**: The Copy menu item now displays `Cmd+C` on macOS and `Ctrl+Shift+C` on Windows/Linux.

- **Extensions Workbench (Right Sidebar)**:
  - **Inline Copy Confirmations**: Removed the separate green feedback banner in favor of direct, in-place confirmation states. **Copy Bundle File** now flashes `✓ Copied!` and **Copy Files** flashes `✓ Copied (N)` for 1.5 seconds (automatically resetting if you change your selected files or options). Clipboard errors now surface as toast notifications.
  - **Local CLI / Terminal Section & `INSTRUCTIONS.md` Toggle**: Added a clear visual divider separating web AI bundling actions from local terminal workflows, along with a new **Write INSTRUCTIONS.md (SDK guide)** toggle (enabled by default and remembered across sessions). When enabled, opening the internal terminal writes an up-to-date `INSTRUCTIONS.md` containing the Mirage Extension SDK reference (replacing `MODIFY_PROMPT.md`); when disabled, the terminal opens cleanly without creating extra files.
  - **Cleaner Action Cards**: Removed redundant arrow icons on bundle action cards and dropped the extra toast notification when clicking **Bundle & Open Google AI Studio**, since the app immediately opens AI Studio and switches to the Apply tab.

- **Extensions Settings**:
  - **Streamlined Installed View**: Removed the legacy Merge / Combine Extensions mode (including the Merge button, selection checkboxes, bottom dock, and synthesis modal) to keep the Installed Extensions view simpler and focused on core create, modify, fork, and publish workflows.

- **Terminal Ergonomics & Navigation**:
  - **Shell Control Shortcut Protection**: When a terminal tab is focused, shell control chords are protected from being hijacked by app shortcuts—preventing `Ctrl+<key>` from remapping to `Cmd+<key>` on macOS, and preserving core control sequences (`Ctrl+A/C/D/E/K/L/R/U/Z`) on Windows/Linux. Standard copy/paste (`Cmd+A`, `Cmd+C`, `Cmd+K` on macOS; `Ctrl+Shift+C`, `Ctrl+Shift+V`, and `Ctrl+C` when text is selected on Windows/Linux) continues to work seamlessly.
  - **Tab History & Focus Handling**: Opening custom views (such as terminal tabs) from the Home view now properly preserves back/forward tab history, and focusing the active editor or restoring VaporNote from a minimized state cleanly restores focus and rendering to active terminal tabs.

### Fixes

- **Cross-Platform Terminal Launching**: Fixed shell startup on Windows and Linux by removing the hardcoded POSIX `-l` login flag. Windows now defaults to PowerShell (`-NoLogo`) and launches `cmd.exe` cleanly when configured, while macOS (`/bin/zsh` → `/bin/bash` → `/bin/sh`) and Linux (`/bin/bash` → `/bin/zsh` → `/bin/sh`) use safe shell fallback chains.
- **Responsive Search Progress Updates**: Fixed an issue where search progress indicators could stall during large workspace scans after reaching the displayed file limit or while reading non-matching and unreadable files. Scan counts now continue updating smoothly until search completes.
- **Settings Modal Header**: Fixed the Settings modal header briefly defaulting to "Extensions" instead of "Settings" before displaying the active section.
- **Terminal Session Cleanup**: Ensured terminal processes are properly terminated when closing a tab, closing VaporNote, or closing a window, preventing orphaned background shell sessions.

## 0.1.0-alpha.99 - 2026-12-30

### New Features

- **Interactive Wikilinks & URLs in Properties**:
  - **Clickable Note and Web Links**: Frontmatter property values and list items now recognize and render active Wikilinks (including aliases and section anchors) as well as web URLs. Click any link to open it directly, or Cmd/Ctrl+Click to open it in a new or background tab.
  - **Unresolved Link Tracking**: Wikilinks to files that don't yet exist are clearly marked as unresolved so you can spot missing notes at a glance.
  - **Wikilink Autocomplete & Suggestions**: Typing `[[` inside property inputs, list pills, or the add-property field opens the Quick Switcher suggest popup, making it effortless to link other notes within metadata.
  - **Bracket Auto-Closing**: Typing `[` automatically inserts matching brackets (`[]` and `[[]]`), with smart skip-over when typing `]` and pair deletion on Backspace.

- **Multi-Line Text Properties**:
  - **Preserved Line Breaks**: Text properties now fully preserve multi-line text and newlines instead of collapsing values into a single line.
  - **Auto-Expanding Editor**: Editing a text property now opens an auto-sizing input area. Press `Shift+Enter` to insert a new line, and press `Enter` or `Tab` to commit your edits.

### Improvements

- **Properties UX & Layout**:
  - **Context Menu Editing**: Replaced hover edit buttons with a streamlined right-click context menu ("Edit URL", "Edit item", or "Edit value"), keeping metadata cards clean and focused while preventing accidental clicks.
  - **Responsive Text Wrapping**: Long text entries and links now wrap naturally and adjust row height to ensure full readability without truncating content.
  - **Real-Time Link Refreshing**: Property links automatically update their resolved or unresolved visual state when files in your workspace are added, renamed, or modified.

### Fixes

- **Properties & Frontmatter**:
  - **YAML Escape Handling**: Fixed an issue where escaped backslashes in quoted strings could inadvertently be interpreted as newline formatting.
  - **Unnecessary Document Updates**: Prevented redundant file modifications from firing when confirming unchanged property values or URLs.

- **Menu Display**:
  - **Ampersand Formatting**: Fixed a display issue where menu items with ampersands (such as "Date & Time") could appear clipped or hide characters.

## 0.1.0-alpha.98 - 2026-12-29

### New Features

- **Frontmatter Property Types & Controls**:
  - **Typed Properties System**: Assign dedicated data types—including Text, List, Number, Checkbox, Date, and Date & Time—to frontmatter metadata keys across your workspace.
  - **Interactive In-Editor Controls**: Edit metadata seamlessly within Live Preview using interactive checkboxes, dedicated date and time pickers, and number inputs.
  - **Property Key Autocomplete**: Automatically suggests existing property keys as you type, complete with data type icons and workspace frequency counts, when adding or renaming properties.
  - **Type Mismatch Warnings**: Displays subtle warning indicators when a note's value doesn't match its configured workspace type, preserving your original YAML without destructive overwrites.
  - **Sidebar Type Mismatch Explorer**: Group and inspect notes containing invalid or mismatched property values from a new collapsible section in the Properties sidebar.
  - **Context Menu Type Switcher**: Right-click any property icon or label to instantly reassign its type across the workspace.

- **Inline Tag Autocomplete**:
  - **Real-Time Tag Suggestions**: Typing `#` inside the markdown editor now opens an autocomplete popover ranking matching tags used across your notes.
  - **Intentional Triggering**: Suggestions only trigger while typing or deleting, avoiding unwanted popups when simply moving the cursor through existing tags.
  - **Live Preview Highlighting**: Actively edited tags display a distinct highlighted style in Live Preview until completion.

### Improvements

- **Frontmatter & Metadata**:
  - **Large Frontmatter Support**: Doubled the frontmatter scan buffer to 8 KB, ensuring large metadata blocks render reliably in the Live Preview properties widget without truncation.
  - **Robust YAML Preservation**: Improved parsing and serialization to preserve comments, quotes, inline arrays, unquoted wikilinks, and nested structures when modifying frontmatter properties.

- **Keyboard Shortcuts & Layouts**:
  - **Unified Key-Chord Engine**: Standardized shortcut capture across the editor, commands palette, and settings for consistent behavior on macOS, Windows, and Linux.
  - **International Layout Support**: Enhanced handling for non-US keyboard layouts and Alt/Option-modified punctuation keys during shortcut recording and execution.

- **File Actions Toolbar**:
  - **Pinned Quick Actions**: Added standardized toolbar access for Move, Rename, Duplicate, Copy to Clipboard, and Delete across file tabs and local file web views.

- **Theme & UI Polish**:
  - **Light Theme Refinements**: Polished colors, borders, and contrast for the Extensions workbench, Search sidebar, Properties view, and modal dialogs.
  - **Clean Modal Presentation**: Separated modal and editor styling to prevent workbench theme rules from bleeding into dialogs and settings views.

### Fixes

- **Wikilinks & Cache**:
  - **Subfolder Link Resolution**: Resolved an issue where unresolved wikilink caches failed to clear after creating a new note in a nested subfolder.

- **Tabs & Navigation**:
  - **Tab Click Guarding**: Tab selection and drag interactions now strictly respond to primary left-clicks, preventing accidental tab switches when right- or middle-clicking.
  - **Closed Tab History Cleanliness**: Replacing a tab in the web viewer no longer incorrectly logs the replaced page into your recently closed tabs history.

- **Extensions & GitHub Authorization**:
  - **Atomic Flow Cancellation**: Cancelling or disconnecting GitHub Device Authorization now reliably terminates background polling immediately.
  - **Settings View Stability**: Guarded asynchronous authorization updates so navigating away from the Extensions settings page will not trigger background render errors.

## 0.1.0-alpha.97 - 2026-12-29

### Improvements

- **VaporNote**:
  - **Context-Aware Fullscreen Shortcut**: Pressing `Cmd+Ctrl+F` (macOS) while interacting with web content in VaporNote now properly toggles fullscreen for the floating VaporNote window instead of targeting the main editor window in the background.
  - **Encrypted Notes Theme Polish**: Password lock screens and inline decryption cards inside VaporNote now share dedicated encryption styles, ensuring consistent typography and card styling across both dark and light themes.

- **Progress Planner**:
  - **Isolated View Styling**: Upgraded UI controls across the Goals Graph, Agenda, Task List, and AI Planner to use dedicated, conflict-free styles. Dropdowns, filter buttons, search fields, and badges now render consistently without visual leakage between different planner views.
  - **Refined Theme Overrides**: Enhanced light-theme color variables across all Progress Planner views to improve contrast and ensure borders, backgrounds, and priority tags match workspace themes.

- **Web Viewer & Browser Tabs**:
  - **Unified Web Lifecycle**: Standardized browser view lifecycle management across both workspace tabs and VaporNote, providing smoother history restoration, faster reload response, and consistent tab opening behavior.
  - **Faster Tab Teardown**: Streamlined the closing routine for web and PDF tabs, immediately releasing system memory without redundant background operations.

- **Sidebar & Navigation**:
  - **Direct Sidebar Routing**: Global search and sidebar view toggles now open directly through the unified layout manager, removing legacy fallback delays when switching views.
  - **Sidebar Tab Polish**: Cleaned up sidebar mode tab interactions to ensure smooth drag-and-drop feedback, consistent pointer cursors, and clean text-selection prevention.

- **Settings & Preferences**:
  - **Modular Settings Navigation**: Re-architected settings sections for AirSketch, Progress Planner, VaporNote, and Quick Switcher, resulting in snappier section transitions and instantaneous hotkey and rule synchronization.

### Fixes

- **VaporNote**:
  - **Window Fullscreen Scoping**: Fixed an issue where triggering fullscreen inside an OS-wide floating VaporNote window could inadvertently force the main Mirage Editor window into fullscreen instead.

- **Web Viewer & PDF Tabs**:
  - **Resource Cleanup on Tab Close**: Resolved an issue where closing browser tabs dispatched redundant teardown calls, ensuring quiet and clean process disposal.
  - **Connection Error Tab Titles**: Corrected tab header behavior so that unreachable sites immediately update their tab titles and clear stale favicons.

- **Workspace & Interface**:
  - **Sidebar Tab Style Collisions**: Fixed shadowed CSS rule definitions on sidebar tabs that could cause visual styling inconsistencies when docking or switching side panels.

## 0.1.0-alpha.96 - 2026-12-27

### Improvements

- **Web Viewer**:
  - **Embedded Media & Subframe Performance**: Optimized how ad-blocking and video-enhancement scripts are injected into subframes and embedded media players (such as YouTube iframes). Redundant background executions are now skipped, significantly reducing CPU overhead and eliminating stutter on media-heavy pages.

- **VaporNote**:
  - **Smooth Opacity Scrubbing**: Overhauled real-time transparency handling so that adjusting the opacity slider while web tabs are loading no longer causes style thrashing, interface lag, or background script pileups.
  - **Complete Styling Parity**: Fully unified the Markdown stylesheet pipeline into VaporNote, ensuring that tables, callouts, syntax-highlighted code blocks, inline HTML, and LaTeX math formulas render with identical polish across both the main workspace and VaporNote.

### Fixes

- **VaporNote**:
  - **Preserved Web Page Backgrounds**: Resolved an issue where transparency rules bled through active web views, stripping website background styling and rendering web pages transparent or unreadable. Web pages now maintain their intended backgrounds while the window canvas transitions smoothly.

## 0.1.0-alpha.95 - 2026-12-26

### Improvements

- **Markdown Editor**:
  - **Reliable Image Attachments**: Improved image drop handling using modern system file resolution, ensuring dragged-and-dropped images reliably save to your workspace attachments folder.
  - **Context Menu Image Pasting**: Upgraded clipboard image detection in the editor's right-click menu, allowing copied images to paste smoothly into notes even when no plain text is present.

- **Web Viewer**:
  - **In-Window Fullscreen Adaptation**: In-window video and browser fullscreen views now automatically resize and adapt when resizing or maximizing the main editor window.
  - **Intelligent Focus Retention**: Refined surface and tab focus management so returning from web views or closing background tabs seamlessly hands keyboard focus back to your active workspace document.

- **Progress Planner & Agenda**:
  - **Agenda Timeline Rendering**: Optimized time calculation across the 24-hour agenda gutter, delivering faster week view rendering and clear 12-hour AM/PM schedule labels.

- **File Operations**:
  - **Linux Clipboard Feedback**: Added clear diagnostic notifications when copying files to the system clipboard on Linux environments lacking `wl-copy` or `xclip`.

### Fixes

- **Markdown Editor & Live Preview**:
  - **Table Row Reordering**: Resolved an issue where dragging and reordering table rows in Live Preview could inadvertently mutate surrounding row data.
  - **Cursor Scroll Visibility**: Improved scroll-into-view detection during editor transactions, ensuring your cursor and active edits stay visible on screen.
  - **Word Count Toggle**: Fixed a potential error when clicking the status bar counter to switch between word and character count views.

- **PDF Viewer**:
  - **Page Canvas Rendering**: Fixed canvas initialization parameters during PDF page renders to ensure documents display cleanly without missing page surfaces.

- **Note Encryption**:
  - **Key Derivation Compatibility**: Resolved a buffer type issue during PBKDF2 encryption key derivation, ensuring locked notes decrypt reliably across all operating systems.

- **Account Security**:
  - **Workspace Configuration Hygiene**: Fixed GitHub credential handling so authorization tokens are thoroughly stripped from local workspace configuration files upon sign-out.

## 0.1.0-alpha.94 - 2026-12-24

### New Features

- **In-App Auto-Updates**:
  - **Silent Background Updating**: Mirage Editor can now automatically check for pre-release updates and download them quietly in the background without interrupting your workflow.
  - **Seamless Restart & Staged Installs**: Downloaded updates stage silently and apply automatically next time you quit and reopen the app, or you can restart immediately with a single click.
  - **Quick Menu & Command Palette Access**: Manually check for updates anytime via the native application menu (**Mirage Editor → Check for Updates…** on macOS or **File → Check for Updates…** on Windows/Linux) or via the Command Palette (**App: Check for Updates**).

- **Update Preferences & Visual Status Indicator**:
  - **Dedicated Workspace Settings Panel**: Control your update behavior under **Settings → Workspace**, featuring real-time release status descriptions, a manual update trigger, and toggles for automatic background checks and downloads.
  - **Sidebar Update Badge & Progress Track**: A persistent status indicator at the bottom-left of the Settings modal shows your running version, live download progress, and a dedicated **Restart to Update** action whenever a new version is ready.

### Improvements

- **Session Preservation on Restart**:
  - **Zero Data Loss Protection**: Applying an update safely flushes all active editor buffers, workspace layout configurations, cached metadata, and VaporNote states before restarting, ensuring your session restores seamlessly.

- **macOS Security & Installation Experience**:
  - **Apple Developer ID Signing & Notarization**: Official macOS releases now feature Apple-notarized Hardened Runtime binaries, eliminating Gatekeeper warnings and providing a smooth, trusted installation experience.

## 0.1.0-alpha.93 - 2026-12-23

### New Features

- **Extension Workbench**:
  - **Persistent File Selection**: Custom file selections and exclusions are now automatically saved per extension and workspace. Your file checklist choices persist across sessions and extension switches, new files are included automatically, and removed files are cleanly pruned from memory.
  - **Live Included Files Counter**: A dedicated badge now appears directly next to the "Files to Include" header displaying the exact count of selected files against total files (e.g., `(3/4)`), complete with full dark- and light-theme support.

### Improvements

- **Extension File Management**:
  - **Default Full Inclusion**: Removed the previous 25,000-character limit that automatically unchecked large files, ensuring all extension files are included by default for a complete project context.
  - **Refined Inventory Summaries**: Streamlined the inventory descriptions in generated modification bundles for clearer, more neutral labeling when files are excluded.

### Fixes

- **Extension Patching & Code Modifications**:
  - **Nested Template Escape Safeguards**: Resolved an issue where patches containing nested template literals could silently drop escape characters (such as `\`` or `\${`). The dry-run patch validator now detects unescaped replacements upfront and provides clear diagnostic warnings rather than applying broken syntax.

## 0.1.0-alpha.92 - 2026-12-23

### New Features

- **Document Properties**:
  - **Drag-and-Drop Property Reordering**: You can now easily reorder frontmatter metadata by grabbing the drag handle (`⋮≡`) on any property row. Displaced properties smoothly shift out of the way in real time, and changes automatically update your note's YAML frontmatter when released.
  - **Dedicated Drag & Rename Handles**: Clicking a property's label continues to trigger inline renaming, while clicking and dragging the handle is dedicated to reordering—preventing accidental edit prompts when moving rows.

### Improvements

- **Live Preview Selection Polish**:
  - **Accurate Triple-Click & Multi-Line Selection**: Triple-clicking a line or selecting text across line boundaries no longer inadvertently exposes raw markdown syntax (such as checkboxes, callout prefixes, or blockquotes) on neighboring lines.
  - **Context-Aware List Marker Reveal**: Selecting only the text inside a bullet or numbered list item keeps the visual marker intact. Expanding your selection to the start of the line cleanly reveals the underlying `- ` or `1. ` syntax for precise editing.
- **Web Viewer & Vapor Tab Favicons**:
  - **Verified & Resilient Favicon Loading**: Web tab favicons are now verified and processed safely in the background, preventing broken image placeholders and unauthenticated network requests in tabs.
  - **Automatic Fallback & Lean Session Storage**: Tabs now instantly fall back to the default globe icon if a site's favicon fails or returns a 404. Saved workspace and Vapor session files no longer store redundant image data, keeping layout saves fast and lightweight.
- **Web Browsing**:
  - **Cleaner Incognito Notifications**: Streamlined the notification prompts displayed when toggling incognito browsing mode on and off.

### Fixes

- **Task & Checkbox Formatting**:
  - **Stricter Checkbox Delimiters**: Fixed an issue where brackets immediately followed by text without a space (e.g., `- [ ]Text`) were mistakenly parsed as active task checkboxes. Checkboxes now strictly require whitespace or a line break following the closing bracket.
  - **Metadata Cache Task Accuracy**: Aligned vault metadata indexing with markdown preview rules so improperly formatted list brackets are no longer indexed as valid tasks.

## 0.1.0-alpha.91 - 2026-12-23

### New Features

- **App-Wide Light Theme & System Appearance**:
  - **Comprehensive Color Theme Modes**: Added full support for System, Dark, and Light appearances, selectable under **Settings → Appearance**. When set to System, Mirage automatically adapts to your operating system's color scheme.
  - **Seamless Multi-Window Sync**: Theme changes instantly apply across the entire workspace, including the primary editor, floating VaporNote windows, the PDF viewer, quick switchers, modals, web error screens, and toast notifications.
  - **Dedicated Editor Themes**: Introduced purpose-built light themes for both Live Preview Markdown and code editing, featuring tuned syntax highlighting, subtle indent guides, and contrast-matched gutters.

- **Sanitized Inline HTML & Highlight Styling**:
  - **Rich Inline HTML Formatting**: Live Preview and Markdown tables now natively render standard inline HTML tags, including `<mark>`, `<kbd>`, `<u>`, `<sub>`, `<sup>`, `<s>`, `<del>`, `<ins>`, `<b>`, `<i>`, `<small>`, `<abbr>`, and `<code>`.
  - **Highlighter Compatibility**: Safely supports custom background and color styling on highlights (such as `<mark style="background: #FFF3A3A6">`).
  - **Intelligent Contrast Detection**: Mirage dynamically evaluates the luminance and opacity of your highlight backgrounds, automatically adjusting nested text, links, and code contrast so highlights stay legible on both dark and light surfaces.

- **Workspace Index Rebuilding**:
  - **Manual Index Rebuild**: Added a dedicated **Rebuild Index** action in Workspace Settings and via the Command Palette (`Workspace: Rebuild Index`) to re-parse all notes and assets from disk.
  - **Live Progress & Stats**: Rebuilding displays indexed note and asset tallies alongside detailed progress toasts, ensuring tags, backlinks, tasks, and document structures are fully refreshed.

### Improvements

- **Tag Parsing**:
  - **Numeric Tag Disambiguation**: Updated tag detection to require at least one letter or underscore. Valid tags like `#3d`, `#2026-goals`, and `#1st-release` remain supported, while issue numbers, dates, and fractions (such as `#1`, `#42`, `#2026`, or `#1/2`) are properly recognized as plain text.
  - **Spellcheck Alignment**: The spellchecker now respects the updated tag rules, skipping valid alphanumeric tags without misclassifying numeric references.

- **Modern Switch Toggles**:
  - **Unified Toggle Design**: Replaced legacy text checkboxes across Community Extension settings, history retention options, and Mirage Cloud owner settings with clean, interactive switch sliders.

- **Welcome Screen & Visual Polish**:
  - **Reordered Onboarding**: Prioritized "Create New Workspace" on the welcome screen with unified button styles.
  - **Refined Branding**: Updated application loading and welcome icons to use clean, drop-shadowed silhouettes that blend seamlessly into both light and dark backgrounds.

- **Theme-Aware Floating & PDF Views**:
  - **PDF Stage Adaptation**: PDF reader controls, search drawers, page navigation, and document backdrops now adapt directly to the active workspace theme.
  - **VaporNote Theme Alignment**: Floating scratchpad tabs, header controls, and inputs now transition smoothly between dark and light modes.

### Fixes

- **Metadata Tag Isolation**:
  - **Attribute Hex Color Exclusion**: Prevented hex color codes within HTML style attributes (such as `<mark style="background: #BBFABBA6">`) from accidentally registering as vault tags or task tags in the metadata index.

- **Modal Dialog Theming**:
  - **Dynamic Theme Tokens**: Replaced static dark background colors and hardcoded borders in confirmation, input, and scheduling dialogs with responsive theme tokens, eliminating visual contrast issues in light mode.

## 0.1.0-alpha.90 - 2026-12-22

### New Features

- **Web Viewer Browsing History**:
  - **Workspace History Tracking**: Visited web pages are now automatically logged with their titles, URLs, and favicons directly inside your current workspace (capped at 1,500 entries). Browsing remains completely private while in Incognito mode or viewing local files.
  - **Quick Search Command**: Use the new `Web Viewer: Search History` command to search your browsing history by title or URL. Press `Cmd+Enter` to launch any result directly into a background tab.
  - **Dedicated History Manager**: Browse your past visits under **Settings → Web Viewer**, neatly organized into date groups (*Today*, *Yesterday*, *Last 7 Days*, and *Older*) with visit counters and relative timestamps. You can filter entries in real time, remove individual items, or wipe history entirely.
  - **Two-Step Safe Clear**: Added a safe, two-step confirmation button to clear browsing history without accidental clicks, complete with `Escape` or click-outside dismissal.
  - **Privacy Toggle**: A dedicated toggle in Web Viewer Settings lets you disable browsing history recording at any time.

### Improvements

- **Settings UI Polish**:
  - **Sleek Switch Toggles**: Upgraded checkboxes across all settings panels to modern pill-style slider switches, replacing plain text labels with a cleaner, more responsive aesthetic.
  - **In-Place Updates**: Toggling features (such as Word Count, Spellcheck, Terminal Priority, and Web Viewer tools) no longer tears down or re-renders the settings panel, eliminating visual layout jitter.

- **Web Viewer Tab Navigation**:
  - **Background Link Opening**: Selecting **Open Link in New Tab** from the webview context menu now opens links in the background, allowing you to queue up reading material without losing focus on your active page in both the main workspace and VaporNote.

- **Sidebar Navigation**:
  - **Animated Menu Chevrons**: Replaced static buttons on sidebar view headers with animated chevrons that smoothly rotate 180° when managing pane views.
  - **Cleaner Header Titles**: Streamlined sidebar titles from "Workspace Properties" and "Workspace Tags" to concise "Properties" and "Tags" headings.

### Fixes

- **Tag & Link Indexing**:
  - **Code Block Exclusion**: Prevented hex color codes (e.g., `#D98999`), sample headings, tasks, and wiki links inside fenced code blocks or inline code spans (`` ` ``) from being mistakenly indexed in your workspace tags and link graphs. Existing index caches are automatically updated.

- **Web Viewer Stability**:
  - **Sub-frame Error Prevention**: Guarded video enhancement and full-screen controls against disposed or unmounted iframes on heavy multimedia websites, preventing background runtime errors and script crashes.

## 0.1.0-alpha.89 - 2026-12-22

### New Features

- **Note Creation Workflow**:
  - **Create New Note Command (`Cmd+N` / `Ctrl+N`)**: Instantly create a new note from anywhere in your workspace using the new hotkey or the Command Palette.
  - **Location-Aware Placement**: Automatically creates notes based on your preferred location setting—vault root, the folder of your currently active file, or a custom default folder.
  - **Smart Title Incrementing**: Untitled notes automatically increment cleanly (e.g., `Untitled`, `Untitled 1`, `Untitled 2`) without overwriting existing files or breaking existing note links.
  - **VaporNote Context Awareness**: When triggering note creation while working in VaporNote, the new note seamlessly opens directly in your VaporNote window.

### Improvements

- **Global Search Navigation**:
  - **Tab Reuse by Default**: Clicking a search match line now navigates to the result within the current tab, keeping your tab bar clean and uncluttered.
  - **Open Results in New Tabs**: Hold `Cmd` (macOS) or `Ctrl` (Windows/Linux) while clicking any search match, "Open note" row, or overflow match button to open the note in a new tab.

- **Website Shortcuts Management**:
  - **Dedicated Management Sub-Page**: Moved website shortcuts into a dedicated view accessible via a summary card in Web Viewer Settings, keeping configuration clean and focused.
  - **Live Filter & Search**: Added a search bar to instantly filter shortcuts by site name, raw URL, friendly domain label, or assigned hotkeys (supporting aliases like `cmd` or `opt`). Pressing `Esc` instantly clears the search.
  - **Top-Pinned Shortcut Creation**: The "+ Add shortcut" action is now pinned to the top of the list, prepending new entries at the top so you never have to scroll through long lists to add a site.
  - **Inline Delete Confirmations**: Added an inline "Cancel" and "Delete" confirmation prompt to prevent accidental shortcut deletion, complete with `Esc` key dismissal.

### Fixes

- **Editor Navigation**:
  - **Active Tab Line Jumping**: Fixed an issue where clicking a search match for a file already open in your active tab would fail to scroll and jump the cursor to the target line.

## 0.1.0-alpha.88 - 2026-12-22

### New Features

- **Website Favicons in Tabs**:
  - **Live Website Favicons**: Web tabs in both the main workspace and VaporNote now display real site favicons directly beside the tab title, making open web pages instantly recognizable.
  - **Smart Icon Selection**: Automatically detects and picks the crispest icon candidate available (prioritizing sharp SVG and high-resolution icons) while ignoring insecure or malformed icon sources.
  - **Session & History Persistence**: Favicons stay attached to tabs across tab restorations, forward/backward history navigation, and "Reopen Closed Tab" actions.
  - **Modern Vector Fallback**: Replaced the previous globe with a sleek, minimalist SVG globe icon whenever a site lacks a favicon or is loading.

- **Universal HTML5 Video Enhancer**:
  - **Works Across All Websites**: Video enhancements are no longer restricted to YouTube. The enhancer now automatically works on any HTML5 video player across the web, including videos nested within iframes and Shadow DOM players (such as Vimeo, Reddit, and course platforms).
  - **Universal In-Window Fullscreen**: Press `F` on any website to expand the active video to fit the entire tab window without triggering distracting OS-level fullscreen takeovers. Press `Escape` at any time to return to the standard view.
  - **Quick Speed Controls**: Tap `D` to speed up and `S` to slow down video playback in 0.1x increments (from 0.1x up to 16x), or press `R` to toggle between 1.0x and your custom speed.

### Improvements

- **Website Shortcuts Settings**:
  - **Redesigned Management Interface**: Replaced bulky setting cards with a unified, compact list view featuring automatic favicon tiles and letter monograms.
  - **Inline Editing**: Click directly on any shortcut's name or address to edit it inline—press `Enter` to commit changes or `Escape` to discard.
  - **Clean Display Subtitles**: URLs are formatted into clean, readable domain labels, including automatic friendly titles for Google Docs, Sheets, Slides, and Drive links without exposing cluttered IDs.
  - **Streamlined Hotkey & Shortcut Management**: Assign hotkeys with a quick "Set hotkey" pill, clear assigned keys via an inline `✕` button, remove entries with a dedicated trash button, or add new sites via the "+ Add shortcut" button.

### Fixes

- **Video Enhancer Input Safety**:
  - **Typing Safeguards**: Prevented video shortcut keys (`D`, `S`, `R`, `F`) from intercepting keystrokes when typing into text boxes, search inputs, textareas, or rich-text editable fields.
  - **Active Video Detection**: Enhanced video selection logic to correctly prioritize the video that is actually playing and visible, avoiding accidental control of hidden or background video players (e.g., when browsing video feeds).

- **Web Viewer Navigation & Error Handling**:
  - **Favicon Synchronization**: Tab favicons now reset appropriately whenever you navigate across different origins or encounter error pages, preventing outdated icons from persisting on the tab.

## 0.1.0-alpha.87 - 2026-12-22

### New Features

- **Encrypted Notes in VaporNote**:
  - **Full VaporNote Integration**: Encrypted notes (`.mdenc`) are now fully supported inside VaporNote, allowing you to create, view, unlock, and edit password-protected files within the floating window.
  - **Dedicated Lock Controls**: Added a quick-lock button to the VaporNote header toolbar, allowing you to instantly secure open notes at any time.
  - **Seamless Command Palette Support**: You can now run encryption, decryption, and locking commands directly from VaporNote.

- **Inline Note Unlock Screen**:
  - **Embedded Card Interface**: Replaced modal popups with a modern, built-in lock screen embedded directly into the editor view.
  - **Password Visibility Toggle**: Easily toggle password visibility on or off with an integrated reveal button.
  - **One-Click Permanent Decryption**: Includes a built-in "Remove encryption" action directly on the lock screen to easily restore protected notes back to standard `.md` markdown files.

- **Complete File Navigation Toolbar**:
  - **Full Toolbar Parity**: Encrypted notes now feature the full top navigation bar in the main workspace, including Back/Forward history navigation, adaptive breadcrumbs, file management actions (Move, Rename, Duplicate, Copy, Delete), and file context menus.
  - **Quick Lock Button**: An outline padlock button appears in the toolbar when an encrypted note is open, making re-locking instant.

### Improvements

- **Cross-Surface Lock & Unlock Sync**:
  - **Real-Time Synchronization**: Unlocking or locking an encrypted note in the main editor automatically synchronizes across all open leaves and VaporNote windows without re-prompting.
  - **Secure Session Memory**: Passwords cached in memory are automatically cleared as soon as all tabs for that note are closed or when switching vaults.

- **History & Workspace Restoration**:
  - **Tab Reopening**: Reopening previously closed tabs (`Cmd+Shift+T`) now cleanly restores encrypted notes to their secure unlock view.
  - **Session & Back/Forward Navigation**: Navigating note history or launching the app with saved workspace tabs properly routes `.mdenc` notes through the inline lock screen rather than attempting to render raw container data.

- **Quick Switcher & Wikilinks**:
  - **Instant Search Indexing**: Converting notes to or from `.mdenc` immediately reflects in the Quick Switcher and Recent Notes without requiring a vault reload.
  - **Smart Link Resolution**: Internal `[[wikilinks]]` automatically detect and resolve `.mdenc` files without appending redundant `.md` extensions.

- **UI & Notification Polish**:
  - **Quiet Workflow**: Removed unnecessary toast notifications when locking or unlocking notes to minimize interruptions.
  - **Clean Tab Titles**: Removed static lock suffixes from tab headers in favor of clean document titles and clear toolbar lock status.

### Fixes

- **Decryption Security Guard**:
  - **Protected Note State**: Fixed an issue where locked tabs could attempt automatic background decryption if stale session credentials remained in memory.

- **Sidebar Opening to VaporNote**:
  - **Preferred Surface Routing**: Fixed an issue where clicking `.mdenc` files from the sidebar file explorer failed to open in VaporNote when VaporNote was set as the preferred surface.

- **Background Tab Focus Management**:
  - **Unintended Focus Shifts**: Opening encrypted notes or wikilinks in the background now reliably preserves your current editor focus and viewport scroll position.

## 0.1.0-alpha.86 - 2026-12-21

### Improvements

- **Callout Alignment & Geometry**:
  - **Unified List Indentation**: Indented callouts—both expanded and collapsed—now align precisely with sibling bullet items and standard indentation steps, creating a cleaner visual hierarchy when embedding notes inside lists.
  - **Seamless Indent Guides**: Refined indent guide line positioning and vertical bridging across callout headers and footers to eliminate microscopic visual gaps.
  - **Text Padding Alignment**: Adjusted internal callout padding so interior titles and body text line up naturally with adjacent list content.

### Fixes

- **Callout Readability in Task Lists**:
  - **Preserved Callout Contrast**: Resolved an issue where callout blocks nested under completed task items (`- [x]`) were unintentionally dimmed alongside the task, keeping callouts fully legible and vibrant regardless of parent checkbox state.

- **Collapsed Callout Rendering**:
  - **Nested Indent Retention**: Fixed a styling conflict that could cause collapsed callout cards nested within lists to lose their left indentation and snap to the margin.

## 0.1.0-alpha.85 - 2026-12-20

### New Features

- **Collapsible Callout Cards**:
  - **Foldable Callout Blocks**: Support for collapsible Markdown callouts using `> [!type]-` (collapsed by default) and `> [!type]+` (expanded by default). Collapsed callouts collapse into compact visual cards displaying the type icon, title, and theme accent.
  - **Inline Editing in Live Preview**: Expanded callout headers and body lines can now be edited seamlessly in-place without switching modes or triggering modal edit states—prose, lists, headings, and code blocks render live inside the callout container.
  - **Themed Callout Types**: Distinct visual styling for common callout variants, including tips, warnings, danger alerts, examples, and quotes.
  - **Task State Synchronization**: Callouts nested under checklists automatically adapt their appearance, dimming slightly when the parent task is marked complete.

- **Paste as Callout**:
  - **One-Step Context Conversion**: Added the `Editor: Paste as Callout` command to the Command Palette, enabling quick conversion of clipboard text into a formatted, collapsible callout.
  - **Intelligent Nesting**: Automatically detects the current line context; pasting under a checklist item or indented list neatly indents the callout to preserve task hierarchy.
  - **VaporNote Integration**: Supports triggering callout pasting directly in active VaporNote tabs as well as main editor views.

### Improvements

- **Callout Editing & Cursor Flow**:
  - **Clean Copy & Cut**: Copying or cutting text across callout body lines now strips out markdown blockquote prefixes (`> `), keeping pasted content clean and immediately usable elsewhere.
  - **Seamless Caret Navigation**: Arrow keys (`ArrowLeft`, `ArrowRight`) and line navigation shortcuts (`Cmd+Left`, `Cmd+Backspace`) skip past hidden quote syntax so the cursor never gets trapped inside blockquote markers.
  - **Indent Guide Alignment**: Indented callouts now display vertical guide lines that visually match and align with parent list hierarchies.

- **Visual Line Navigation (Cmd+Left / Cmd+Right)**:
  - **Soft-Wrapped Boundary Detection**: `Cmd+Left` and `Cmd+Right` (and `Shift+Cmd` selection) now reliably stop at visual line boundaries on wrapped lines before jumping to the beginning or end of the physical paragraph.
  - **List & Blockquote Prefix Awareness**: Line start navigation intelligently cycles between the start of the visible text and the beginning of the line indentation.

- **Progress Planner & Task Archiving**:
  - **Callout-Aware Task Archiving**: The task archiver now recognizes task subtrees that contain blank lines and attached context callouts, ensuring entire task notes are preserved when archived.
  - **Exclusion of Quote Checkboxes**: Checkboxes positioned inside callouts or quote blocks no longer register as incomplete subtasks, allowing completed parent tasks to archive cleanly.

### Fixes

- **Spellcheck**:
  - **Hidden Text Filtering**: Spellcheck indicators now ignore text within collapsed callouts, preventing invisible misspellings from lingering in folded sections.

## 0.1.0-alpha.84 - 2026-12-20

### New Features

- **Prose Spell Checker & Custom Dictionary**:
  - **Inline Spellcheck for Markdown**: Native spellchecking is now active across Markdown notes, highlighting misspelled words with a subtle wavy red underline.
  - **Context-Aware Skipping**: The spellchecker automatically skips YAML frontmatter, inline and fenced code blocks, LaTeX math blocks, URLs, emails, tags, and internal link syntax so technical content is never falsely flagged.
  - **Distraction-Free Typing**: Words currently being typed under the caret are automatically deferred from spellchecking until you move away, preventing underlines from flickering mid-word.
  - **Spelling Suggestions Context Menu**: Right-clicking any flagged word provides dictionary suggestions, a one-click option to replace the word, and an **Add to Dictionary** option.
  - **Custom Dictionary Management**: A dedicated dictionary manager in Workspace Settings lets you search, filter, and remove previously added custom words.

- **Interactive Image Resizing in Live Preview**:
  - **Interactive Drag Handles**: Clicking an image in Live Preview displays four corner resize handles, allowing you to fluidly scale images with automatic aspect ratio preservation.
  - **Live Dimension Badge**: A floating pixel readout displays the exact width in real time as you drag.
  - **Automatic Syntax Sync**: Resizing automatically updates Markdown syntax in place, supporting both Wikilinks (e.g., `![[image.png|300]]`) and standard Markdown links (e.g., `![alt|300](url)`).
  - **Double-Click to Edit**: Double-clicking a rendered image quickly focuses the underlying Markdown source syntax for manual adjustments.

- **Clipboard Image Context Menu Pasting**:
  - **Right-Click Image Paste**: Right-clicking in an editor with an image in your clipboard now supports pasting it directly into your note, automatically saving it as a vault attachment and inserting the appropriate embed link.

### Improvements

- **List & Task Checkbox Navigation**:
  - **Smart Vertical Caret Clamping**: Pressing Up or Down arrow keys into indented bullet items, numbered lists, or task checkboxes now snaps the cursor cleanly to the start of the item's text rather than landing inside hidden indentation or syntax prefixes.
  - **Seamless Checkbox Arrow Traversal**: Left and Right arrow keys now transition smoothly across task checkboxes without jumping unexpected distances or trapping the caret.
  - **Task Checkbox Reveal**: Moving the caret directly into a checkbox prefix in Live Preview reveals the underlying Markdown syntax (`- [ ]`) for quick keyboard editing, returning to the interactive checkbox widget when you step away.
  - **Smart Enter on Indented Lists**: Pressing Enter before the first character of an indented list item now cleanly splits the line and preserves proper indentation and spacing on the newly created bullet above.

- **Sidebar Tab Drag-and-Drop Polish**:
  - **Natural Cursor States**: Sidebar tabs now display a standard pointer cursor by default and only switch to a grabbing cursor once a drag movement is deliberately initiated past a 4px threshold.
  - **Drag Cursor Lock**: While dragging a sidebar tab, the grabbing cursor remains consistently locked across the window, suppressing unintended hover flicker over neighboring tabs.

### Fixes

- **Image Alignment in Lists**:
  - Fixed an issue where images embedded inside bullet lists or task items were forced onto full-width block rows, ensuring inline images align properly with list markers and surrounding text.

- **Context Menu Selection Retention**:
  - Fixed an issue where right-clicking an editor selection could unintentionally reset the active cursor position before clipboard or edit actions were executed.

- **Hidden Indentation Traps in Indented Checkboxes**:
  - Fixed an issue where pressing arrow keys across indented task items could cause the cursor to get stuck inside hidden leading whitespace.

## 0.1.0-alpha.83 - 2026-12-20

### New Features

- **Workspace Tags Sidebar View**:
  - **Dedicated Tags Panel**: Browse, filter, and explore all tags across your entire workspace from a dedicated panel in the right sidebar.
  - **Flexible Sorting**: Sort tags alphabetically or by note frequency in ascending or descending order.
  - **Instant Tag Search**: Click any tag (or press `Enter` / `Space`) to immediately run a global search for notes containing that tag.
  - **Command Palette Integration**: Open the panel directly via the new `Workspace Tags: Open View` command.

- **Frontmatter Property Search**:
  - **Bracketed Query Syntax**: Target YAML frontmatter properties directly from the search bar using bracket syntax, such as `[status]`, `["due date"]`, or `[status:active]`.
  - **Negated Property Filters**: Exclude notes containing specific properties by prefixing queries with a minus sign (e.g., `-[draft]`).
  - **Matched Property Previews**: Frontmatter search results now highlight matching property keys and values in the search results list.

### Improvements

- **Workspace Properties View**:
  - **Streamlined Layout**: Replaced the previous multi-level tree with a clean, flat list displaying property names and their total note counts for faster browsing.
  - **One-Click Filtering**: Clicking any property key instantly opens a global search filtered by that property.
  - **Keyboard Navigation & Accessibility**: Added full keyboard navigation support with prominent focus outlines for seamless navigation.

- **Note Navigation & Line Jumping**:
  - **Flicker-Free Navigation**: Opening a note at a specific line (e.g., from search results) now masks intermediate layout shifts, preventing jarring visual jumps.
  - **Precise Viewport Positioning**: Automatically aligns target lines to an optimal viewing position near the upper-middle of the screen upon opening.

- **Live Preview Math Rendering**:
  - **Adjacent Math Support**: Seamlessly renders consecutive inline math expressions placed side-by-side (such as `$a$$b$` or adjacent binomial coefficients) without breaking syntax or misinterpreting them as display blocks.
  - **Protected Inline Code**: Ensured math-like delimiters inside inline backticks remain untouched and format strictly as code.
  - **Currency Disambiguation**: Maintained safe detection for monetary values (such as `$5 and $10`) without accidentally initiating math blocks.

- **Search Results Interface**:
  - **Cleaner Result Snippets**: Removed redundant line-number badges from individual match lines to reduce visual clutter, while keeping full click-to-line navigation intact.
  - **Updated Search Tips**: The search sidebar empty state now lists property filter syntax alongside existing path, file, and tag filters.

### Fixes

- **Sidebar Panel Visibility**:
  - **Reliable Panel Activation**: Resolved an issue where panels in the right sidebar (such as Properties or Tags) could fail to initialize or refresh their content when opening a collapsed sidebar.

- **Search Precision**:
  - **Eliminated False Body Matches**: Property searches now strictly evaluate note frontmatter, eliminating false positives caused by colons or matching words appearing in the note body.

- **Math Block Isolation**:
  - **Prevented False Multi-Line Blocks**: Fixed a parser bug where adjacent inline math delimiters could mistakenly open an unclosed multi-line display math block across subsequent paragraphs.

## 0.1.0-alpha.82 - 2026-12-19

### New Features

- **Workspace Properties View**:
  - **Workspace Metadata Explorer**: A dedicated new panel that automatically aggregates and organizes all frontmatter properties and metadata keys used across your entire workspace.
  - **Values Breakdown & Navigation**: View note counts, browse unique values, identify empty entries, and expand any value to see all associated notes with quick-open navigation (including Cmd/Ctrl+Click to open in a new tab).
  - **Filtering & Sorting**: Live-filter properties by name or value, and toggle sorting between note count and alphabetical order.
  - **Global Search Integration**: Click the inline search button next to any property or tag to instantly launch a workspace-wide search for that term.
  - **Command Palette Access**: Easily open the panel at any time using the new command *Workspace Properties: Open View*.

- **Flexible Multi-Pane Sidebars & Vertical Splitting**:
  - **2-Pane Vertical Stacking**: Drag any tab toward the bottom half of either the left or right sidebar to split it into independent top and bottom panes, letting you view multiple tools simultaneously (such as Files on top and Properties or AI Planner on the bottom).
  - **Adjustable Split Divider**: Resize vertical split panes by dragging the divider bar, or double-click the divider to immediately reset to an even 50/50 proportion.
  - **Drag-and-Drop Layout Customization**: Seamlessly reorder tabs, move panels between the left and right sidebars, or stack them into vertical splits with real-time drop indicators and ghost tab previews.
  - **"Manage Views" Menu**: A new button on each tab strip opens a popover to quickly dock, undock, or migrate panels across sidebars and split slots without manual dragging.
  - **Workspace Layout Persistence**: Custom sidebar layouts—including docked views, active tabs, and split dimensions—are automatically saved and restored per workspace.

### Improvements

- **Sidebar Responsive Layout & UI Polish**:
  - **Unified Dimensions & Scrollbars**: Standardized sidebar width constraints and introduced unified, sleek dark scrollbars with blue accent indicators across both sidebars.
  - **Adaptive Split Layouts**: Optimized the Extensions workbench, AI Planner timeline, and DAG canvases to flex and wrap gracefully when housed in smaller split-pane layouts.
  - **Helpful Empty States**: If all tabs in a sidebar pane are closed or moved, a dedicated empty state provides a one-click shortcut to re-dock views.
- **Terminology Consistency**:
  - **Workspace-First Naming**: Standardized user-facing labels, settings descriptions, and security audit copy to consistently refer to "workspaces".

### Fixes

- **Panel Performance & Focus Retention**:
  - **Scoped Panel Refreshes**: Background updates for extensions and the Progress Planner are now scoped directly to their target views, preventing unnecessary redraws of unrelated sidebar panels.
  - **Focus & Interaction Routing**: Corrected sidebar click detection so interacting with the File Tree or Properties panel preserves active focus and reliably routes note selection.
  - **Boundary-Constrained Menus**: Fixed the View Management popover positioning to stay strictly within sidebar boundaries, eliminating rendering collisions with open web views.

## 0.1.0-alpha.81 - 2026-12-19

### New Features

- **Goals Graph Focus Modes**:
  - **Focus Canvas Modes**: Easily toggle the Goals Graph between `All`, `Highlight`, and `Focus` modes via a new control bar in the top-right corner.
  - **Focused Visualization**: `Highlight` emphasizes `#focus` tasks and their goal paths with an amber and purple glow while dimming unrelated nodes; `Focus` isolates the graph to strictly display active focus tasks and their upstream goal hierarchy.
  - **Inline Completed Toggle**: Show or hide completed `#focus` tasks directly on the graph without altering your global task visibility settings.
  - **Direct Graph Deep-Linking**: Launch the Goals Graph directly into Focus mode from the AI Planner sidebar using the new expand (`↗`) button.

- **AI-Suggested Tentative Scheduling (`🤖`)**:
  - **Separate Human vs. AI Dates**: The planner now distinguishes between committed human schedule dates (`📅`) and tentative AI suggestions (`🤖 YYYY-MM-DD ⏰`).
  - **Agenda Calendar Integration**: A dedicated "AI Suggestions" filter toggle in the Agenda view allows you to toggle tentative schedule slots on and off.
  - **Distinct Visual Styling**: AI-scheduled items render with a dashed purple border and robot icon (`🤖`) in day, week, and month calendar views.
  - **Silent Notifications**: Tentative AI suggestions are excluded from system notifications and overdue badges so they never cause unwanted distraction.

- **Configurable AI Tasks Folder**:
  - **Dedicated AI Directory**: Configure a dedicated workspace folder (defaults to `(AI)`) in **Settings → Progress Planner** where the AI creates and maintains Goal and Task notes.
  - **Automatic Indexing**: Notes in the AI folder are automatically included in the planner cache and goal graphs even when strict folder scoping is enabled.

- **Unified Patch Engine for AI Planning**:
  - **Standardized Patching**: AI responses now use Mirage's unified ````patch```` format with surgical `SEARCH/REPLACE` blocks and clean whole-file replacements.
  - **Atomic Validation**: Every incoming plan is validated before disk writes occur, guaranteeing your notes remain untouched if an error or ambiguity is found.

### Improvements

- **Native Markdown Block Linking**:
  - **Wiki-Link Dependencies**: Task prerequisites now leverage standard Markdown block anchors (`^blockId`) and wiki-links (`[[#^id]]` or `[[Note#^id]]`) rather than proprietary tags.
  - **Cross-File Checkbox Linking**: Easily link tasks across different project notes or drag-and-drop to create prerequisites across files.

- **Dynamic Goal Grouping & Theming**:
  - **Goal-Grouped Checklist**: The AI Planner's Focus tab now groups tasks under their respective Goal notes with clean accent dots and clickable note headers.
  - **Decoupled Pillars**: Retired rigid, hardcoded pillars in favor of dynamic Goal notes identified by frontmatter tags (`tags: [goal]`).

- **Human Schedule & Note Protection**:
  - **Protected Schedule Markers**: Automated guards strictly block AI plans from adding, altering, or removing human `📅` dates, `⏰` times, or frontmatter scheduling fields.
  - **Accidental Deletion Safeguards**: The AI planner is restricted from deleting Markdown notes; completed or canceled goals are instead safely updated with `status: done`.
  - **Workspace Scope Boundaries**: New notes can only be created inside the designated AI tasks directory or context folder, keeping root directories clean.

- **Streamlined AI Planner Sidebar**:
  - **Simplified Navigation**: Streamlined tabs to `Focus`, `Bundle`, and `Apply`.
  - **One-Click Check-In**: A new **Copy Check-In** button copies your current `#focus` tasks and progress directly to your clipboard for quick pasting into AI conversations.
  - **Compact Info Drawer**: Collapsible drawer keeps your overview, continuity notes, and Daily Anchors easily accessible without cluttering your daily task list.

- **UI & Graph Polish**:
  - **Title Overflow Fix**: Improved text wrapping and truncation prevents longer task and goal titles from overflowing node cards on the graph.
  - **Smoother Graph Camera**: Enhanced pan, zoom, and auto-fit behaviors across both compact sidebar graphs and the main Goals Graph view.

### Fixes

- **Schedule Rescheduling Overwrites**:
  - Fixed an issue where rescheduling an item in Agenda view could overwrite or strip out coexisting human `📅` or AI `🤖` date markers.
- **Overdue Task False Positives**:
  - Tentative AI dates in the past no longer increment the overdue task counter in the Agenda header.
- **Redundant Graph Edges**:
  - Fixed a graph issue where tasks with explicit same-file links (`[[#^id]]`) at indentation 0 would erroneously inherit an extra dependency edge from the parent file itself.
- **Date Modal Input Bleed**:
  - The date assignment modal now cleanly ignores tentative AI `🤖` timestamps when parsing human date and time fields.

## 0.1.0-alpha.80 - 2026-12-19

### New Features

- **Extension Unpublishing Workflow**:
  - **One-Click Catalog Removal**: Extension authors can now unpublish their community extensions directly from both the Installed and Explore tabs in Settings.
  - **Guided Unpublish Dialog**: A confirmation modal guides you through the process, clarifying that unpublishing removes the entry from the community directory while preserving your local files, personal GitHub repositories, and existing user installations.
  - **Automated Registry Submissions**: Mirage automatically creates the appropriate branch, submits the removal pull request to the community registry, and provides a direct link to track the status on GitHub.

- **Real-Time Registry Reconciliation**:
  - **Live Submission Tracking**: An automated background reconciler monitors active extension publishing and unpublishing pull requests in real time while the settings view is open.
  - **Automatic State Transitions**: Your extension cards seamlessly transition between pending, merged, published, and unpublished states as pull requests are reviewed and merged, without requiring manual app restarts.
  - **Submission Status Alerts**: Mirage will immediately notify you if a registry submission pull request was closed without merging, keeping you informed of your extension's publication status.

### Improvements

- **Extension Publishing Integrity**:
  - **Accurate Change Detection**: Publishing is intelligently disabled when an extension is already published and has no changes, with informative tooltips indicating when new modifications are needed.
  - **Asset-Aware Modification Tracking**: The publisher now verifies companion assets (such as `styles.css`) alongside `main.js`, ensuring styling and code tweaks are properly recognized as pending updates.
  - **Ignored Documentation Changes**: Edits to documentation files like `README.md` and runtime-irrelevant fields in `manifest.json` no longer trigger false "stale code" reload warnings in the extension manager.
  - **Automatic Stale Release Cleanup**: When republishing an extension that was previously unpublished or had an interrupted release, Mirage automatically replaces stale GitHub releases and Git tags on your repository.
  - **Fork Auto-Syncing**: Mirage automatically synchronizes your fork of the community extensions repository before opening pull requests, avoiding merge conflicts.

- **Extension Manager UI Polish**:
  - **Refined Action Layout**: Extension cards now feature an organized primary and secondary action layout, preventing button wrapping and visual crowding on narrower windows.
  - **Clearer Status Badges**: Added dedicated status indicators for in-flight updates, unpublishing requests, and catalog merge status.

- **Community Catalog Synchronization**:
  - **Reliable Catalog Updates**: Catalog metadata queries now bypass intermediary caching layers, ensuring newly merged or removed extensions reflect promptly in the Explore tab.
  - **Self-Healing Catalog Sync**: If your local incremental sync stream falls behind the latest registry sequence, Mirage automatically falls back to a clean snapshot download to maintain catalog integrity.

### Fixes

- **Extension Publishing**:
  - **Resolved Fork SHA Conflicts**: Fixed an issue where updating an existing extension entry in a catalog fork could fail due to mismatched file references.
  - **Prevented False Code Modification Alerts**: Resolved an issue where saving extension metadata or description tweaks falsely marked the extension's runtime code as modified.
- **Catalog Synchronization**:
  - **Fixed Catalog Lags**: Resolved an issue where out-of-order delta updates could cause the local catalog view to display outdated extension listings.

## 0.1.0-alpha.79 - 2026-12-18

### New Features

- **Background Tabs**:
  - **Cmd/Ctrl+Click on Wikilinks**: You can now Cmd+Click (macOS), Ctrl+Click (Windows/Linux), or middle-click any internal `[[wikilink]]`—including links inside tables—to open notes, PDFs, and images in a background tab without losing your place or focus in the active note.
  - **Background Web Links**: Links clicked with Cmd/Ctrl or middle-click in web viewer tabs or VaporNote now correctly respect the background-tab action, allowing articles and documentation to load silently in adjacent tabs.
  - **Informative Tooltips**: Hovering over internal wikilinks now displays updated shortcut hints indicating that Cmd/Ctrl+Click opens the target in the background.

### Improvements

- **Workspace Terminology**:
  - **Unified "Workspace" Experience**: References across the app to legacy naming have been updated to "Workspace" across the Welcome Screen, Settings modal, File Tree, Search Sidebar, and Command Palette (e.g., "Open Existing Workspace", "Switch Workspace", and "Workspace Root").
  - **Refined Settings & Prompts**: Settings sections, file operation prompts, and dialogs now consistently reflect workspace-level settings and folder paths.
- **Window Presentation & Startup**:
  - **Flicker-Free Application Launch**: The main window now renders smoothly behind the scenes before presenting on screen, eliminating white flashes and layout jumps upon launch.
  - **Reliable Fullscreen & Maximize Restoration**: Improved startup logic properly honors your previous window state, ensuring fullscreen and maximized configurations restore seamlessly without dropped window-server states on macOS.

### Fixes

- **Fullscreen & Display Transitions**:
  - **Modal & Web View Alignment**: Entering or exiting fullscreen mode now automatically recalibrates and repositions modal overlays and embedded browser/PDF views, preventing misaligned split panes and clipped contents.
- **Workspace Layout & Tab Saving**:
  - **Layout State Persistence**: Fixed a state-handling bug during layout saves to guarantee that complex split panes, custom spaces, and tab arrangements save and restore reliably across app restarts.
- **VaporNote Focus Management**:
  - **Non-Intrusive Background Tabs**: Opening links or documents in the background within VaporNote will no longer unexpectedly unminimize, restore, or pull window focus away from your active work.

## 0.1.0-alpha.78 - 2026-12-17

### New Features

- **Web Viewer Context Menu**:
  - **Native Right-Click Menu**: Integrated browser tabs and VaporNote web views now feature a dedicated right-click context menu, bringing standard browsing conveniences directly into your research workflow.
  - **Text Selection & Clipboard Controls**: Easily copy highlighted text or access Cut, Copy, Paste, and Select All controls inside editable web fields with standard keyboard shortcuts.
  - **Link Actions**: Right-click links to quickly copy the destination address or open URLs directly into a new tab without losing your place.
  - **Page Navigation & Inspect Element**: Quickly navigate backward, forward, or reload pages, and inspect web page elements at precise cursor coordinates via built-in developer tools.

## 0.1.0-alpha.77 - 2026-12-16

### New Features

- **Tab Bar Scrolling & Custom Scrollbar**:
  - **Draggable Tab Bar Scrollbar**: When tabs overflow the workspace leaf, a sleek custom scrollbar thumb now appears along the tab bar, letting you drag and glide across all open tabs without bulky native scrollbars.
  - **Intuitive Wheel Navigation**: Scrolling vertically with your mouse wheel or trackpad over the tab bar now translates into smooth horizontal scrolling.

- **Web Viewer & VaporNote Loading States**:
  - **Live Page Reload Indicator**: The reload button in both the main workspace Web Viewer and VaporNote now spins continuously while a page is loading, providing clear visual status for active network requests.
  - **Instant Trigger Feedback**: Triggering a reload via click or keyboard shortcut immediately pulses the reload icon, giving instant tactile feedback that your refresh was received.

### Improvements

- **Editor & Multi-Tab Performance**:
  - **Background Tab Optimization**: Hidden tabs now pause expensive Live Preview decoration rendering and viewport recalculations until you switch back to them, drastically reducing CPU usage when keeping multiple tabs or split panes open.
  - **Fast Incremental Document Parsing**: Text updates in lengthy notes now use smart structural caching, updating table, math block, and code fence ranges on the fly without repeatedly scanning the entire document on every keystroke.
  - **Non-Blocking Indexing & Debounced Word Count**: Note metadata caching and word-count stats are now decoupled from immediate typing, preventing micro-stutters during rapid note taking in large files.

- **Workspace Polish & Tactile Feedback**:
  - **Tactile Button Micro-Interactions**: Navigation and toolbar buttons across the main workspace and VaporNote now feature subtle press animations for a more responsive, tactile desktop feel.

### Fixes

- **Tab State Synchronization**:
  - **Decoration Refresh on Tab Activation**: Fixed an issue where documents modified in the background could occasionally display stale or unrendered Live Preview decorations when switching back into the tab.

## 0.1.0-alpha.76 - 2026-12-16

### New Features

- **Adaptive File Path Breadcrumbs**:
  - **Full Relative Path Visibility**: Editor headers across both the main workspace and VaporNote now display full relative folder paths rather than just the file name, with Markdown extensions cleanly omitted for a streamlined look.
  - **Dynamic Folder Collapsing**: Long folder hierarchies automatically and gracefully collapse from the root down (e.g., `…/Folder/Note`) based on available pane width, keeping the active note name visible while subtly distinguishing directory paths.

### Improvements

- **Live Preview Markdown Tables**:
  - **Fitted Table Sizing**: Rendered tables now wrap naturally to fit their content with standardized cell widths rather than stretching across the entire width of the note. Empty cells also maintain consistent row heights.
  - **Header Row Reordering**: Drag-and-drop row reorganization now includes the header row, allowing you to freely promote or swap headers and rows with visual placement guides.
  - **Streamlined Interface**: Removed floating edge handle buttons in favor of direct, clutter-free column and row drag zones.
- **Code Block Navigation & Editing**:
  - **Fluid Vertical Caret Movement**: Arrowing up or down through fenced code blocks now flows smoothly across code lines and fence boundaries without unexpectedly jumping out of the block.
  - **macOS Line-End Shortcuts**: `Cmd-ArrowRight` and `Cmd-Shift-ArrowRight` within code blocks now reliably jump or select to the end of the active code line rather than leaping to the end of the code fence.
- **VaporNote Experience**:
  - **Tab Strip Scrolling & Mouse Wheel**: VaporNote tabs now feature a sleek, styled horizontal scrollbar and support mouse-wheel horizontal scrolling when tabs overflow.
  - **Scrollbar & Edge Separation**: Tuned window resize borders and elevated scrollbar layering so the editor's vertical scrollbar is effortless to click and drag without interference from resize handles.
- **Workspace UI Polish**:
  - **Accent Scrollbars**: Horizontal tab bar scrollbars now adopt accent-colored indicators matching the workspace theme.

### Fixes

- **Table Boundary Editing**:
  - **Safe Caret & Typing Boundaries**: Typing directly at the top or bottom of a rendered table now inserts text onto a new line, preventing accidental corruption of table rows or Markdown syntax.
  - **Accidental Row Merging**: Pressing `Backspace` at the beginning of a line immediately below a table will no longer pull text into the table's pipe syntax.
  - **Edge Click Targeting**: Clicking near the top or bottom boundaries of a table cleanly targets adjacent blank lines above or below the table.
- **macOS Line Deletion (`Cmd-Backspace`)**:
  - **Context-Aware Line Clearing**: Using `Cmd-Backspace` within code blocks deletes to the start of the current code line while respecting nested list indentation, wrapped prose, and YAML frontmatter boundaries.

## 0.1.0-alpha.75 - 2026-12-15

### New Features

- **Interactive Table Reordering**:
  - **Drag-and-Drop Columns and Rows**: Hover near the top or left edges of any Markdown table in Live Preview to reveal intuitive drag handles for reordering columns and rows.
  - **Visual Drop Guides**: A blue indicator guide displays precisely where the moved column or row will land before releasing.
  - **Edit State Preservation**: Reordering updates table data in place while preserving your active cell selection and caret position without losing edits.

- **Insert Table Command**:
  - **Quick Table Insertion**: Insert a structured 2×2 Markdown table anywhere in your document using the **Insert table** command from the Command Palette.
  - **Context-Aware Placement**: Automatically formats spacing around existing paragraphs and prevents accidentally splitting existing tables or corrupting frontmatter.
  - **Instant Cell Editing**: In Live Preview, inserting a table automatically places your cursor into the first header cell so you can start typing immediately.

- **Add File Property Command**:
  - **Streamlined Metadata Creation**: Quickly add YAML frontmatter to your notes using the new **Add file property** command.
  - **Mode-Aware Experience**: Automatically opens and focuses the interactive property card form in Live Preview, or places the cursor cleanly between YAML fences when working in Source mode.

- **Close Other Tabs Command**:
  - **Clean Up Active Panes**: Run **Close Other Tabs** from the Command Palette to close every inactive tab in your current pane while keeping your active tab open and undisturbed.
  - **Undo & Reopen Support**: Closed tabs (including web views with complete browsing histories) are recorded into tab history, allowing you to easily reopen them later.
  - **VaporNote Support**: Works seamlessly across both main workspace panes and VaporNote windows.

### Improvements

- **Blockquote Live Preview & Styling**:
  - **Refined Blockquote Visuals**: Blockquotes now display smooth accent border rails, rounded block corners, subtle background highlights, and clear visual guides for deeply nested quotes.
  - **Dimmed Syntax Markers**: The `>` Markdown prefix fades out when navigating away from the line to provide a clean reading experience, reappearing instantly when your cursor returns.
  - **Smart Enter Continuation**: Pressing Enter inside a blockquote automatically continues the quote at the current depth. Pressing Enter on an empty quote line steps out of nested levels or exits cleanly.
  - **Embedded Lists & Tasks**: Full support for bullet lists, numbered sequences, and interactive task checkboxes inside blockquotes, with automatic continuation and indentation tracking.

- **Editor Focus Handling**:
  - **Inline Input Retention**: Re-focusing the editor window now respects active inline inputs inside property forms and table cells rather than resetting focus to the underlying document body.

### Fixes

- **Focus Retention on Tab Teardown**:
  - **Prevented Window Glitches**: Fixed an issue where closing or destroying background web or PDF tabs could unintentionally pull focus away from your active editor.

## 0.1.0-alpha.74 - 2026-12-13

### New Features

- **Extension Workbench**:
  - **Searchable Extension Picker**: Replaced the native dropdown menu with a rich, two-line searchable popover to easily manage and switch between local extensions.
  - **Live Search & Match Highlighting**: Type to instantly filter extensions by display name or extension ID, complete with highlighted keyword matches and result counters.
  - **Recent Extensions & Full Keyboard Support**: Quickly access your four most recently used extensions at the top of the list, or navigate seamlessly using the keyboard (`↑`/`↓` to move, `Enter` to select, and `Esc` to dismiss).

### Improvements

- **Extension Security Auditor**:
  - **Full-Source Analysis**: Dramatically increased the code audit limit to 450,000 characters, allowing thorough security reviews of complex, multi-file extensions without premature truncation.
  - **Nuanced Permission Tiers**: Upgraded risk categorization to clearly differentiate legitimate, user-triggered actions (like confirmed file exports or terminal commands) as "Elevated Permissions" rather than falsely flagging them as malicious.
  - **Clearer Security Reports**: Redesigned the audit dialog with a wider layout, custom scrollbars, and dedicated breakdowns for vault access, host filesystem scope, process spawning, and observed capabilities.

- **Extension Media & Asset Capabilities**:
  - **Expanded Content Support**: Broadened security policies across both the main editor and VaporNote to allow extensions to utilize local audio, video, custom fonts, frames, and background web workers while maintaining strict script protections.

### Fixes

- **Google AI Studio Workflow**:
  - **Dedicated Workspace Tabs**: Resolved an issue where clicking "Bundle & Open Google AI Studio" would refocus an existing open tab, ensuring each bundle now opens in a fresh webview tab for parallel AI chat sessions.

## 0.1.0-alpha.73 - 2026-12-13

### Improvements

- **Extension Overlays & Modals**:
  - **Inline Lifecycle Listeners**: Overlay views now accept `onMessage` and `onClose` callbacks directly in their configuration options, allowing extension UIs and custom popups to capture user interactions from the very first frame.

### Fixes

- **Extension Reliability & UI State**:
  - **Early Event Buffering**: Fixed a startup timing issue where rapid messages or dismiss actions emitted during an overlay's initial load could be dropped before event handlers were registered. Early messages and close triggers are now safely buffered and replayed.
  - **Resource & Memory Cleanup**: Ensured buffered message queues and listeners are cleaned up immediately if an overlay view is dismissed early or fails to initialize, preventing background leaks.

## 0.1.0-alpha.72 - 2026-12-12

### New Features

- **Bullet Lists in Table Cells**:
  - **Native List Support**: You can now create bulleted lists directly inside table cells using `-`, `*`, or `+` separated by `<br>` tags, making it easy to build structured, scannable tables.
  - **Multi-Level Indentation**: Nested bullet points are now supported within cells, allowing you to organize hierarchical information and sub-items cleanly.
  - **Rich Inline Formatting**: Table list items seamlessly support full inline Markdown formatting, including bold, italics, tags, wikilinks, and external links.

### Improvements

- **Live Preview Backslash Escaping**:
  - **Subtle Syntax Hiding**: Backslashes used to escape standard Markdown characters (such as `\+`, `\*`, and `\-`) are now hidden during reading for a cleaner, publication-ready preview.
  - **Cursor-Aware Reveal**: Moving the cursor directly adjacent to an escaped character immediately reveals the backslash for precise and effortless editing.

### Fixes

- **Table Cell Formatting**:
  - **Literal Escape Handling**: Escaped bullet characters (like `\-`, `\+`, or `\*`) inside table cells now render as literal plain text rather than accidentally generating bullet lists.
  - **Escapes Within Inline Styles**: Fixed an issue where escaped formatting characters inside bold, italic, or strikethrough text could prematurely close or break the surrounding style.
  - **Protected Delimiters**: Prevented `<br>` line break splitting inside inline code snippets and math blocks within table cells.

## 0.1.0-alpha.71 - 2026-12-11

### New Features

- **System Terminal Capability Badges**:
  - **Clearer Extension Transparency**: Extensions that use system terminal commands or VM scripts now display an amber **`Uses System Terminal`** badge on both **Explore Catalog** and **Installed** extension cards.
  - **Automatic Disclosure on Publish**: When publishing a local extension to the community registry, Mirage Editor automatically detects system terminal or VM usage and includes the disclosure so advanced integrations (like CLI or Git tools) remain supported while keeping users informed.

### Improvements

- **Account & Credential Security**:
  - **OS Keychain Encryption for GitHub Auth**: GitHub OAuth tokens used for extension publishing are now encrypted via your operating system's credential storage and kept outside your vault folder. Any legacy tokens previously stored in vault configuration files are automatically migrated and removed.
  - **Author Namespace Protection**: Publishing now binds your GitHub account's immutable numeric user ID to your extension namespace, protecting published community extensions from username-reuse takeovers.

- **Extension Installation, Overlays & Registry Safeguards**:
  - **Pre-Download Safety & Size Limits**: Remote extension installations now validate extension IDs and check the security blocklist before downloading any files, verify `manifest.json` identity fields, and enforce 5 MB per-file and 15 MB total package size caps.
  - **Clean Updates**: Updating a community extension now removes outdated files from previous versions while preserving your saved extension settings (`data.json`).
  - **Overlay Isolation**: Local extension overlays are confined to files inside your active vault and block unauthorized popups or external navigation away from the overlay.
  - **Stronger Community Registry Screening**: Automated registry checks now block unsafe dynamic code evaluation patterns, remote `<script src>` tags in HTML assets, disallowed file types, version downgrades, and non-trivial code clones, while preserving support for rich metadata characters (such as `<mark>`).

- **AI Security Audit & Settings Hardening**:
  - **Expanded Audit Coverage**: The pre-install Gemini Security Audit now inspects extension HTML files alongside JavaScript files, includes a clear notice when large codebases are truncated in the preview, and clarifies its role as an informational heuristic summary.
  - **Content Security Policy & UI Escaping**: Added Content Security Policy (CSP) protections across the main workspace, modal windows, and VaporNote, alongside full HTML escaping and URL sanitization for extension cards, settings controls, GitHub profiles, and audit reports.

### Fixes

- **Extension Settings & Lifecycle**:
  - **Stale GitHub Auth State**: Fixed an issue where the Extensions settings view could continue showing a connected GitHub profile if the underlying token was no longer available.
  - **Clean Extension Reloading on Install**: Ensured any previously loaded instance of an extension at the target folder is properly unloaded before writing updated files.
  - **Slider & Numeric Setting Validation**: Improved handling of community extension slider values so non-numeric or missing values cleanly fall back to the setting's minimum value.
- **CSP-Safe Logo Fallbacks**:
  - **App & Welcome Screen Icons**: Replaced inline image error attributes with standard DOM event listeners so fallback SVG icons display reliably under strict Content Security Policy rules if the logo fails to load.

## 0.1.0-alpha.70 - 2026-12-10

### New Features

- **In-Card Extension Settings**:
  - **Quick-Access Settings Gear**: Installed extension cards now feature a dedicated settings gear button, allowing you to jump straight into configuring an extension without searching through menus.
  - **Contextual Gear States**: The settings button intelligently indicates status at a glance—active when customizable settings are available, dimmed with descriptive tooltips when an extension exposes no settings, or disabled when the extension is turned off.
  - **Seamless Navigation**: An integrated "Back to Installed" bar lets you exit extension configuration views effortlessly while preserving your previous scroll position in your installed list.

### Improvements

- **Dedicated Code File Styling & Alignment**:
  - **Full-Width Code Layout**: Viewing and editing raw code files (`.js`, `.ts`, `.json`, `.css`, etc.) now uses an optimized code-mode layout, removing document-style centered reading margins and excessive vertical padding.
  - **Crisp Monospace Typography & Gutters**: Code files now feature consistent monospace font scaling, refined 1.5 line height, and right-aligned line numbers that cleanly match the editor text.
  - **VaporNote Code Isolation**: Source files opened in VaporNote mode now maintain full-width code formatting rather than inheriting standard note padding.

- **Extension Security & Integrity**:
  - **Multi-File Checksum Verification**: Every asset belonging to a remote extension is now strictly validated against catalog-verified SHA-256 hashes prior to installation to ensure code integrity.
  - **Repository Path Guarding**: Added strict verification for extension repository slugs to prevent malicious path traversal and ensure assets originate only from verified release builds.

- **Decluttered Settings & Explore Catalog**:
  - **Cleaner Settings Sidebar**: Removed the nested, overflowing extensions tree from the Settings modal navigation, keeping the sidebar streamlined and focused on core categories.
  - **Refined Marketplace Discovery**: Simplified the Explore catalog to focus on verified releases, clean alphabetical browsing, and recent updates.

### Fixes

- **Tab Switching Layout Sync**:
  - **Instant Layout Re-measurement**: Resolved an issue where switching back to background tabs could leave CodeMirror line numbers, scrollbars, or gutter measurements slightly displaced until interacted with.

## 0.1.0-alpha.69 - 2026-12-10

### Improvements

- **Extension Customization & AI Patching**:
  - **Resilient Multi-Tier Code Matching**: Automated extension edits now smoothly tolerate minor variations in indentation, whitespace, and backslash escaping (such as in regexes and template strings), drastically reducing failed patch applications.
  - **Intelligent Drift Recovery**: Larger code modifications now use smart fuzzy alignment, allowing updates to apply reliably even if minor line drifts occur between the proposed edit and your file.
  - **Detailed Divergence Diagnostics**: If an extension modification cannot be safely applied, Mirage now explains exactly which line diverged from the expected content, making it easier to diagnose and adjust edits.
  - **Standardized Conflict Syntax**: Adopted standard conflict-marker syntax (`<<<<<<< SEARCH` / `=======` / `>>>>>>> REPLACE`) for more predictable, robust patch generation.

### Fixes

- **Extension Modification**:
  - **File Creation Validation**: Prevented search-and-replace operations from attempting to modify non-existent files, ensuring new files are cleanly created from scratch.
  - **Ambiguous Match Safeguards**: Enhanced safety checks to immediately detect and reject edits that match multiple locations in a file, preventing accidental changes to the wrong code blocks.

## 0.1.0-alpha.68 - 2026-12-09

### New Features

- **VaporNote Interactive New Tab & Search**:
  - **Embedded Search Dashboard**: Replaced the static "No Open Tabs" placeholder in VaporNote with an interactive search view matching the main workspace experience.
  - **Notes & Web Search Modes**: Instantly search vault notes or query the web using your configured search engine, with seamless `Tab`-key switching between modes.
  - **Quick Note Creation**: Typing a note title that doesn't yet exist and pressing Enter automatically creates and opens the new markdown note in your vault.
  - **Dedicated New Tab Button & Shortcut**: Added an inline `+` button to the VaporNote tab bar alongside standard `Cmd+T` / `Ctrl+T` hotkey support for opening new tabs.

- **Workspace Navigation History**:
  - **Back Navigation to New Tab**: Opening a note, web page, or PDF from a blank or New Tab search view now preserves the search view in your tab history, letting you navigate backward to return to your search.

### Improvements

- **Tab Bar Layout**:
  - **Adjacent New Tab Button**: Updated the workspace tab bar sizing so the `+` button rests directly next to your last open tab for a tighter, browser-native feel, while keeping the sidebar toggle neatly pinned to the edge.

- **Editor & Live Preview**:
  - **List Item Token Wrapping**: Long unbreakable words, hashes, and URLs positioned directly after bullet markers, numbered lists, or task checkboxes now wrap cleanly without overflowing line boundaries or breaking editor alignment.

### Fixes

- **VaporNote Shortcut Handling**:
  - **Focused Window Tab Creation**: Pressing `Cmd+T` or `Ctrl+T` while VaporNote is active now reliably opens a new tab inside VaporNote rather than inadvertently spawning a tab in the background main workspace.

## 0.1.0-alpha.67 - 2026-12-09

### New Features

- **Window State & Position Persistence**:
  - **Remember Window Size and Coordinates**: Mirage Editor now remembers your exact window dimensions, screen position, maximized state, and full-screen preferences between app launches and restarts.
  - **Multi-Monitor Safe Restoration**: Saved window coordinates are automatically validated against connected displays, preventing windows from opening off-screen when disconnecting external monitors.

- **VaporNote Task Scheduling**:
  - **Assign Date & Time Support**: You can now run the date and time assignment workflow directly from within VaporNote notes.
  - **Seamless Quick-Entry Modal**: Triggering the command from VaporNote launches a focused, lightweight modal to configure task dates, start/end times, and recurrence rules, updating your active task line in-place without losing editor state.

### Improvements

- **Home & New Tab View**:
  - **Streamlined Tools Grid**: Cleaned up the Home view by removing legacy pinned shortcut slots and section headers, providing a cleaner, more focused layout centered on your core productivity tools.
  - **Context-Aware Calendar Launch**: Left-clicking the Calendar tile now seamlessly swaps the active New Tab with your Agenda calendar view.
  - **Background Tab Opening**: Holding `Cmd` / `Ctrl` or middle-clicking the Calendar tile opens your Agenda in an adjacent background tab without interrupting your current workspace.

- **Date & Time Picker**:
  - **Dark Mode Styling**: Refined the appearance and hover states of native calendar and clock picker icons for better visibility across dark themes.
  - **Instant Modal Launch**: Date and time controls are now prewarmed in the background to ensure zero lag when opening the scheduling dialog.
  - **Automatic Focus Restoration**: VaporNote and main workspace editors now automatically regain cursor focus when dismissing or applying scheduling changes.

### Fixes

- **Navigation & Workflow**:
  - **Calendar Shortcut Reliability**: Fixed an issue where the Calendar tile could unintentionally trigger workspace switching instead of launching the Progress Planner Agenda.
  - **Modal Surface Glitches**: Fixed an issue where the standalone scheduling modal could prematurely dismiss when transitioning focus between VaporNote and workspace windows.
  - **Relaunch State Retention**: Resolved a bug where window sizing and maximized states were lost after restarting or relaunching the application.

## 0.1.0-alpha.66 - 2026-12-09

### New Features

- **Progress Planner Dashboard**:
  - **Delete Saved Goal Containers**: Easily remove existing goal filter containers directly from the saved containers dropdown in the dashboard settings panel.
  - **Native Modal Dialogs**: Replacing raw system popups, saving goal containers now uses Mirage's native modal prompt for a unified look and feel.

### Improvements

- **PDF Viewer & Anchors**:
  - **Fluid Pinch-to-Zoom**: Pinch gestures on trackpads are now coalesced into single animation frame updates, eliminating stutter and delivering smooth, responsive zooming.
  - **Memory & GPU Optimizations**: Reduced peak canvas memory usage by limiting cached page canvases, purging offscreen text and annotation layers, and introducing CSS layout containment on pages.
  - **Retina Display Scaling**: High-DPI canvas rendering is intelligently capped at 2x pixel density to avoid excessive memory consumption on ultra-high-resolution displays.
  - **Faster Anchor Indexing**: Finding PDF references now relies directly on resolved backlinks, loading only notes that link to the current PDF instead of scanning unrelated vault documents.
  - **Drawer Alias Search**: The PDF drawer filter now searches note aliases alongside titles, snippets, and page numbers.
  - **Custom Themed Scrollbars**: The PDF reading container now features native-styled, theme-adaptive scrollbars.

- **System Performance & Power Efficiency**:
  - **Background Throttling**: Background views, PDF stages, modals, and previews now throttle background JavaScript execution when unfocused, conserving laptop battery life and system CPU.
  - **Flicker-Free Tab Switching**: Tab activation now updates bounds without repeatedly re-stacking views, eliminating micro-flashes when switching between web and PDF views.
  - **Deduplicated File Watcher Bursts**: Rapid-fire document saves and cache updates are batched together, preventing redundant task recalculations while actively typing.
  - **Gated VaporNote Syncing**: Progress Planner updates now check if VaporNote is open before transmitting sync payloads, saving background processing time.

### Fixes

- **Progress Planner & Sidebar**:
  - **Sidebar Resource Leaks**: Properly cleans up AI planner DAG graphs and panel listeners when closing or switching tabs in the right sidebar.
  - **Agenda Popover Cleanup**: Fixed an issue where dismissing the agenda filter dropdown left orphan event listeners on the window.
  - **Active Task Unregistration**: Resolved an issue where closing or switching active tasks could retain lingering vault file change listeners.
  - **AI Task Parsing**: Fixed a bug where suggested tasks were occasionally omitted when parsing planner responses with unclosed content blocks.
  - **Audio Hardware Release**: Reminder chime audio contexts are now cleanly terminated as soon as playback finishes, avoiding hanging audio resources.

- **Window & Overlay Management**:
  - **Modal & Toast Stacking**: Corrected visibility tracking so hidden notification and modal stages do not unexpectedly layer over active workspace views.
  - **PDF Bridge Lifecycle**: Cleaned up internal IPC listeners when switching vaults to prevent duplicate PDF events from stacking up.

## 0.1.0-alpha.65 - 2026-12-09

### New Features

- **Code Block Auto-Closing**:
  - **Automatic Triple Backticks**: Typing the third backtick (`` ` ``) on an empty or indented line now automatically creates the closing code fence on the line below and places your cursor ready for typing a language tag.
  - **List-Aware Indentation**: Auto-closing preserves leading indentation inside lists and task items, keeping nested code blocks properly aligned.
  - **Context-Sensitive Triggers**: Auto-closing intelligently disables itself inside existing code blocks or YAML frontmatter to prevent unwanted extra syntax while editing.

- **Multi-Line Math Block Support**:
  - **Full Multi-Line KaTeX Rendering**: Block equations wrapped in `$$` across multiple lines (including complex environments like `\begin{aligned}...\end{aligned}`) now render directly in Live Preview mode.
  - **Inline Math Syntax Highlighting**: When your cursor is placed inside math formulas or when text selections overlap math segments, the raw LaTeX syntax reveals with dedicated color-coded styling for delimiters, commands, variables, numbers, and operators.

### Improvements

- **Editor Scroll & Breathing Room**:
  - **Dynamic Bottom Padding**: The editor scroller now dynamically provisions bottom padding (scaling up to 50% of the viewport height), allowing you to comfortably scroll the last lines of a note to eye level.
  - **Compact Pane Compatibility**: Bottom padding smoothly adapts across split views and VaporNote quick-capture windows.

- **Heading Spacing & Layout Consistency**:
  - **Refined Heading Margins**: Heading heights and vertical padding have been tuned for tighter, more proportional spacing between sections.
  - **Smooth Heading Navigation**: Jumping to headings via the Quick Switcher or outline maintains exact alignment without jumping or layout recalculation jitter.

- **Nested Code Block Handling**:
  - **List & Checkbox Code Blocks**: Code fences nested under task items, bullet points, and numbered lists now reliably retain their indentation guides, fold targets, and language badges.
  - **Nested Fence Depth Tracking**: Quick Switcher heading extraction and Live Preview syntax parsers now accurately track nested and differently indented code fences without confusing inner blocks with closing tags.

### Fixes

- **Scroll-Into-View for Replaced Blocks**:
  - **Bottom Table & Math Visibility**: Fixed an issue where navigating or jumping to the end of a document containing a rendered table or multi-line math block failed to scroll the bottom of the widget into view.
  - **Native Scroll Anchoring Jitter**: Disabled aggressive browser scroll-anchoring behavior that could cause unexpected editor jumpiness during fast scrolling or typing.

- **Currency vs. Inline Math Disambiguation**:
  - **False Math Parsing**: Fixed a bug where regular currency expressions containing multiple dollar signs (e.g., `$5 and $10`) were mistakenly parsed and collapsed as inline math expressions.

## 0.1.0-alpha.64 - 2026-12-08

### New Features

- **Progress Planner in VaporNote**:
  - **Embedded Planner Tabs**: You can now open the Goals Graph, Task Board & List, and Agenda views directly inside your floating VaporNote window alongside notes, PDFs, images, and web pages.
  - **Context-Aware Shortcuts**: Pressing `Cmd+Shift+G` (Goals Graph), `Cmd+Shift+L` (Task Board & List), or `Cmd+Shift+A` (Agenda) while focused on VaporNote will now open the view inside VaporNote rather than pulling you away to the main application window.
  - **Live Two-Way Sync**: Check off tasks, adjust priority impacts, edit markdown content, or run iCloud calendar syncs directly from VaporNote tabs, with all changes instantly reflected across your vault and main workspace.

### Improvements

- **Agenda Calendar View**:
  - **Smart Multi-Line Text Clamping**: Week calendar cards now dynamically calculate the exact number of full lines that fit their scheduled duration, cleanly truncating text with an ellipsis rather than cutting off letters mid-line at the card border.
  - **Refined Event Card Headers**: Multi-line events now feature a tidy, dedicated top header displaying the time range and calendar indicators, allowing event titles to wrap comfortably underneath.
  - **Detailed Event Tooltips**: Hovering over any week calendar card now shows an expanded tooltip including calendar origin, full time range, title, and location details.

- **VaporNote Workflow**:
  - **Scroll Position Memory**: Switching back and forth between custom tabs in VaporNote now preserves your exact scroll position across calendar grids, task boards, and goal trees.
  - **Adaptive Compact Layouts**: Planner sidebars, headers, and navigation bars now dynamically wrap and scale down to fit comfortably within compact or floating window dimensions.
  - **Distinct Tab Icons & Navigation**: Custom planner tabs feature dedicated icons and fully integrate with tab history, recent tab restores, and vault switching.

### Fixes

- **Agenda View**:
  - **Text Truncation Glitches**: Fixed visual issues where multi-line event titles in the week view could get cut in half horizontally along the bottom border of the event box.

- **VaporNote**:
  - **Custom Tab Lifecycle**: Fixed an issue where closing custom planner tabs or switching vaults could leave background view instances active in memory.
  - **Vault File Tracking**: Resolved a bug where deleting or renaming notes in the vault could inadvertently close or affect non-file custom tabs.

## 0.1.0-alpha.63 - 2026-12-07

### New Features

- **VaporNote Workflow Expansion**:
  - **Heading Quick Switcher in VaporNote**: You can now open the heading switcher directly while working in VaporNote to quickly filter and jump between sections of your active note.
  - **Task Archiving in VaporNote**: The Task Archiver now detects and operates on the active VaporNote window, archiving completed tasks directly from your live buffer while preserving your scroll position and tab state.

### Improvements

- **Quick Switcher & Heading Navigation**:
  - **Natural Reading Alignment**: Jumping to a heading now positions the target line at the top quarter (25%) of the viewport rather than centering it, ensuring more of the section's content remains visible immediately.
  - **Accurate Heading Detection**: Heading extraction now intelligently ignores commented lines inside YAML frontmatter as well as markdown code blocks (` ``` ` and `~~~`).
  - **Smart Cursor Hover Suppression**: Typing or navigating search results using the keyboard will no longer have the active selection hijacked by a resting mouse cursor. Mouse hover styles only engage upon genuine pointer movement.
  - **Visual & Interface Polish**: Refined modal styling separates subtle mouse hovers from focused selections, and removed redundant header icons in the heading switcher for a cleaner layout.

### Fixes

- **Live Preview Editor**:
  - **Graceful Empty Wikilink Handling**: Typing incomplete or empty wikilinks (such as `[[]]` or `[[|]]`) no longer collapses them into broken replacement widgets. Brackets remain visible and subtly dimmed until a valid note target or alias is entered.

## 0.1.0-alpha.62 - 2026-12-07

### New Features

- **Wikilink Autocomplete**:
  - **Inline Note Suggestions**: Typing `[[` inside the editor now triggers a floating suggestion menu showing matching notes, attachments, and aliases as you type.
  - **Heading & Section Deep Linking**: Typing `#` within a wikilink (such as `[[Note Name#` or `[[#`) instantly lists headings within that file, making section-level links fast and effortless.
  - **Fluid Keyboard & Mouse Navigation**: Quickly navigate suggestions using `Arrow Up` and `Arrow Down`, press `Enter` or `Tab` to insert, or press `Escape` to dismiss. Hovering and clicking suggestions with your mouse is fully supported.
  - **Smart Duplicate Disambiguation**: When multiple files share the same name across different folders, suggestions automatically expand to show their relative folder paths to prevent broken links.
  - **Rich Visual Details**: The popover displays search match highlighting, non-markdown filetype badges, parent folder paths, and note alias previews.

### Improvements

- **Bracket Auto-Closing & Editing**:
  - **Automatic Bracket Pairing**: Typing `[` now automatically creates the closing `]`, and typing an additional `[` expands it into `[[]]`.
  - **Seamless Overtyping**: Typing `]` while positioned directly before a closing bracket overtypes it cleanly instead of inserting duplicates.
  - **Paired Bracket Deletion**: Pressing `Backspace` between empty brackets (such as `[]` or `[[]]`) now removes the paired opening and closing brackets together.
  - **Code Block Isolation**: Wikilink suggestions and bracket automations are automatically disabled inside inline code spans and fenced code blocks.

- **Quick Switcher & Recency Ranking**:
  - **Recency-First Search Results**: Quick Switcher and link completion algorithms now strongly prioritize files you have recently opened or modified, surfacing active notes ahead of older files that happen to have shorter titles.
  - **Unified Cross-Window Recency**: Opening documents from anywhere in the app—including VaporNote windows and the Home dashboard—now instantly updates your recent file history.
  - **Prefixed Title Matching**: Improved query matching automatically accounts for common organizational prefixes (such as `(T) Daily`), allowing you to find files faster by their core keywords.

### Fixes

- **Editor**:
  - **Line Jump After Lists**: Fixed an issue where pressing `Enter` on a plain text line following a bullet list would jump an extra line downward instead of creating a single newline. Indentation is now accurately preserved without unwanted extra blank lines.

- **VaporNote**:
  - **Wikilink Resolution**: Resolved an issue where opening structured wikilinks or links containing custom anchors could fail to launch the target file or preview.

## 0.1.0-alpha.61 - 2026-12-07

### New Features

- **Editor Context Menu**:
  - **Right-Click Text Editing**: You can now right-click anywhere in the Markdown editor to access standard editing commands, including Cut, Copy, Paste, and Select All.
  - **Clipboard Image Pasting**: Pasting an image via the context menu automatically saves the screenshot directly to your vault's attachment folder and inserts the corresponding Markdown embed link (`![[...]`).
  - **Widget & Input Support**: Context menus seamlessly adapt when right-clicking inside properties cards, table widgets, and nested form inputs while preserving your current selection and cursor position.

- **VaporNote Image Context Menu**:
  - **Copy Image to Clipboard**: Right-clicking an image tab in VaporNote now offers a convenient option to copy the image directly to your system clipboard.

### Improvements

- **System Clipboard Integration**:
  - **Native Format Preservation**: Copying images to the clipboard on macOS now preserves their original format (such as PNG, JPEG, GIF, and HEIC) instead of forcing conversion to uncompressed TIFF.
  - **Cross-Platform Reliability**: Enhanced clipboard operations across macOS, Windows, and Linux (with native support for both Wayland and X11) ensure faster, fail-safe copying of both images and rich text.

- **Attachment & Image Linking**:
  - **Automatic Folder Detection**: Live Preview and VaporNote now automatically locate images stored across common asset subdirectories (such as `Attachments`, `assets`, `images`, or note-relative folders) without requiring absolute paths.
  - **URL-Encoded Filename Handling**: Images containing spaces or encoded characters (such as `%20`) in their filenames now resolve and render reliably.

- **Extension Ecosystem**:
  - **Instant Submodule Hot-Reloading**: Reloading an extension now clears nested module caches instantly, allowing extension developers to test code and UI changes across submodules without restarting the application.

### Fixes

- **Context Menu Window Targeting**:
  - **Multi-Window Reliability**: Resolved an issue where right-clicking images inside floating or OS-wide VaporNote panels could fail to display the context menu.

## 0.1.0-alpha.60 - 2026-12-06

### New Features

- **Right Sidebar**:
  - **Double-Click Width Reset**: Double-clicking the right sidebar's drag handle now instantly resets it to its default width (360px), bringing quick-reset parity with the left sidebar.
  - **Interactive Tooltip Hints**: The sidebar handle tooltip now highlights the double-click reset capability for easier discovery.

### Improvements

- **Sidebar Transitions & Animation Polish**:
  - **Smooth Reset Animations**: Resetting either sidebar now coordinates transitions seamlessly, preventing visual snapping and ensuring workspace webviews glide smoothly into their target dimensions.
  - **Fluid Inner Panel Scaling**: Left sidebar panels—including the file tree, search view, and mode tabs—now stretch smoothly across the full width of the sidebar during resizing transitions rather than jumping abruptly.

### Fixes

- **Sidebar Resizing**:
  - **Accidental Drag States**: Clicking on a sidebar border without dragging no longer activates the resizing cursor or triggers unnecessary layout recalculations and configuration saves.

## 0.1.0-alpha.59 - 2026-12-05

### New Features

- **Resizable Left Sidebar**:
  - **Custom Width Dragging**: You can now click and drag the right edge of the left sidebar to adjust its width anywhere between 180px and 640px to comfortably fit long file trees or deep search results.
  - **Saved Preferences & Quick Reset**: Your custom sidebar width is automatically remembered across app restarts. Double-clicking the resize handle instantly resets the sidebar back to its default 260px width.

### Improvements

- **Sidebar Collapse & Expand Animations**:
  - **Smooth Sliding Transitions**: Both the left and right sidebars now feature fluid slide and fade animations when collapsing or expanding, replacing abrupt layout cut-offs.
  - **No Content Squishing**: Sidebar contents maintain their structured layout during collapse and expansion animations, preventing jarring text reflows or visual clipping.
  - **Responsive Drag Resizing**: Smoothing transitions are automatically disabled during active mouse dragging to guarantee immediate, zero-lag resize tracking.
- **AI Planner Interface**:
  - **Cleaner Mode Switcher**: Simplified the toolbar layout by removing excess iconography from the Focus and Map mode buttons and instructional banners for a more refined, distraction-free appearance.
- **Right Sidebar Workspace**:
  - **Streamlined Header**: Cleaned up the top mode switcher bar across Extensions and AI Planner views.

### Fixes

- **Window Layout & Webview Alignment**:
  - **Synchronized Viewport Bounds**: Resolved visual misalignment and stuttering when expanding collapsed sidebars or opening global search by forcing immediate layout recalculations alongside smooth webview bounds synchronization.

## 0.1.0-alpha.58 - 2026-12-05

### New Features

- **AI Planner — Dynamic Columns View**:
  - **Focus & Map Modes**: Switch seamlessly between a distraction-free single-column execution carousel (**Focus Mode**) and a comprehensive dependency roadmap (**Map Mode**) to visualize and manage tasks across execution tiers (Ready, 1 Step Away, N Steps Away).
  - **Interactive Drag-to-Link & Snipping**: Drag from any task card's connection port (`→`) to establish dependencies visually in Map Mode, or click directly on any connection curve to snip and remove dependencies.
  - **Blocker & Unlocks Peek Drawers**: Expand detailed breakdown drawers on task cards to inspect upstream blocker chains or downstream unlocked tasks, complete with one-click column jump shortcuts and active path highlights.
  - **Quick-Search Link Picker**: Click a task's connection port in Focus Mode to open a keyboard-driven quick-link menu with live search filtering to rapidly block or link tasks.

- **AI Planner — Hierarchical List View**:
  - **Nested Task Trees & Folding**: View today's tasks in a collapsible tree structure based on prerequisites, complete with subtask count badges and a global "Fold All / Expand All" toggle.
  - **Drag-and-Drop Re-parenting**: Drag task cards to reassign dependencies on the fly. Hold <kbd>Option</kbd> / <kbd>Alt</kbd> while dragging to share a prerequisite across multiple goals, or drag outward to promote a task to a top-level goal.
  - **Inline Task Renaming**: Double-click any task title in the list or columns view to edit it in place; changes update across your notes while safely preserving indentation, `#today` tags, completion stamps, and block references.
  - **Shared Prerequisite Badges**: Easily identify bottleneck tasks with shared badge indicators (`×N`) that reveal when a single subtask is blocking multiple parent goals.

### Improvements

- **Goals & Tasks Graph**:
  - **Upgraded Graph Physics**: Integrated a refined layout physics engine featuring smoother settling, black hole orbital gravity, collision avoidance, and dynamic real-time neighbor accommodation while dragging nodes.
  - **One-Click Camera Fit**: Added a dedicated **Fit** button in the canvas viewport to automatically frame and center all goals and tasks within view.
  - **Confluent Junction Bundling**: Added a toggle in graph settings to merge complex, multi-parent connections into sleek junction nodes, drastically decluttering dense maps.

- **Agenda & Calendar Views**:
  - **Full-Text Hover Tooltips**: Truncated agenda items in both the month grid and the week view's all-day section now display their full title and scheduled time range on hover.

### Fixes

- **Agenda & Calendar Views**:
  - **Day Column Width Distortion**: Constrained grid column sizing so long task or event titles can no longer force individual day columns to expand, maintaining strict alignment across week headers, all-day rows, and hourly timelines.

## 0.1.0-alpha.57 - 2026-12-04

### New Features

- **Extension Platform & Dialogs**:
  - **Targeted File Picker Filters**: Modals and extension-driven file searchers can now specify file extension whitelists (such as limiting results to `.md` or `.pdf`) and exclude specific paths, making vault browsing workflows more focused.
  - **Dynamic Editor Mode Switching**: Extensions can now detect and switch between Live Preview and Source editing modes programmatically.

### Improvements

- **Quick Switcher & Command Modals**:
  - **Smooth Pagination for Filtered Lists**: Searching through custom commands and plugin item lists now paginates smoothly during infinite scrolling while properly preserving filtered match counts.
  - **Item Metadata Fidelity**: Selecting custom switcher items now reliably preserves custom metadata and attributes attached to the item when resolving selections.
  - **Scoped Query Caching**: Quick Switcher indexing now factors in active file exclusions and extension rules, preventing cache overlap and delivering accurate, zero-latency results.

### Fixes

- **Quick Switcher & Search Dialogs**:
  - **Query Collision Prevention**: Isolated asynchronous search events with dedicated request IDs, preventing background queries from cross-talking or accidentally overwriting active file switcher results when typing or navigating rapidly.

## 0.1.0-alpha.56 - 2026-12-03

### New Features

- **Workspace Startup Screen**:
  - **Polished Launch Experience**: Added a smooth startup loading screen complete with app branding, an animated progress bar, and real-time status updates while your vault initializes.
  - **Flicker-Free Booting**: Keeps the editor chrome and sidebars cleanly hidden until your workspace is fully ready, eliminating layout jumps and interface flashing on launch.

- **List Indentation Guides for Code Blocks**:
  - **Visual Hierarchy Alignment**: Introduced vertical indent guide lines that visually connect indented code blocks to their parent list items, making complex nested note structures easier to follow.

### Improvements

- **Nested Code Blocks in Live Preview**:
  - **List-Aware Code Formatting**: Fenced code blocks located under bullet lists, numbered lists, and task checkboxes now align dynamically with their parent list items.
  - **Hidden Container Indentation**: Leading whitespace used for list structure is cleanly hidden in Live Preview, allowing code blocks to align flush with your list content while maintaining relative code indentation.
  - **Synchronized Fence Visibility**: Both opening and closing code fences now remain visible whenever your cursor or text selection is anywhere inside the block, making editing much more intuitive.
  - **Clean Code Copying**: Copying code blocks nested inside lists automatically strips the surrounding list indentation while preserving internal formatting and spacing.
  - **Deep Nesting Support**: Improved block detection so that deeply indented code fences are properly styled and recognized even beneath multi-level lists.

- **Keyboard Navigation & Cursor Control**:
  - **Smart Arrow Key Traversal**: Pressing `ArrowLeft` or `ArrowRight` (as well as `Shift + Arrow` for text selection) smoothly jumps past hidden list indentation when navigating into or out of nested code blocks.
  - **Cursor Clamping**: Automatically prevents the cursor from getting stranded in hidden whitespace within Live Preview, keeping text navigation natural.
  - **Preserved Source Mode**: Raw cursor behavior and all leading indentation remain completely untouched when editing in raw Source mode.

- **Sidebar Interface**:
  - **Streamlined File Explorer**: Removed redundant header controls and simplified the empty state messaging when no vault is open for a cleaner, distraction-free sidebar.

### Fixes

- **Live Preview Code Blocks**:
  - **Ghost Whitespace Trapping**: Fixed an issue where the text cursor could get stuck in invisible indentation characters before code lines or code fences.
  - **Asymmetric Fence Toggling**: Resolved an issue where only a single code fence would expand when placing the cursor inside an indented code block.

## 0.1.0-alpha.55 - 2026-12-03

### New Features

- **Interactive Frontmatter Properties**:
  - **Inline Key and Value Editing**: Click directly on any property name or scalar value in Live Preview to edit it inline, with seamless `Tab` navigation between keys and values.
  - **YAML List & Tag Pills**: Multi-value properties such as tags, aliases, and parent notes now render as visual tag pills with dedicated controls to add (`+`) or remove (`✕`) individual items.
  - **Quick Clear Action**: Added a trash icon to the Properties card header to remove all frontmatter properties in a single click.
  - **Streamlined Property Creation**: The "Add Property" row now commits automatically on `Enter` or loss of focus without requiring manual confirmation buttons.

- **Quick Switcher Note Creation Card**:
  - **Actionable Empty State**: Searching for a note that does not exist now presents an interactive creation card previewing the target note title, destination folder, and rule mapping.
  - **Dedicated Shortcut**: Trigger immediate note creation directly from the card or by pressing `Shift + Enter`.

### Improvements

- **Quick Switcher Layout & Sizing**:
  - **Stacked Result Display**: Search results now display in a readable multi-line layout featuring the note title, folder path with folder icon, and matching aliases.
  - **Expanded Viewport**: Increased the modal height to 660px, allowing you to browse significantly more results without cramped scrolling.
  - **Immediate Indexing**: Newly created notes from the Home View, Quick Switcher, or external sources appear instantly in search and recent file lists without requiring manual re-indexing.

- **Global Search Infinite Scroll**:
  - **Automatic Pagination**: Replaced the manual "Show More Results" button with smooth, infinite scrolling that loads additional matching files as you reach the bottom of the list.
  - **Custom Dark Scrollbar**: Updated the search panel with a styled dark track and blue accent thumb to match the workspace theme.

- **Markdown Editor & Raw Frontmatter Handling**:
  - **Frontmatter Pasting**: You can now paste complete YAML frontmatter blocks directly into empty files or at the top of existing notes without typing guards blocking input.
  - **Full Document Navigation in Raw Mode**: When viewing or editing raw YAML frontmatter, `Select All` (`Cmd+A` / `Ctrl+A`) and jumping to the document start now encompass line 1 rather than being clamped to the body text.

### Fixes

- **External File Synchronization**:
  - **Unsaved Edit Protection**: External disk updates are automatically skipped if you have unsaved keystrokes in your current tab, preventing external tools from overwriting your active work.
  - **Seamless Diff Updates**: External changes are applied using minimal text diffing, preserving your scroll position and selection without jarring page jumps.
  - **Workspace & Live Space Coverage**: External edits now reliably sync across open background tabs and inactive Live Spaces.

- **Quick Switcher Input Guards**:
  - **Prevented Accidental File Creation**: Pressing plain `Enter` on unmatched file queries no longer triggers accidental blank note creation; note creation now strictly requires `Shift + Enter` or clicking the creation card.

## 0.1.0-alpha.54 - 2026-12-02

### New Features

- **File Management & Move to Folder**:
  - **Interactive Folder Picker**: Quickly move notes, local PDFs, or file assets to any folder in your vault using a fuzzy-search modal that supports searching existing folders, moving directly to the vault root, or creating new folders on the fly.
  - **Pinnable Toolbar Actions**: Added a dedicated "Move to Folder" button that can be pinned to the note header, local web/PDF toolbar, and VaporNote window for one-click access.
  - **Sidebar Context Menu & Commands**: Access file movement from anywhere via the file tree right-click menu or by running `File: Move Current File to Folder` from the Command Palette.
  - **Seamless Workspace Sync**: Automatically flushes active editor changes, updates open tabs and backlinks, re-indexes metadata, and notifies VaporNote windows without losing editor state.
- **Quick Switcher Note Creation**:
  - **Instant Creation with Shift+Enter**: Press `Shift + Enter` on any query in the Quick Switcher to immediately create and open the note.
  - **Custom Default Destination**: Set a dedicated folder under Settings for notes created via the Quick Switcher, keeping newly drafted thoughts organized away from your vault root.

### Improvements

- **Quick Switcher & Rule Routing**:
  - **Fallback Destination Support**: Custom symbol prefix rules without an explicit folder destination now automatically inherit the Quick Switcher default folder.
  - **Updated Search Hint**: The Quick Switcher search bar now displays a hint reminding you of the `Shift+Enter` shortcut to create notes instantly.
- **Settings Clarity & UI Polish**:
  - **Clearer Note Location Descriptions**: Clarified settings copy to distinctly separate note creation behavior triggered by unresolved editor wikilinks (`[[Note]]`) from Quick Switcher creation.
  - **Button Label Cleanup**: Streamlined button copy across settings panels for a cleaner, consistent look.
- **Extension SDK Enhancements**:
  - **Native File Picker (`suggestFile`)**: Extensions can now invoke Mirage's zero-latency fuzzy file selector complete with custom filtering and pagination.
  - **Dynamic Suggest Providers**: Upgraded `suggest()` modal API to accept dynamic search providers for asynchronous, real-time query handling.
  - **Active File Access (`getActiveFile`)**: Added a convenient workspace accessor allowing extensions to retrieve the active file path, CodeMirror editor instance, and workspace leaf.

## 0.1.0-alpha.53 - 2026-12-02

### Improvements

- **VaporNote Floating Workspace**:
  - **Modernized Navigation Controls**: Replaced raw text glyphs with clean, consistent vector icons for the Back, Forward, and Reload buttons, aligning VaporNote’s appearance with the primary workspace.
  - **Keyboard Shortcut Tooltips**: File navigation buttons now display intuitive keyboard shortcut hints (`Cmd+[` and `Cmd+]`) on hover for faster navigation.
  - **Pre-Warmed Modals**: Standalone dialogs and search menus are now initialized in the background, allowing the Quick Switcher and Settings to open instantaneously over floating notes.
  - **Seamless macOS Spaces Integration**: Opening dialogs from a floating VaporNote window now correctly routes and anchors modals within your current Space rather than pulling focus back to the main application window.
  - **Clean Standalone Appearance**: Standalone modals launched from VaporNote now use a clean, transparent backdrop that eliminates distracting screen dimming and shadow artifacts.

- **Settings Modal**:
  - **Scrollable Extensions List**: The extensions sidebar now includes dedicated vertical scrolling and refined scrollbars, keeping the settings window compact and navigable even with numerous extensions installed.
  - **Auto-Scroll Active Selection**: Switching between extension settings tabs now automatically scrolls the active entry into view within the sidebar.
  - **Balanced Vertical Centering**: Settings, input dialogs, and confirmation prompts are now centered vertically on screen for improved visual balance, while quick switchers remain anchored near the top for rapid searching.

### Fixes

- **Focus & Interaction Polish**:
  - **VaporNote Focus Retention**: Restoring or clicking into VaporNote now intelligently directs focus straight to your active note editor, browser tab, or PDF document instead of getting trapped on the outer window shell.
  - **Unobtrusive Header Controls**: Removed harsh focus outlines from VaporNote header buttons, tabs, and controls. The opacity slider now automatically releases focus after adjustments so subsequent keystrokes go straight to your content.
  - **Header Focus Reset on Restore**: Unminimizing VaporNote automatically clears lingering focus from header buttons, ensuring immediate typing readiness in your note.
  - **Reliable Escape Key Dismissal**: Pressing `Escape` inside any floating modal window consistently dismisses the prompt and returns focus to your active note or web surface.

- **Quick Switcher Reliability**:
  - **Lifecycle Cleanup**: Resolved an issue where rapidly opening and closing search palettes could retain background listeners or query timers, preventing duplicate results and ensuring lightweight memory usage.

- **Application Stability**:
  - **Safe Process Output Handling**: Added safeguards around background console and standard output streams, preventing unexpected application terminations caused by broken terminal pipes.
  - **Clean Render Process Exit**: Suppressed false crash warnings during expected, clean web view shutdowns.

## 0.1.0-alpha.52 - 2026-12-02

### New Features

- **Mirage Cloud Preview**:
  - **Dedicated Cloud Hub**: Added a new Mirage Cloud preview section at the top of the Settings sidebar, making it easy to discover upcoming edge infrastructure designed to complement Mirage Editor's 100% free, local-first foundation.
  - **Interactive Plan Preview**: Explore upcoming features—including zero-knowledge End-to-End Encrypted Sync, real-time folder collaboration, and 1-click web publishing—with an interactive plan switcher showcasing monthly and discounted annual options.
  - **Command Palette Integration**: Quickly jump straight into the new preview screen at any time using the `Settings: Open Mirage Cloud` command.

- **AirSketch Anywhere Cloud Relay (Coming Soon)**:
  - **Cross-Network Tablet Drawing**: AirSketch can now stream tablet strokes over secure edge relays, allowing you to use your iPad or mobile tablet on cellular networks, coffee shops, or campus Wi-Fi without needing to be on the same local subnet.
  - **One-Click Tablet Pairing**: Easily copy secure room pairing links directly from settings to start drawing on your remote tablet immediately without manual IP or port configuration.

### Improvements

- **Home Workspace Screen**:
  - **Mirage Cloud Quick Access Tile**: Added a new "Mirage Cloud" shortcut tile to the Home view for fast navigation to cloud settings.
  - **Seamless Shortcut Migration**: Upgraded vault settings to preserve your personalized layout, automatically placing the new tool tile alongside existing tools without resetting or reordering custom note shortcuts.

- **AirSketch Connectivity**:
  - **Automatic Reconnection**: The tablet drawing interface now includes resilient WebSocket recovery with automatic reconnect logic, keeping drawing sessions intact across momentary network drops.
  - **Unified Canvas Syncing**: Bidirectional updates ensure stroke commits, shape creations, and document switches synchronize smoothly between your desktop editor and external drawing devices.

## 0.1.0-alpha.51 - 2026-12-01

### New Features

- **Workspace Pane Resizing**:
  - **Draggable Split Dividers**: You can now freely resize workspace panes horizontally and vertically by dragging the divider lines between split views.
  - **Quick 50/50 Balance**: Double-click any split divider to instantly reset that division back to an even 50/50 proportion.
  - **Reset Pane Proportions Command**: Added the `Workspace: Reset Pane Proportions` command to the command palette to quickly equalize all open pane dimensions across the active workspace.
- **Outer-Edge Full-Span Drop Zones**:
  - **Full-Width & Full-Height Splits**: Dragging a tab to the outer bottom or right edge of the workspace now allows docking it as a full-width bottom bar or full-height column that spans across existing split panes.

### Improvements

- **Workspace Layout & Tab Reorientation**:
  - **Intelligent Split Flipping & Rotation**: Dragging the sole tab of a pane onto bottom or right drop zones now smoothly reorients 2-pane and L-shaped layouts (such as flipping a side-by-side view into a stacked view) without closing panes or corrupting tab states.
  - **Full-Workspace Drop Indicators**: When dragging a tab to reorient an entire split, the drop preview now displays an edge-to-edge indicator showing the full docking area before you release.
  - **Smooth Resizing Over Web & PDF Views**: Moving dividers over embedded Web Viewer or PDF tabs now activates an invisible drag shield, preventing native web views from capturing mouse events or causing cursor stutter during resizing.
  - **Dynamic Sidebar Toggle Placement**: Left and right sidebar toggle buttons in tab headers now dynamically anchor to whichever panes visually occupy the top-left and top-right positions in your layout.
- **Workspace Spaces & Layout Persistence**:
  - **Hierarchical Layout Restoration**: Swapping between workspace spaces or restarting the editor now reliably preserves nested split branches and custom pane ratios across all active and background spaces.

### Fixes

- **Tab & Editor Focus Management**:
  - **Editor Focus Retention**: Fixed an issue where returning to the main window or switching tabs could lose cursor focus if a Web Viewer tab was open in an adjacent pane.
  - **PDF Tab Re-Focus**: Opening or clicking an already-active PDF tab in the workspace now properly focuses the document viewer.

## 0.1.0-alpha.50 - 2026-11-30

### New Features

- **Visual Tab Dragging & Ghost Tabs**:
  - **Animated Drop Indicators**: Dragging a tab into the bottom or right region of any editor pane displays a glowing blue drop indicator that previews exactly where the new split will dock.
  - **Native View Layering**: Drop indicators render reliably over PDF and web browser tabs without being hidden or blocked by Chromium web views.
  - **Ghost Tab Insertion**: Hovering over another pane’s tab bar shows an animated, dashed "ghost tab" previewing the exact insertion order before releasing the mouse.
  - **Cross-Pane Reordering**: Dragging tabs across panes now seamlessly transfers content and closes emptied panes automatically without leaving awkward gaps.

- **VaporNote File Management**:
  - **Toolbar Rename & Duplicate**: Added dedicated "Rename File" and "Duplicate File" buttons to the VaporNote navigation bar for markdown notes, local files, and web views.
  - **Pinned Action Customization**: File management actions can now be pinned or unpinned directly from the VaporNote header toolbar settings.

### Improvements

- **Tab Opening & Workflow Behavior**:
  - **In-Place Tab Switching**: Clicking a file in the sidebar file tree or selecting a file in the Quick Switcher now reuses the current tab by default, keeping tab bars tidy and reducing tab sprawl.
  - **Modifier Click to Open Adjacent Tabs**: Holding `Cmd` (macOS) or `Ctrl` (Windows/Linux) when clicking a file in the sidebar or pressing `Enter` in the Quick Switcher opens the document in a new tab to the right.
  - **Smart Surface Routing**: Clicking files in the sidebar while VaporNote is active automatically routes and opens the file directly inside VaporNote.
  - **Duplicated File Focus**: Duplicating a file immediately opens and focuses the new copy in the workspace or inside VaporNote depending on where the action was triggered.

- **2x2 Quad Grid Workspace**:
  - **Structured 2D Grid**: Workspace layouts now support a clean 2x2 grid capped at four panes, preventing unmanageable deeply nested splits.
  - **Zero-Hole Auto-Rebalancing**: Closing or moving a pane automatically expands neighboring panes to cleanly fill the vacated area.
  - **Grid State Persistence**: Split positions, column spans, and row spans are preserved accurately across workspace spaces and application restarts.

- **Tab History & Navigation Reliability**:
  - **File Rename Synchronization**: Renaming a file updates all back/forward navigation histories across active panes, closed tab histories, and saved workspace spaces.
  - **File Deletion Pruning**: Deleting a file prunes it from tab history stacks, preventing back and forward buttons from navigating to missing files.

### Fixes

- **VaporNote Focus & Stability**:
  - **In-Place Rename Updates**: Renaming a file open in VaporNote updates the title and tab state live without abruptly closing the active note.
  - **Editor Scroll & Viewport Retention**: Switching between notes in VaporNote preserves scroll position, cursor location, and viewport state reliably.
  - **Focus Transition Fixes**: Resolved edge cases where clicking the sidebar or switching window focus could incorrectly misroute surface focus between the main workspace and VaporNote.

- **Tab Dragging Edge Cases**:
  - **Sole-Tab Split Safeguard**: Prevented invalid split operations when attempting to split a pane containing only one tab onto itself.

## 0.1.0-alpha.49 - 2026-11-30

### New Features

- **OS-Wide Global Hotkeys**:
  - **System-Level Command Execution**: Any Mirage shortcut can now be registered as an operating-system-level global hotkey, allowing you to trigger notes, commands, and quick-capture actions even when Mirage is minimized or another application is active.
  - **Global Hotkey Toggle in Settings**: Added a globe icon next to hotkeys in **Settings → Hotkeys**, making it easy to toggle OS-wide shortcuts on or off with a single click.
  - **Extension Global Suggestions**: Commands recommended by extension authors for background or capture workflows are now highlighted with a "Global Suggested" badge.

- **File Renaming & Duplication**:
  - **File Tree Context Actions**: Right-click any file in the file tree sidebar to quickly rename or duplicate it without leaving your workspace.
  - **Toolbar Navigation Buttons**: Added dedicated **Rename File** and **Duplicate File** buttons to markdown and local file viewer toolbars, fully customizable via the `⋮` action menu and pinnable directly to the title bar.
  - **Command Palette Integration**: Quickly trigger file operations using the new `File: Rename Current File` and `File: Duplicate Current File` commands.
  - **Smart Duplicate Numbering**: Duplicating files automatically creates clean, incremented copies (such as `Note copy.md` and `Note copy 2.md`) while avoiding awkward repeated naming patterns.

### Improvements

- **Workspace & Tab Synchronization**:
  - **Seamless Path Updates**: Renaming a file automatically updates active tabs, editor titles, split panes, and recent tab history across all workspace spaces without losing unsaved changes.
  - **Buffer Flushing**: Active markdown editors automatically flush pending text changes to disk prior to renaming or duplicating, preventing data desynchronization.

- **Extension Builder & AI Tooling**:
  - **Multi-File Clipboard Copy**: Added a **Copy Files** button in the extension sidebar to copy selected source files directly to your system clipboard in native OS file format.
  - **Customizable Patch Instructions**: Added an **Include Patch Instructions** toggle with live token-cost calculations, allowing you to optimize prompt size when copying bundles into external AI models.
  - **Refined Web Viewer Settings**: Removed redundant pinning options from the Settings modal, keeping toolbar pinning streamlined directly within the URL bar dropdown menu.

### Fixes

- **Extension Patch Parser**:
  - **Conversational Wrapper Support**: Fixed an issue where AI-generated patches wrapped in introductory or closing conversational text would fail to apply.
  - **Flexible Block Delimiters**: Resolved syntax parsing errors when patches use `>>>> END` and `>>>> REPLACE` interchangeably on surgical file edits.

## 0.1.0-alpha.48 - 2026-11-29

### New Features

- **Interactive Live Preview Tables**:
  - **Visual Table Rendering & In-Place Editing**: Markdown tables now automatically render as rich, interactive tables directly inside Live Preview. Click any cell to edit its content with auto-expanding inputs and live preview support for inline styles, code, math formulas, tags, and wikilinks.
  - **Edge Controls for Rows and Columns**: Hover over rows or columns to reveal quick-action `+` and `−` handles to insert or delete rows and columns without touching raw Markdown.
  - **Toolbar & Alignment Controls**: Access floating table tools to cycle column text alignments (Left, Center, Right) or switch to raw Markdown editing mode via the `</> Raw` button.
  - **Seamless Keyboard Navigation**: Move smoothly between cells using `Tab` and `Shift+Tab`, jump down rows with `Enter`, insert line breaks with `Shift+Enter`, and exit editing cleanly with `Escape`.

- **Custom Website Shortcuts**:
  - **Quick-Jump Website Commands**: Define custom website shortcuts in Web Viewer settings that automatically register into the Command Palette (e.g., `Web Viewer: Open YouTube`).
  - **Dedicated Hotkeys**: Assign custom key combinations to open your favorite websites instantly.
  - **Context-Aware Launching**: Shortcuts automatically open in your active workspace or directly inside VaporNote if you are currently working in the scratchpad.

- **Interactive Shortcut Recorder for Domain Rules**:
  - **Visual Key Recording**: Configuring web domain bypass rules no longer requires typing raw chord text. Simply click **Add shortcut** and press your desired key combination to record it.
  - **Shortcut Chips**: View and manage bypassed shortcuts as distinct keycap badges with one-click editing and deletion.

### Improvements

- **Live Preview Links & URLs**:
  - **Clickable External Links**: External Markdown links and bare web URLs now display as distinct, clickable links with hover previews.
  - **Background Tab Navigation**: `Cmd/Ctrl + Click` or middle-click any external link to open the page in a background tab without losing your place in the active document.
  - **Punctuation Trimming**: Trailing punctuation marks such as periods, commas, semicolons, and unbalanced parentheses are now automatically excluded from detected URLs.

- **VaporNote Navigation**:
  - **Preserved History Stacks**: Following web links inside a VaporNote tab now properly maintains full back/forward history stacks and closed-tab restoration history.
  - **Background Link Opening**: Links opened into new tabs from VaporNote now launch seamlessly in the background.

- **Visual Polish**:
  - **Completed Task Link Clarity**: Wikilinks and external links inside completed checklist items now retain distinct link styling and hover states with subtle dimming, preventing them from being obscured by task strikethroughs.

### Fixes

- **Workspace Tab Restoration**:
  - **Custom Tab Titles**: Resolved an issue where custom workspace tab names and Home tab titles could reset to generic defaults upon reopening saved sessions.

## 0.1.0-alpha.47 - 2026-11-28

### New Features

- **Quick-Access Tools on Home**:
  - **New Built-in Shortcuts**: The Home view now features quick-launch tiles for Terminal, VaporNote, Extensions, and Calendar to jump directly into your essential tools.
  - **Extensions Command**: Added a dedicated command (`Settings: Open Extensions`) that opens settings directly to the Extensions manager.

### Improvements

- **Home Tab Visual Redesign**:
  - **Polished Vector Icons**: Replaced legacy emoji icons across the Home search modes (Notes / Web), search result suggestions, and shortcut tiles with modern, crisp vector icons.
  - **Refined Tile Styling**: Shortcut tiles now feature dedicated icon wells with subtle border highlights, smooth hover transitions, and an accent-styled button for pinning new shortcuts.
  - **Streamlined Layout**: Decluttered the Home view to focus entirely on fast navigation, search, and your pinned shortcuts.

- **Vault-Isolated VaporNote**:
  - **Per-Vault State Management**: VaporNote tabs, window positions, active tab selection, and opacity are now tracked separately per vault.
  - **Seamless Vault Transitions**: Switching or closing vaults now automatically flushes in-progress note edits and preserves browser tab history, reloading the appropriate VaporNote workspace when returning to a vault.

- **Workspace Navigation & Split Leaves**:
  - **Auto-Populate New Splits**: Creating a new workspace leaf now automatically renders the Home view so you can immediately search or open notes.
  - **Reliable New Tab Hotkey**: Pressing `Cmd+T` reliably opens the Home view even if no editor pane currently holds focus.
  - **Clean Tab Transitions**: Prevented background container overlap when switching between active tabs and Home views in the same pane.

### Fixes

- **VaporNote Window Management**:
  - **Accurate Minimized Positioning**: Fixed an issue where minimizing VaporNote from fullscreen or floating modes could misplace the minimized widget; it now docks cleanly to the top-right corner.
  - **Global Shortcut Restoration**: Restored correct window bounds, screen placement, and opacity levels when un-minimizing floating VaporNote windows via global hotkeys.

## 0.1.0-alpha.46 - 2026-11-28

### New Features

- **Home Launchpad View**:
  - **New Tab Experience**: Open a new tab at any time using `Cmd+T` (or `Ctrl+T`) or the new `+` button in the tab bar to access a centralized workspace dashboard.
  - **Unified Note & Web Search**: Toggle between searching your vault and browsing the web using the mode selector or by simply pressing `Tab` inside the search bar. Instantly open existing notes, create a new note directly from your query, or run web searches.
  - **Customizable Shortcuts**: Pin your favorite notes, web URLs, and quick tools (such as Calendar and New Note) as dashboard tiles for fast access.
  - **Recent Notes**: Quickly jump back into your work with a dedicated section displaying your most recently modified notes and relative timestamps.

- **Vault Management & Welcome Screen**:
  - **No-Vault Welcome Screen**: A polished landing screen now greets you when no vault is loaded, offering quick actions to open existing vaults or create new ones.
  - **Vault Creation Workflow**: Quickly initialize a new vault folder anywhere on your disk, automatically pre-configured with starter documentation.
  - **Close Vault Support**: Added a "Close Current Vault" command and settings button to safely close your active workspace and return to the welcome screen without restarting the app.

- **System Trash & File Deletion**:
  - **Delete Current File Action**: Added a convenient "Delete Current File" action and command available across note editors and PDF viewers.
  - **Safe Trash Confirmation**: Safeguard your notes with a confirmation prompt that safely moves deleted files directly into your operating system's trash instead of permanently deleting them immediately.
  - **Automatic Workspace Cleanup**: Automatically closes related open tabs and updates the file tree and metadata cache when a file is deleted.

### Improvements

- **VaporNote macOS Spaces & Window Stability**:
  - **Stationary Space Behavior**: On macOS, VaporNote now remains completely stationary across Mission Control desktop spaces and full-screen apps, eliminating window sliding, ghosting, or unwanted visual animations during trackpad swipe transitions.
  - **Smart Focus Retention**: When switching between desktop spaces, VaporNote automatically retains your keyboard focus so you can continue typing uninterrupted.
  - **Bounds Invariance**: Restoring or summoning VaporNote now strictly preserves your exact window size and position, preventing unwanted window expansion or frame drifting.

- **Workspace Tab Lifecycle**:
  - **New Tab Button**: Added a dedicated `+` button on the workspace tab strip for rapid tab creation.
  - **Graceful Tab Closure**: Closing the last open tab in a single-pane workspace now transitions smoothly to the Home Launchpad rather than leaving an empty, inactive pane.

- **Toolbar Pinning & Customization**:
  - **Pinnable Delete Action**: You can now pin or unpin the "Delete File" button across note, PDF, and file view toolbars from the action overflow menu.

- **Settings Interface**:
  - **Vault Action Controls**: Workspace settings now feature dedicated buttons to exit the current vault, choose a different directory, or create a brand-new vault.

### Fixes

- **Vault Switching & Memory Cleanup**:
  - **Complete Resource Disposal**: Switching or closing vaults now reliably unloads plugins, cancels background indexing, resets custom hotkeys, and clears cached metadata to prevent stale state across vaults.
  - **VaporNote Vault Sync**: VaporNote now flushes unsaved edits and closes vault-specific note and PDF tabs when a vault is closed, while preserving standalone web browsing tabs.

- **Window Sizing on Restore**:
  - **Fullscreen Dimensions Protection**: Fixed an issue where minimizing or hiding VaporNote while in full-screen mode could overwrite your saved floating window dimensions.

## 0.1.0-alpha.45 - 2026-11-27

### New Features

- **Installed Extensions Search**:
  - **Instant Filtering**: Quickly filter through installed extensions by searching across extension names, IDs, authors, descriptions, version numbers, and contained files.
  - **Match Counts & Quick Clear**: View real-time match counters (e.g., "3 of 12") and easily clear search terms using the clear button or by pressing `Escape`.

- **Community Extension Update Checker**:
  - **On-Demand Catalog Sync**: A new **Check Updates** button in the Installed Extensions tab syncs the community catalog and checks your installed extensions against their latest releases.
  - **Smart Feedback Banners**: Get immediate status notifications indicating whether all extensions are up to date or displaying the number of pending community updates available for download.

- **Dedicated Extension Merge & Remix Mode**:
  - **Focused Selection Mode**: Activate the new **Merge** mode to select extensions using clear checkboxes, removing clutter from the standard extension list view.
  - **Full-Card Click Selection**: Quickly select or deselect extensions by clicking anywhere on their cards, complete with live token estimation and prompt previews in the bottom dock.

### Improvements

- **Extension Hot-Reload & Change Detection**:
  - **Stale Code Indicators**: Mirage now monitors extension files on disk. If an extension's files have been edited or are out of sync with memory, the **Reload** button highlights in amber with a descriptive tooltip prompting you to reload.
  - **In-Progress Feedback**: The Reload button now displays a "Reloading..." indicator while the extension restarts in the background.

- **Extension Catalog & Card UI Polish**:
  - **Refreshed Button States**: Install, Update, Fork, and GitHub buttons now feature updated contrast, smoother animations, and distinct color-coded states for pending updates and already-installed items.
  - **Streamlined Creation Workflow**: The extension creation form now toggles cleanly from a compact **New** button and can be dismissed at any time by pressing `Escape`.
  - **Cleaner File Badges**: Removed unnecessary icons from extension file chips for a cleaner, more readable card presentation.

### Fixes

- **Settings & State Synchronization**:
  - **Real-Time Extension State Sync**: Fixed issues where reloading, enabling, or creating an extension in the sidebar did not immediately refresh its status across open settings tabs.
  - **Safe Reload Handling**: Prevented reload actions from firing on disabled extensions until they are explicitly enabled.

## 0.1.0-alpha.44 - 2026-11-26

### Fixes

- **Embedded Browser & Authentication**:
  - **Google Sign-In Compatibility**: Resolved an issue where signing into web services using Google Identity or third-party federated logins could stall or become unresponsive.
  - **Seamless Login Fallbacks**: Authentication prompts within the web viewer now reliably trigger standard popups and redirect windows, ensuring a smooth sign-in experience across research tools and external sites.

## 0.1.0-alpha.43 - 2026-11-25

### New Features

- **Native File Clipboard Copying**:
  - **Copy Files to System Clipboard**: You can now copy markdown documents, PDFs, local media, and image files directly to your OS clipboard as true system files, letting you paste them immediately into chat apps, emails, or file managers on macOS, Windows, and Linux.
  - **Custom Export Name on Copy**: When triggering a file copy, a quick prompt allows you to customize the filename before it hits your clipboard—handy for renaming attachments without altering the source note in your vault.
  - **Command Palette & Toolbar Access**: Run the new **Copy File to Clipboard** command from the Command Palette or click the dedicated icon in your note or viewer header.

- **Customizable Toolbar Actions & Overflow Menus**:
  - **Toolbar Overflow Menu (`⋮`)**: Added a clean dropdown menu across workspace headers, VaporNote tabs, the PDF viewer, and the Web Viewer to house secondary tools without cluttering your workspace.
  - **Interactive Button Pinning**: Click the pin icon directly beside any action inside the overflow menu to keep it pinned to your top bar (such as "Open in Default Browser", "Inspect Tab (DevTools)", or "Copy File to Clipboard"), or unpin it to keep your header minimal.

- **VaporNote File Header & Navigation**:
  - **Dedicated Navigation Bar**: Notes and images viewed inside VaporNote now feature a sleek navigation header showing the active file title/path alongside history back/forward buttons and quick file actions.

### Improvements

- **Workspace Tab Bar Scrolling**:
  - **Independent Tab Scrolling**: Leaves with many open tabs now smoothly scroll horizontally without disrupting adjacent split-pane controls.
  - **Scroll Position & Focus Preservation**: Switching tabs or re-ordering tabs automatically scrolls the active tab into view and preserves your horizontal scroll position across reloads.

- **Status Bar Customization**:
  - **Editor Mode Toggle Visibility**: You can now choose whether to display the "Live Preview / Source" mode chip in the status bar via a new toggle in **Settings → Workspace**.

- **Web Viewer Authentication & Compatibility**:
  - **Seamless Multi-Hop OAuth Logins**: Reworked browser identity handling and client hints to fix login loops and verification blocks when signing into third-party services (such as Monday.com, Cloudflare, or Google-authenticated apps).
  - **Preserved Network Performance**: General browsing and media streams now bypass unnecessary header manipulation to preserve native HTTP/2 network framing and load speeds.

### Fixes

- **Menu Positioning & Dismissal**:
  - **Smart Viewport Clamping**: Header dropdowns now dynamically measure window bounds and anchor positions, preventing menus from clipping off-screen or overlapping window borders.
  - **Flicker-Free Toggle Behavior**: Resolved rapid-click focus bounce issues so clicking a menu button while its dropdown is open reliably closes it without instantly reopening.

## 0.1.0-alpha.42 - 2026-11-24

### New Features

- **Extension Modification**:
  - **SDK Guide Toggle**: You can now choose whether to include the Mirage Extension SDK reference guide when generating modification bundles or terminal prompts, helping you conserve context window space when it isn't needed.
  - **SDK Token Preview**: View the estimated token size of the SDK guide directly beside the toggle switch to easily evaluate bundle size and token usage before copying or exporting.

### Improvements

- **Extension Workspace**:
  - **Persistent Bundle Preferences**: Your preference for including or excluding the SDK guide is automatically remembered across app restarts.
  - **Live Token Metering**: The token estimator in the right sidebar now updates dynamically in real time whenever you toggle the SDK guide or adjust file selections.

## 0.1.0-alpha.41 - 2026-11-23

### New Features

- **Live Word & Character Counter**:
  - **Status Bar Integration**: Track the length of your notes in real time with an unobtrusive counter in the bottom-right corner of the status bar.
  - **Quick Display Toggle**: Click the status bar counter at any time to toggle between total word count and total character count views.
  - **VaporNote Context Awareness**: Automatically detects whether you are working in the main workspace or writing inside a floating VaporNote window, seamlessly reflecting the active note's statistics.
  - **Multilingual & International Text Support**: Accurately tallies hyphenated terms, accented Unicode letters, and CJK (Chinese, Japanese, and Korean) characters alongside standard Latin text.

- **Live Preview Code Syntax Highlighting**:
  - **Multi-Language Highlighting**: Fenced code blocks now feature syntax highlighting directly inside Live Preview mode, supporting languages such as Python, JavaScript, TypeScript, Shell/Bash, JSON, YAML, CSS, HTML, SQL, Rust, Go, C/C++, Java, and more.
  - **Clear Token Theming**: Distinctly styles keywords, strings, comments, numbers, functions, and attributes for improved code readability without leaving your notes.

- **One-Click Code Block Copying**:
  - **Click-to-Copy Language Badges**: Language indicators in the top corner of code blocks now serve as interactive copy buttons, letting you copy an entire code snippet to your clipboard in a single click.
  - **Visual Copy Feedback**: Badges display an animated "COPIED ✓" state and confirmation tooltip upon copying before smoothly resetting to the language name.

### Improvements

- **Workspace Settings**:
  - **Document Word Count Toggle**: Added a dedicated option in Workspace Settings to enable or disable the status bar word counter according to your workflow preferences.

- **UI & Layout Polish**:
  - **Tabular Metric Formatting**: The status bar counter uses tabular numbers to ensure count updates occur smoothly without causing layout shifts or jitter.
  - **Tactile Code Badges**: Language badges now include refined hover, pressed, and clipboard-copied styling for a more responsive desktop feel.

### Fixes

- **Document Statistics Accuracy**:
  - **Metadata & Syntax Filtering**: Fixed an issue where non-content markers—such as YAML frontmatter headers, task checkboxes (`[ ]` / `[x]`), and fence delimiter strings—were counted toward document totals. Statistics now reflect only your actual prose and note contents.

- **Focus & State Synchronization**:
  - **Surface Focus Retention**: Resolved inconsistent status bar updates when switching between the main editor, embedded PDF/web views, and minimized or floating VaporNote windows.

## 0.1.0-alpha.40 - 2026-11-23

### New Features

- **Extension Enable / Disable Toggles**:
  - **Instant State Switching**: You can now enable or disable any installed local or community extension via a toggle switch in Settings → Extensions without having to uninstall or delete files.
  - **Clean Lifecycle Management**: Disabling an extension instantly unloads its commands, hotkeys, and custom settings tabs from memory; re-enabling loads it back in immediately.
  - **Visual Status Badging**: Disabled extensions are clearly marked with a muted card appearance and protected action buttons to prevent accidental reloads.

- **Extension Snapshot History & Visual Diffs**:
  - **Interactive File Diffs**: Inspect unified diffs directly inside the Right Sidebar History tab to see line-by-line additions, deletions, and hunks across modified extension files.
  - **Live Uncommitted Changes Tracking**: The sidebar now automatically detects unsaved disk modifications relative to your last snapshot, highlighting total added and removed lines.
  - **Manual Snapshots**: Create custom-labeled snapshots at any time with a single click or Enter keystroke.
  - **Side-by-Side Version Comparison**: Select any historical version and compare it against your current working files or another snapshot via dedicated "From" and "To" selectors.
  - **One-Click Diff Export**: Copy complete unified git-style patches directly to your clipboard for quick sharing, debugging, or pasting into AI prompts.
  - **Safer Restore & Pruning**: Restoring older checkpoints now prompts to save or discard uncommitted changes before overwriting files, and individual snapshot entries can be removed without modifying active disk files.

### Improvements

- **Extension Filtering & Sorting**:
  - **Filter & Sort Dropdowns**: Easily filter installed extensions by "All", "Local", or "Community", and sort them alphabetically (A–Z / Z–A) or by last modified date (Newest / Oldest).
  - **Persistent Preferences**: Your chosen extension filter, sort method, and sort direction are automatically saved and remembered across sessions.
  - **Accurate Activity Detection**: Extension modification timestamps now evaluate actual source files while excluding internal cache and runtime data files.

- **Configurable Snapshot Retention**:
  - **Custom History Limits**: Configure the maximum number of history snapshots retained per extension (default: 25) under Settings → Extensions → Environment & Secrets.
  - **Unlimited & Disabled Modes**: Enable "Keep all (Unlimited)" to retain every revision indefinitely, or set the limit to `0` to disable snapshot caching entirely.

- **Extension Development Workflow**:
  - **Automatic Initial Baseline**: Creating a new extension or forking a community extension automatically generates a clean "Initial version" snapshot.
  - **Cleaner History Labels**: Applied patches now record concise, meaningful summary titles instead of repetitive "Before: ..." prefixes.
  - **Developer Sidebar Awareness**: The extension picker in the Right Sidebar now highlights disabled extensions and prevents attempting to reload inactive extensions into memory.

- **Progress Planner UI Polish**:
  - **Simplified Column View**: Renamed the "L→R" segmented control and execution DAG header to "Columns" for clearer, more intuitive task hierarchy navigation.

### Fixes

- **Extension Card Layout Wrapping**: Fixed an issue where long extension titles or descriptions could clip or stretch modal rows out of bounds.
- **Dropdown Menu Lifecycle**: Resolved an issue where filter and sort dropdown menus in Settings could remain open after clicking outside or switching tabs.
- **Legacy Startup Scripts Cleanup**: Removed obsolete user startup script references in favor of native extension lifecycle hooks.

## 0.1.0-alpha.39 - 2026-11-22

### New Features

- **Progress Planner Constellation View**:
  - **Physics-Based Dependency Constellation**: Reimagined the default Graph view into an organic, force-directed constellation layout that automatically organizes your `#today` tasks, untangles dependency lines, and bundles complex connections.
  - **Quick Jump & Search Bar**: Added a top search bar to the Graph view allowing you to instantly filter, select, and cycle through actionable tasks using dedicated **Prev** and **Next** buttons.
  - **Floating Task HUD**: Hovering or clicking any node displays an overlay card at the bottom of the canvas showing task status, category pillar, direct blockers, unlocked downstream tasks, and note origins.
  - **Dedicated Left-to-Right Mode**: Preserved the structured column hierarchy under a dedicated **L→R** view mode button, letting you seamlessly switch between the new Constellation layout, classic tiered columns, and the standard checklist.

### Improvements

- **Task Graph & Canvas Controls**:
  - **Hide Completed Tasks**: Added a **Hide Done** toggle to both Graph and L→R canvas views, instantly clearing finished work and repositioning remaining tasks for a cleaner focus space.
  - **Direct Note Jump**: Holding `⌘` (or `Ctrl`) while clicking any task node in the graph now opens the corresponding file and jumps directly to that task's line number in the editor.
  - **Pillar-Based Color Coding**: Tasks and indicator dots are now color-coded by category pillar (e.g., health, development), providing immediate visual distinction across different life and project areas.
  - **Polished Lineage & Edge Visuals**: Updated dependency highlight paths with animated dashed flows and distinct color schemes—sky blue for upstream blockers, pink for downstream unlocks, and vibrant yellow for immediately actionable (Ready) tasks.
  - **Line Crossing Bridges**: Canvas connectors now draw arched hops over intersecting dependency edges to prevent visual clutter in interconnected graphs.
  - **Smart Viewport & Auto-Fit**: Improved camera centering and zoom behavior with automatic workspace resize detection, smooth focus panning, and an instant **Fit** button.

### Fixes

- **Panel Lifecycle & Resource Management**:
  - **Smoother Animations & Focus Retention**: Ensured active physics simulation frames, drag handlers, resize observers, and camera jump timers are properly released when switching views or refreshing tasks, preventing background UI stutter.

## 0.1.0-alpha.38 - 2026-11-21

### New Features

- **Progress Planner**:
  - **Whole-Note Task Support**: You can now designate entire notes as actionable items in your daily planner by including `#today` tags in the YAML frontmatter. The planner automatically recognizes note titles and completion statuses alongside regular checklist items.
  - **Tag-Based Dependency Linking**: Multi-task dependencies and subtasks are now managed seamlessly through structured `#today` tags (e.g., `#today/<pillar>/<id>-<parents>`). This replaces intrusive block IDs with clean, standardized metadata.

### Improvements

- **Progress Planner**:
  - **Flat Suggested Tasks Organization**: AI-suggested tasks and subtasks are now added directly into a single, clean list within `SuggestedTasks.md`, eliminating cluttered subtask subheadings while preserving full dependency relationships in the visual planner.
  - **Seamless Dependency Editing**: Adding or removing blocker relationships in the DAG view instantly updates the corresponding `#today` tag parameters without modifying the text of your tasks.
- **Editor Live Preview**:
  - **Missing Image Indicators**: When an embedded image cannot be found on disk or fails to load, Live Preview displays a helpful inline badge (`[Image not found: ...]`) instead of leaving an empty space or broken image element.
  - **Robust Image Path Resolution**: Image widgets now resolve paths using vault link caching and standards-compliant file URLs, ensuring images with special characters or relative attachment paths render reliably.
- **VaporNote**:
  - **Enhanced Image Loading & Error States**: Image viewing tabs in VaporNote now load via standardized file URLs and display an explicit error alert if the underlying file has been moved or deleted.

### Fixes

- **Workspace & Tab Restoration**:
  - **Automatic Pruning of Missing Files**: Restoring a saved workspace layout now automatically ignores files that have been deleted or moved from the vault, preventing broken or blank editor tabs on launch.
  - **History Navigation for Deleted Files**: Navigating backward or forward through tab history now detects missing vault files and smoothly skips over them to the next available entry.
  - **PDF History Retention**: Fixed an issue where tab navigation history was lost when navigating to PDF documents.
- **VaporNote Session Recovery**:
  - **Stale Tab Cleanup**: VaporNote now checks whether local files exist before reopening previous tabs on startup, cleanly skipping nonexistent files and focusing the nearest valid tab.

## 0.1.0-alpha.37 - 2026-11-20

### New Features

- **Execution DAG & Interactive Graph View**:
  - **Visual Left-to-Right Execution Graph**: Switch between a standard task checklist and a full-height interactive dependency graph (DAG) in the AI Planner to instantly see what is ready now and what is blocked.
  - **Lineage Highlighting & Canvas Navigation**: Smoothly pan, zoom, and auto-fit your graph canvas. Hovering or clicking any task spotlights its upstream blockers (blue) and downstream unlocked tasks (amber) with animated dependency paths.
  - **Inline Dependency Editor**: Inspect and edit task dependencies directly inside the panel. Quickly add prerequisites, unlink blockers, toggle completion, set active focus, or Cmd/Ctrl+Click to jump straight to the source note.

- **AI Subtask Breakdowns & Suggested Tasks Note**:
  - **Dedicated Suggested Tasks Storage**: Brand-new proposed tasks and AI-generated subtask breakdowns are now appended to a dedicated vault note (`SuggestedTasks.md` inside your planner context folder by default, customizable in settings).
  - **Structured Subtask Linking**: Indented subtasks generated in AI planning chats are automatically grouped under dedicated parent headers with back-links, cleanly establishing parent-child execution order.
  - **Cross-Task Blocker Syntax**: Full support for multi-parent blockers using natural `[after: <task>]` syntax and vault-safe block references (`^td-...`), keeping dependent tasks locked until prerequisites are checked off.

### Improvements

- **AI Planner Workflow & Layout**:
  - **Collapsible Overview Drawer**: Summary details, pillar balances, and daily anchors can now be collapsed behind an expandable drawer, maximizing vertical space for your active execution graph or list.
  - **Blocked Task Badges**: Checklist view now displays prominent lock indicators detailing exactly which incomplete tasks are blocking progress.
  - **Direct Graph Shortcuts**: Added a dependency link button to each checklist item to immediately jump into that task's relationship view in the graph.
  - **Vault-Wide Clear Completed**: Easily strip `#today` tags from completed tasks across all vault notes in a single click.
  - **Live Vault Synchronization**: Today's Focus now derives its state directly from live `#today` tags across the vault rather than maintaining separate, duplicative task records.

- **Live Preview Tag Polish**:
  - **Pillar Subtag Rendering**: Specific pillar tags such as `#today/health` or `#today/writing` now render as clean `#today` pills in the editor while preserving the full pillar tag on hover.

- **Task Archiving & Cache Hygiene**:
  - **Clean Archive Stripping**: Archiving finished task trees automatically cleans up `#today/<pillar>` tags and temporary execution blocker markers (`^td-...`).
  - **Pillar Tracking via Tags**: Pillar balances now dynamically detect `#today/<pillar-name>` tags to track progress without requiring manual configuration.

### Fixes

- **Planner Settings & Cache Synchronization**:
  - **Startup Cache Alignment**: Fixed an issue where planner configuration updates were not immediately propagated to the background task cache on initial vault load.
  - **Task Title Sanitization**: Resolved an issue where dependency symbols and temporary block identifiers could leak into task titles in the planner cache.

## 0.1.0-alpha.36 - 2026-11-19

### New Features

- **Daily Anchors (Deterministic Routine System)**:
  - **Template-Driven Daily Tasks**: Define routine tasks across one or more notes or specific headings (e.g., `Tasks/Routine.md#Template`) to generate your daily checklist without cluttering your core project files.
  - **Automatic Rollover & Archiving**: Use the **Refresh Daily** button or run the `Refresh Daily Anchors` command to automatically move completed items into your monthly archive, roll over unfinished tasks without creating duplicates, and respawn fresh template items.
  - **Inline Sidebar Management**: Track progress, toggle completions, or jump straight to the source file directly from the new collapsible Daily Anchors section in the Today tab.
  - **Customizable Target Note**: Choose where active daily anchor checklists live in your vault (defaults to `Daily Anchors.md`) via **Settings → Progress Planner**.

- **Chat Check-Ins & AI File Requests**:
  - **One-Click Chat Check-In**: Use the **Copy Check-In** button in the Today tab to copy a concise snapshot of your live Daily Anchors, focus queue, and pillar progress into an active AI chat without re-uploading entire vault bundles.
  - **Automated Context Expansion**: When an AI model requests additional omitted notes via `### Request Files`, Mirage identifies valid vault files and provides a **Copy Requested Files** button to copy their content to your clipboard.

### Improvements

- **AI Planner Bundle Customization**:
  - **Custom "Since" Date Picker**: Replace fixed time presets with a customizable date selector accompanied by an intuitive relative-time badge (e.g., *Today*, *3d ago*, *2w ago*) to select notes modified on or after a chosen date.
  - **Real-Time Note Filtering & Selection**: Added an instant search bar to find specific task notes, alongside **All** and **None** quick-selection controls.
  - **Optional Archive Inclusions**: Toggle whether completions from your monthly archive folder are included in the bundle.
  - **Advanced Completed Task Modes**: Collapse or expand the **Advanced** menu to customize completed tasks in bundled notes—keep all, exclude all, or specify an exact completion date range.
  - **Persistent Preferences**: Bundle filters, date cutoffs, and archive toggles are now remembered across sessions.

- **Streamlined Workflow & Navigation**:
  - **Focused Tab Structure**: Streamlined the AI Planner interface down to three primary tabs: **Today**, **1. Bundle**, and **2. Apply**.
  - **Clear Action Indicators**: Refreshed bundle actions with clear descriptions distinguishing starting a new chat from updating an ongoing session.

### Fixes

- **AI Planner Response Parsing**:
  - **Resilient Content Block Extraction**: Fixed parsing issues where AI responses containing inner code fences, markdown blocks, or nested headings could fail to import into continuity context notes.

## 0.1.0-alpha.35 - 2026-11-19

### New Features

- **AI Goal & Task Planner**:
  - **Right Sidebar Integration**: Switch effortlessly between the Extension Workbench and the new AI Planner using the dedicated mode tabs at the top of the right sidebar.
  - **Today Queue & Pillar Tracking**: Track your daily focus alongside high-level goal pillars (e.g., career, fitness, projects) with visual progress chips, one-click task completion, and active task launching.
  - **Smart Context & Task Bundler**: Generate LLM-ready context packages combining personal memory files (`AboutMe.md`, `GoalsAndRules.md`, `SessionState.md`) and open vault tasks. Includes live token estimates, presets for recent or open tasks, and direct 1-click launch to Google AI Studio.
  - **One-Click Apply & Sync**: Copy an AI response and click **Apply & Reload** to automatically sync your Today Queue, manage `#today` tags across vault files, and update persistent session state notes.
  - **Safety Checkpoints & Rollback**: Automatically creates snapshots before applying any AI plan (retaining up to 30 history points), allowing you to restore context and vault states at any time.

- **Task Archiving**:
  - **Archive Completed Tasks Command**: Clean up cluttered notes using the new **Archive Completed Tasks in Active Note** command (`progress:archive-completed`), which automatically migrates completed tasks and their nested subtasks into monthly archive files (e.g., `(Archive) YYYY-MM.md`).
  - **Heading & Tree Preservation**: Maintains your document's original heading structure and source note title inside the archive file, keeping your task history organized and contextual.
  - **Customizable Archiving Rules**: Configure a custom archive folder path and toggle strict heading hierarchy rules in **Settings → Progress Planner**.

- **Time Range Scheduling**:
  - **Duration-Based Time Ranges**: Schedule tasks and calendar events with both start and end times (e.g., `⏰ 1:00PM-2:30PM`, `9:00 AM – 10:15 AM`, or `14:00 to 15:30`) via markdown syntax or frontmatter properties.
  - **Assign Date & Time Modal**: Easily select both start and end times directly from the updated time picker modal.

### Improvements

- **Agenda & Week Grid View**:
  - **Proportional Time Blocking**: Timed tasks and iCloud CalDAV calendar events with duration now render with proportional card heights on the week grid to accurately represent blocked time.
  - **Duration-Preserving Drag & Drop**: Dragging a time-ranged task to a new time slot or day automatically recalculates the end time to preserve the event's duration.
  - **Clear Range Badges**: Item cards and inspection details now clearly display full time spans (e.g., `10:00AM – 11:30AM`) across all calendar views.

- **Active Task Bar**:
  - **Ad-Hoc & Routine Support**: The status bar active task indicator now supports ad-hoc steps and daily routine items directly from the AI Planner, even when not bound to a physical markdown file.

- **Settings & Vault Customization**:
  - **Planner Context Folder**: Choose whether AI Planner context files remain hidden in `.mirage-editor/planner/` or live in a visible vault folder of your choice for direct note-taking.

### Fixes

- **Editor & Cursor Stability**:
  - **Cursor & Scroll Position Retention**: Archiving completed tasks directly within an active editor document now cleanly updates the document without jumping the viewport scroll position or resetting your cursor.
  - **Code Block & Frontmatter Protection**: Completed checklist items or headings located inside code blocks and YAML frontmatter comments are now safely ignored during task scanning and archiving.
  - **Block Anchor Preservation**: Rescheduling tasks from the agenda or toggling `#today` tags now reliably preserves block reference anchors (e.g., `^task-anchor-id`) at the end of the line.

## 0.1.0-alpha.34 - 2026-11-18

### New Features

- **Extension Publishing**:
  - **Originality & Duplicate Verification**: Mirage now checks extension code against the community catalog before opening the publishing workflow. If an extension is identical to existing catalog entries—or differs only by whitespace and comments—Mirage highlights what is required to make meaningful improvements before submission.
  - **Smart Fork Review**: When publishing a fork of an existing community extension, Mirage compares your work against the upstream baseline using a compact diff. The publishing assistant evaluates code changes to ensure genuine enhancements (such as bug fixes, new commands, or UX upgrades) while ensuring proper attribution to the original author.

### Improvements

- **Extension Management & Settings**:
  - **Fork Status Badges**: Added contextual badges (such as `Forked from @author • Unmodified`) directly on extension cards in Settings, giving you immediate visibility into whether a local fork has been customized.
  - **Contextual Publish Guidance**: The Publish button is now intelligently disabled when attempting to publish an unmodified clone or duplicate, complete with helpful hover tooltips explaining how to proceed.
  - **Automatic Upstream Snapshots**: Forking an extension now automatically caches the original source baseline locally, making diff calculations and change tracking seamless as you develop.
  - **Faster Catalog Syncing**: Streamlined community catalog synchronization to use compressed updates and verify code integrity more efficiently in the background.

## 0.1.0-alpha.33 - 2026-11-18

### New Features

- **Extension Fork Provenance**:
  - **Source Attribution Badges**: Forking a community extension locally now preserves its origin, displaying a clear "Forked from @author" badge on personal extension cards in Settings.
  - **Isolated Local Metadata**: Forked extensions automatically register as local extensions while retaining upstream version and checksum details to help you track modifications.

- **Math & Live Preview**:
  - **Dash Macros in Equations**: Math blocks in Live Preview now support `\textemdash` (—) and `\textendash` (–) KaTeX macros, rendering typographic dashes cleanly within formulas without syntax errors.

### Improvements

- **Notification Layering & Timing**:
  - **Visible Above Modals**: Notification toasts now render above open settings modals and dialog overlays, ensuring key alerts (such as GitHub device activation codes) remain visible and accessible.
  - **Sequence-Guarded Lifecycle**: Notification timers and cleanup sequences now track active toasts properly, preventing newer toasts from being prematurely dismissed when older ones expire.
  - **Background Responsiveness**: Notifications no longer freeze or delay their dismiss animations when Mirage is running in the background.

- **Settings Navigation & UX**:
  - **Live Sidebar Updates**: The Extension Settings navigation list now updates dynamically in real time whenever extensions are installed, enabled, or removed, without requiring you to close and reopen Settings.
  - **Author Disambiguation Sublabels**: When multiple installed extensions share identical names, the settings sidebar now displays the author handle beneath the title to help differentiate them.
  - **Immediate Install Feedback**: Extension cards in the Explore and Installed tabs now provide immediate visual feedback ("Installing..." / "Updating...") and refresh instantly upon completion rather than relying on delayed polling.

### Fixes

- **Extension Lifecycle & Reliability**:
  - **Duplicate Instance Prevention**: Resolved an issue where repeated catalog scans or concurrent loads could trigger duplicate active instances of the same extension.
  - **Automatic Deletion Cleanup**: Extensions removed from your vault directory are now automatically unloaded and deregistered on subsequent scans.
  - **Failed Load Notifications**: Added an explicit error notification if a community extension successfully downloads but fails its initial load or execution.

- **Settings & Publishing Integrity**:
  - **Accurate Publication Checks**: Fixed local extension publication badges so status indicators verify against your currently logged-in GitHub account instead of conflicting with unrelated ledger records.
  - **Graceful Navigation Fallback**: If an extension whose settings panel is currently open gets removed or unloaded, Settings will safely fall back to the main Extensions overview rather than displaying a blank view.

## 0.1.0-alpha.32 - 2026-11-17

### New Features

- **Sidebar Global Vault Search**:
  - **Dedicated Search Panel**: Added a new tab switcher in the left sidebar to seamlessly toggle between the File Explorer and full-vault search without taking you out of your workflow.
  - **Non-Blocking Background Scanning**: Vault searches now process in the background, keeping the editor completely fluid and responsive even across large vaults.
  - **Advanced Query Syntax**: Search effortlessly using arbitrary substrings, exact quoted phrases (`"exact phrase"`), exclusion operators (`-archived`), `tag:` queries (with nested tag support), `path:` filters, and `file:` filters.
  - **Search Controls & Regex Mode**: Easily toggle case sensitivity (`Aa`), regular expression matching (`.*`), and expand/collapse states for all result groups.
  - **Interactive Match Browser**: View matched files grouped with directory paths and hit counters. Each match displays its exact line number and highlighted snippet, allowing you to click directly to that line in your document.
  - **Streamed & Paginated Results**: Large query results stream into the view progressively with real-time status indicators and a convenient "Show More Results" option.

- **VaporNote In-Page Search**:
  - **Web & PDF Find Bar**: Introduced an in-page search bar for VaporNote Web and PDF tabs, accessible via standard `Ctrl/Cmd + F`.
  - **Search Navigation & Live Match Counter**: Displays real-time match counters (e.g., `3/15`) with quick keyboard navigation (`Enter` for next, `Shift + Enter` for previous, and `Escape` to close).
  - **Dynamic View Layout**: Automatically adjusts web and document viewports when the search bar opens to prevent controls from obscuring page content.

### Improvements

- **Global Search Workflow**:
  - **Direct Sidebar Routing**: Invoking global search or clicking tags across notes now automatically expands the left sidebar, focuses the search panel, and populates your query immediately instead of relying on a transient modal switcher.

- **Extension Settings Management**:
  - **Author Badges & Provenance**: Community extension settings tabs now feature clear author tags (e.g., `@author` or `LOCAL`) and full plugin identifier paths.
  - **Duplicate Name Disambiguation**: The settings navigation now displays author sublabels when multiple installed extensions share identical or similar display names.

### Fixes

- **Extension System**:
  - **Command Collision Prevention**: Extension command IDs are now properly namespaced by author and plugin ID, preventing conflicts between different plugins and ensuring clean command registration and cleanup.
  - **Targeted Settings Routing**: Fixed an issue where changing settings on extensions with matching IDs could affect the wrong plugin by routing updates through unique plugin keys.

## 0.1.0-alpha.31 - 2026-11-17

### New Features

- **Custom Extension Forking**:
  - **Dedicated Fork Modal**: Forking a community extension to your personal local directory now opens an interactive modal instead of a basic confirmation prompt.
  - **Customizable Folder Names**: Choose a custom folder name for your local fork, complete with a live destination preview and instant validation against reserved or duplicate names.
  - **Automatic ID & Workspace Sync**: Mirage automatically updates the extension’s internal manifest, unloads the community version, activates your personal copy, and updates the sidebar without requiring an app reload.

### Improvements

- **Extension Management & Combination**:
  - **Smoother Merge Selection**: Selecting extensions to combine into a new extension now toggles instantly without re-rendering the whole page or jumping your scroll position.
  - **Streamlined Catalog Cards**: Removed the redundant "Remix" button from catalog cards in the Explore tab to keep extension actions clean and focused.
  - **Polished Modal Layout**: Extension subtabs now feature custom scrollbars matching the rest of the dark interface and keep the action dock cleanly positioned.

- **Community & Web Navigation**:
  - **In-App GitHub Viewer**: Clicking "GitHub" on any community extension now opens the repository directly inside Mirage's built-in web viewer rather than launching an external browser window.

- **Workspace & Navigation**:
  - **Clarified Sidebar Controls**: Renamed the sidebar toggle command and tab header button to "Toggle Left Sidebar" to distinguish it clearly from right-side panels.

### Fixes

- **Extension Catalog**:
  - **Explore Infinite Scrolling**: Fixed an issue where scrolling through the community extensions catalog failed to detect the scroll boundary, ensuring additional catalog pages load seamlessly.
  - **Settings Memory & Scroll Reset**: Resolved an issue where scrolling styles and background event listeners could persist when navigating away from the Extensions settings section.

## 0.1.0-alpha.30 - 2026-11-17

### New Features

- **Source Mode & Live Preview Toggle**:
  - **Raw Markdown Editing**: Switch between Live Preview and a dedicated Source Mode that exposes raw Markdown syntax, code, and YAML frontmatter without rich widgets or cursor clamping.
  - **Quick Keyboard Toggle**: Use `Cmd+E` (or `Ctrl+E`) to instantly flip between Source Mode and Live Preview across your active notes without losing your current scroll position.
  - **Status Bar Mode Chip**: A new status bar indicator in the bottom-right corner displays the active editor mode and allows one-click switching.
  - **Workspace & VaporNote Sync**: Your chosen view mode is saved per vault and automatically synchronized across all open split leaves, tabs, and VaporNote windows.

- **Auto-Surround Text Selection**:
  - **Bracket & Delimiter Wrapping**: Typing quotes (`'`, `"`), asterisks (`*`), square brackets (`[`), tildes (`~`), parentheses (`(`), curly braces (`{`), or backticks (`` ` ``) while text is highlighted now wraps the selection instead of replacing it.
  - **Rapid Markdown & Link Authoring**: Pressing `[` twice around selected text creates double-bracket `[[wikilinks]]`, while pressing `*` twice quickly applies `**bold**` styling.
  - **Multi-Cursor Support**: Works seamlessly across single selections, reverse selections, and multi-cursor workflows while maintaining your exact cursor position and selection boundaries.

- **Extension Updates & Organization**:
  - **Installed Extensions Filtering**: Easily organize your installed extensions with new **All**, **Local**, and **Community** filter tabs that display real-time count badges.
  - **Update All Banner**: A notification banner now appears at the top of the Installed Extensions tab whenever community updates are detected, featuring a one-click **Update All** button.
  - **Inline Update Buttons**: Community extension cards with newer releases available now show an inline `⬆ Update to v...` button for fast, targeted updates.

### Improvements

- **Live Preview Inline Formatting**:
  - **Rich Syntax Styling**: Bold (`**bold**`), italic (`*italic*`), and strikethrough (`~~strikethrough~~`) now render with true typography styling in Live Preview, hiding markdown syntax delimiters until the cursor approaches them.
  - **Protected Spans & Math**: Formatting asterisks and tildes are strictly ignored inside inline code, math equations, tags, and wikilinks to prevent visual layout breakage.
  - **Nested Styling & Task Lists**: Supports complex nested formatting (such as bold-italic `***text***` or bold-strikethrough) and ensures completed checkboxes display clean, legible strikethrough text.

- **Community Extension Catalog**:
  - **Last Synced Indicator**: The Explore Catalog view now shows when the extension directory was last synced from GitHub (e.g., "Synced 5m ago") with full timestamp details on hover.
  - **Background Catalog Synchronization**: The extension catalog and security revocation lists automatically update in the background every 6 hours.
  - **Real-Time Install Feedback**: Installation and update buttons now show immediate status feedback ("Installing..." / "Updating...") and cleanly refresh extension state once complete.

### Fixes

- **Performance & Background Sync**:
  - **Eliminated UI Stutters**: Catalog database downloads and delta updates are now decompressed asynchronously in the background, preventing interface lag during refreshes.
  - **Database Lock Prevention**: Added automatic busy timeouts to extension cache queries to prevent locking contention between concurrent operations.

- **Lifecycle & Cleanups**:
  - **Safe Extension Unloading**: Hardened extension cleanup routines to verify document availability, preventing errors when extensions are unloaded in headless or background contexts.

## 0.1.0-alpha.29 - 2026-11-16

### New Features

- **Community Extension Catalog**:
  - **Instant Full-Text Search & Filtering**: Explore community extensions effortlessly with debounced search and granular capability filters powered directly by an optimized local database.
  - **Smooth Infinite Scrolling**: Browse extensive catalogs seamlessly with paginated batch loading and a "Load More" indicator, eliminating modal freezing.

- **Extension Publishing & Status Tracking**:
  - **Publication Status Badges**: Installed extensions now clearly display their release status (`Published`, `Modified`, `PR Open`, `Merged`, or `Not Published`), making it easy to see when local changes haven't been pushed.
  - **Interactive Submission Queue**: The publishing wizard now detects pending GitHub submissions, giving you one-click shortcuts to view active pull requests or close stuck reviews before initiating a new release.
  - **Custom Repository Targets**: Added support for choosing and customizing target GitHub repository names when releasing standalone or personal collection extensions.

- **Security Killswitch**:
  - **Automated Revocation Enforcement**: Revoked extensions are detected automatically upon catalog sync and unloaded from memory immediately, accompanied by an in-app security notification.

### Improvements

- **Fast & Bandwidth-Efficient Catalog Sync**:
  - **Incremental Delta Updates**: The extension catalog now downloads compressed sequence patches instead of repeatedly fetching full databases, significantly reducing data usage and speeding up refresh times.
  - **Instant Offline Availability**: Extensions and security blocklists load immediately from local cache on startup before running background updates.

- **AI-Powered Release Preparation**:
  - **Accurate SemVer Recommendations**: The publishing assistant now recognizes whether an extension is an initial draft or an update, preventing unintended version bumps on first releases while recommending suitable patch, minor, or major increments for updates.
  - **Code-Verified Documentation**: README generation now produces fully fleshed-out guides (Overview, Features, Trigger Commands, and Usage) based strictly on inspected source code instead of placeholder templates.
  - **Precise Capability Tagging**: Capabilities such as network access, status bar usage, or vault-only permissions are rigorously cross-checked against actual code calls.
  - **Polished Markdown Previews**: README previews in the publish wizard now render styled multi-line code blocks, cleaner headings, and lists.

### Fixes

- **Extension Registry Submissions**:
  - **Duplicate PR Prevention**: Mirage now blocks submitting overlapping pull requests under the same author account, preventing registry race conditions and broken review queues.
  - **Atomic Cache Writes**: Safeguarded local catalog updates with atomic file operations to eliminate database corruption during aborted downloads or sudden shutdowns.

## 0.1.0-alpha.28 - 2026-11-15

### New Features

- **Extension Overlays & Native Switcher**:
  - **Floating Extension Overlays**: Extensions can now create isolated floating UI overlays that render cleanly above Web Viewer, PDF, and VaporNote views—supporting full-window sizing, automatic window resize tracking, Escape-to-close, app shortcut forwarding, and automatic cleanup when an extension unloads.
  - **Native Switcher Modals**: Extensions can now open Mirage's top-level switcher modal to present searchable lists of items directly over any open view, including Web Viewer and PDF tabs.

- **Cross-Workspace Extension Bridges**:
  - **Web Viewer, PDF & VaporNote Awareness**: Extensions can now inspect open Web Viewer and PDF tabs (both standard and VaporNote) and interact with Web Viewer, PDF, and VaporNote tabs directly from custom workflows.

- **Extension Authoring Experience**:
  - **Automatic Type Definitions (`mirage.d.ts`)**: Mirage now writes an up-to-date `mirage.d.ts` contract directly into your vault's `.mirage-editor/extensions/` directory on startup, giving extension creators instant autocomplete and type checking in their code editor.

### Improvements

- **Extension Modify & History**:
  - **Descriptive Change Summaries**: Applying patches in the Extension Modify sidebar now displays a concise summary of the overall change, per-file descriptions, and added/removed line counts in the activity log.
  - **Clearer Restore Checkpoints**: Extension history checkpoints now store longer, cleaner labels (up to 140 characters, trimmed at word boundaries) so it is easier to tell restore points apart.
  - **Updated Extension SDK Prompts**: Generated modification bundles now document the new overlay, switcher, and cross-workspace APIs for cleaner extension generation.

### Fixes

- **Settings & Configuration Reliability**:
  - **Protected Custom Hotkeys & Vault Settings**: Settings and global state files now save atomically and retry interrupted reads. If a configuration file becomes temporarily unreadable or corrupted on disk, Mirage falls back to the last valid configuration in memory and refuses to overwrite your file with blank defaults.
  - **Accurate Vault Targeting**: Fixed issues where changing settings in the Settings modal or switching vaults through VaporNote could target the wrong vault path when saving configuration changes.

- **Modal & Overlay Focus**:
  - **Clean Switcher Dismissal**: Dismissing a switcher modal without selecting an item (such as pressing `Escape` or clicking outside) now properly cancels the action instead of leaving the request unresolved.
  - **Focus Restoration**: Hiding or closing a focused extension overlay now automatically returns keyboard focus to the main Mirage window or active tab.

## 0.1.0-alpha.27 - 2026-11-15

### New Features

- **Extension Workbench (Right Sidebar)**:
  - **Dedicated AI Modification Sidebar**: Added a collapsible, drag-resizable right sidebar for building and iterating on your local extensions side-by-side with your notes and AI chats, with your preferred sidebar width remembered across sessions.
  - **Quick Access & Shortcuts**: Open or collapse the workbench anytime using the new sidebar toggle button in the top-right tab bar, the `Cmd+Shift+\` (`Toggle Right Sidebar`) shortcut, or the new **Modify** button on any local extension in Settings.
  - **Smart Context Bundler & Token Meter**: Pick exactly which extension files to include using `All` / `None` quick toggles and a live estimated token counter before bundling them with the Mirage Extension SDK reference.
  - **One-Click AI & Terminal Workflows**: Use **Bundle & Open Google AI Studio** to copy your bundle (as an attachable `.md` file on macOS or text fallback), open or focus AI Studio, and switch straight to the Apply tab. You can also use **Copy Bundle File** for any external AI chat or **Open in Internal Terminal** to start a CLI session directly inside your extension's folder.
  - **Safe Apply & Hot-Reload**: Click **Apply & Reload** to read an AI patch directly from your clipboard, verify JSON and JavaScript syntax before touching any files, apply updates, hot-reload the extension, and review a clear step-by-step log.
  - **Automatic Checkpoints & Rollback**: A built-in **History** tab automatically saves up to 10 snapshots before every applied patch or terminal session, letting you restore any previous version and reload the extension in one click.

### Improvements

- **Multi-File Extension Publishing & Security**:
  - **Full Directory Publishing**: Publishing a local extension to the catalog now packages all source files and nested subdirectories (automatically skipping runtime `data.json` and prompt files), rather than only `main.js` and `styles.css`.
  - **Expanded Security Audits**: Running an AI Security Audit on community extensions in the Explore catalog now fetches and inspects all JavaScript files across subdirectories instead of only `main.js`.
  - **Per-File Integrity Checks**: Installing remote extensions now validates SHA-256 checksums for every catalog-listed file and blocks unsafe file paths or accidental `data.json` overwrites.
- **Extension Creation & Runtime**:
  - **Unified Local Extension Workflow**: The Extension Synthesizer and terminal remix workflow now consistently target `.mirage-editor/extensions/local/<extension-id>/` with an updated, comprehensive Extension SDK reference.
  - **Consistent Vault Secrets Access**: Standardized class-based extensions so vault secret helpers (`getSecrets` and `getSecret`) are reliably available across extensions.
- **Editor & Workspace Polish**:
  - **Cleaner Folded Lists**: Removed the `⋯` fold placeholder pill from collapsed list items in the Markdown editor for a cleaner writing experience.
  - **Adaptive Webview Layout**: Embedded webview tabs automatically resize and realign smoothly when opening, closing, or resizing the right sidebar.

### Fixes

- **Merge Selection Conflicts**: Fixed an issue in Settings where selecting extensions to merge tracked only the extension ID, which could cause selection collisions between extensions from different authors sharing the same ID.
- **Extension Stylesheet Collisions**: Fixed an issue where injected extension styles could overwrite one another if author or extension IDs contained special characters.
- **Clipboard & Input Focus**: Improved reliability when reading patches from the system clipboard and ensured embedded webviews release focus properly when interacting with buttons, dropdowns, and inputs in the right sidebar.

## 0.1.0-alpha.26 - 2026-11-14

### New Features

- **List Folding & Indentation Guides**:
  - **Collapsible Nested Lists**: Added interactive fold and unfold chevrons beside parent items in bulleted lists, numbered lists, and task lists across both the main editor and VaporNote. Hovering a parent item reveals the toggle, and collapsed sections remain marked with an accent-highlighted arrow and a clickable `⋯` badge to expand them again.
  - **Vertical Indentation Guides**: Added subtle vertical guide lines aligned beneath parent markers for nested list items and indented continuation lines, making multi-level outlines easier to scan at a glance.

### Improvements

- **Nested List Formatting**:
  - **Flexible Indentation Detection**: Improved list nesting so both 2-space and 4-space (or tab) indentation levels align consistently with indentation guides, without mistakenly styling horizontal rules (`---`) as list items.
  - **Refined Editor Margins**: Slightly expanded horizontal editor padding in both the main workspace and VaporNote so top-level list fold controls sit cleanly in the margin.
- **Alternative Keyboard Layout Support**:
  - **Software-Layout Shortcut Handling**: Updated shortcut recording in Settings and hotkey dispatch across the main workspace and VaporNote to respect your active software keyboard layout (such as Programmer Dvorak and other non-QWERTY layouts) rather than physical hardware key positions, automatically refreshing when your layout changes or the app regains focus.

### Fixes

- **Keyboard Shortcuts & Modifier Keys**:
  - **Reliable Option/Alt & Shift Shortcuts**: Fixed an issue where `Alt`/`Option` combinations that output accented characters or dead keys—as well as `Shift` combinations on number or top-row punctuation keys—could fail to record or trigger the intended shortcut.
- **Modal & Palette Transitions**:
  - **Seamless Backdrop Continuity**: Prevented the dimmed background overlay from briefly flashing or disappearing when an action transitions directly into another dialog—such as opening Settings from the Command Palette or confirming a selection in the Quick Switcher, Heading Switcher, or input/confirmation prompts.
  - **Clean Dismissal & Focus Restoration**: Ensured keyboard focus returns smoothly to your active editor or workspace when an action completes without opening another modal, while keeping Escape, Cancel, and clicking outside a dialog closing immediately.

## 0.1.0-alpha.25 - 2026-11-13

### Improvements

- **VaporNote OS-Wide Floating Performance**:
  - **Instant Window Transitions**: Eliminated macOS window animation lag and container opacity fade delays when showing, hiding, minimizing, resizing, or toggling fullscreen for the floating VaporNote window and its quick-action modals.
  - **Reliable Editor Focus on Summon**: Triggering your global VaporNote shortcut while the window is already open in the background now brings it forward and places keyboard focus directly inside the note editor so you can start typing immediately.

- **VaporNote Viewport & Editing Continuity**:
  - **Scroll & Cursor Preservation**: Minimizing and restoring VaporNote now remembers your exact scroll position, cursor placement, and text selection across Markdown tabs instead of resetting the editor view.

- **Hotkey & Shortcut Recording**:
  - **Improved macOS Option-Key Support**: Upgraded shortcut capture to recognize physical keys when holding `Option` (`Alt`) on macOS, making combinations like `Option+Space`, `Option+Letter`, `Option+Number`, and `Option+Punctuation` work seamlessly instead of registering alternate symbols or non-breaking spaces.

### Fixes

- **VaporNote Opacity & Visibility Glitches**:
  - **Hidden Opacity Protection**: Fixed an issue where adjusting VaporNote opacity settings while the floating window was hidden could inadvertently affect its hidden state, and ensured the configured opacity is cleanly applied upon restore or position reset.
  - **Independent Window Hiding**: Hiding VaporNote in OS-wide floating mode now reliably remembers its last position and dimensions without interfering with the main Mirage Editor window.
- **Invalid Shortcut Protection**:
  - **Modifier & Dead-Key Filtering**: Prevented incomplete modifier presses, dead keys, and unconvertible special characters from being saved as broken global shortcuts.

## 0.1.0-alpha.24 - 2026-11-13

### New Features

- **GitHub Account Integration**:
  - **In-App Device Authorization**: Connect your GitHub account directly from the Extensions tab in Settings without manually generating personal access tokens.
  - **Streamlined Activation Flow**: Starting the connection automatically copies your one-time activation code to the clipboard, displays a persistent reminder toast, and opens the GitHub verification page right inside a workspace Web Viewer tab.
  - **Account Status Bar**: View your connected GitHub username and avatar at the top of the Extensions panel, with one-click disconnect support.

- **One-Click Extension Publishing Wizard**:
  - **Publish Local Extensions**: Local extensions now feature a **Publish** button to package and submit your work directly to the Mirage community registry.
  - **AI-Assisted Pre-Flight Review**: Uses Gemini to inspect your extension code and suggest an appropriate semantic version bump, catalog card summary, search keywords, capability tags, and a formatted `README.md` with a live Preview/Edit toggle.
  - **Local Metadata Sync**: Save generated updates directly to your local `manifest.json` and `README.md` before publishing.
  - **Automated GitHub Dispatch**: Automatically configures your target repository (Collection or Standalone), commits extension files, creates a tagged GitHub Release with attached assets, and opens a Pull Request to the community catalog with real-time step-by-step progress tracking.
  - **Version Compatibility Gate**: Verifies you are running the latest version of Mirage Editor before publishing, offering a one-click shortcut to the latest release page if an update is required.

- **AI Security Audit for Community Extensions**:
  - **Pre-Install Code Inspection**: Click the new **Audit** button on any extension in the Explore Catalog to inspect its source code with Gemini before installing.
  - **Detailed Security Report**: Displays an overall Risk Rating (`LOW`, `MEDIUM`, or `HIGH`), a plain-English summary of what the extension does, vault access scope, detected external network destinations, and specific warnings—with an option to install directly after reviewing.

- **Extension Integrity & Security Killswitch**:
  - **SHA-256 Verification**: Community extensions are now downloaded in memory and verified against catalog-verified SHA-256 hashes before any files are written to your vault.
  - **Remote Security Blocklist**: Automatically checks the community blocklist on startup and prevents revoked or malicious extensions from loading, notifying you immediately if a conflict is detected.

### Improvements

- **Explore Catalog Browsing & Filtering**:
  - **Sorting Controls**: Sort community extensions by **Top Downloads**, **Recently Added**, **Recently Updated**, or alphabetically (**A–Z**).
  - **Capability Filtering**: Filter the catalog by **Vault-Only**, **Network**, **Audio**, or **Status Bar** capabilities.
  - **Richer Extension Cards**: Cards now display download counts and updated capability badges (including Network and Terminal indicators), while matching single-character search tokens more accurately.
  - **Local Catalog Caching**: Catalog data is now cached locally in your vault for faster loading and more reliable browsing.
- **Release Asset Downloads**: Remote extensions with tagged releases now install directly from verified GitHub Release assets.
- **Settings Modal Layout**: Expanded the Settings modal dimensions slightly to better accommodate the Extensions publishing and auditing workflows.

### Fixes

- **Safe Extension Rollback**: Failed downloads or SHA-256 integrity mismatches during an extension update now abort cleanly without overwriting or corrupting your existing working installation.
- **Misleading Web Viewer Notifications**: Fixed an issue where opening release links from modals inside a Web Viewer tab could display an unrelated "Google AI Studio" toast notification.
- **Vault Settings & Listener Cleanup**: Fixed Settings loading to properly read the active vault's configuration and ensured GitHub authentication listeners are cleanly removed when closing the Settings modal.

## 0.1.0-alpha.23 - 2026-11-10

### New Features

- **Real-Time Workspace & VaporNote Synchronization**:
  - **Live Bidirectional Delta Sync**: Edits made to a note in the main editor or inside the floating VaporNote window now synchronize instantly between all active tabs in real time without waiting for manual saves or file reloads.
  - **Echo-Free Cursor Preservation**: Remote edits merge smoothly in the background without resetting cursor locations or creating echoing update loops.

- **Embedded Google AI Studio Extension Workflow**:
  - **Integrated Workspace Web Tab**: Launching Google AI Studio from the extension synthesis modal now opens directly inside an editor web tab rather than kicking out to an external browser window.
  - **Automated Clipboard Hand-off**: Automatically copies the synthesized extension prompt to your clipboard and notifies you upon tab launch for immediate pasting.

### Improvements

- **Typing Performance on Large Documents**:
  - **Deferred Save Extraction**: The auto-save system now defers full-text document string reads until typing stops, eliminating keystroke latency and memory overhead while typing in long notes.

- **Extension Studio & Remixing UI**:
  - **Interactive Action Cards**: Replaced standard buttons with distinct, themed action cards featuring clear descriptions, visual feedback, and directional indicators.
  - **Precise Token Estimation**: Prompt token estimates in the Combine dock and Remix modal are now measured directly against the fully generated prompt payload for accurate context-window planning.
  - **Simplified Catalog Search**: Streamlined the community extensions view by removing redundant type filters to focus on fast, unified search across all extensions.

- **Quick Switcher & Command Palette**:
  - **Instant Initial Render**: Command lists and synchronous search items now render immediately upon invocation, removing initial delay when opening the palette.
  - **Decluttered Interface**: Simplified header icons and badges for a cleaner, distraction-free search layout.

### Fixes

- **Cross-Platform Path Resolution**:
  - **Multi-Tab File Matching**: Fixed an issue where open tabs or VaporNote instances failed to match the active document due to Windows path separators, leading dot notations, or path casing variations.

## 0.1.0-alpha.22 - 2026-11-10

### New Features

- **Unified Extensions System**:
  - **Single Cohesive Platform**: Replaces separate "Plugins" and "Scripts" workflows with a unified extension model located under `.mirage-editor/extensions/`, supporting both full-fledged plugins and lightweight automation scripts.
  - **Environment & Secrets Manager**: A dedicated settings panel to securely store API keys and environment variables (accessible via `secrets` in your extension code) and register background startup hooks that execute when opening a vault.
  - **Remote Update Tracking**: The extension catalog now monitors remote hash versions, providing a single-click **Update** button when newer versions of installed community extensions become available.

- **Window Layering & Overlay Priority**:
  - **Terminal Stacking Control**: Added a new configuration option to choose whether the floating Terminal stays layered above or below VaporNote when both overlays are active simultaneously.

### Improvements

- **Quick Switcher**:
  - **Asynchronous Search & Infinite Scrolling**: File search now streams results asynchronously in paginated batches, ensuring immediate keyboard responsiveness and smooth scrolling even in large vaults with tens of thousands of files.
  - **Dynamic Pagination via Keyboard**: Pressing the down arrow past the bottom of the current list automatically requests the next batch of search results without interrupting your navigation flow.
  - **Live Search Metrics**: An updated badge displays both current page results and total vault matches for your active query and prefix rules.
  - **Instant Cache & Debounce**: Search input now features micro-debouncing and memory caching, eliminating UI stutter while typing.

- **Settings Interface**:
  - **Collapsible Two-Level Sidebar**: Reorganized settings navigation into collapsible groups (*Workspace*, *Core Features*, and *Extensions*) that remember their folded or expanded state across sessions.
  - **Core Features Overview**: Added a central settings hub summarizing built-in research tools (Web Viewer, VaporNote, Progress Planner, Quick Switcher, and AirSketch) with quick navigation shortcuts.
  - **Interactive Extension File Chips**: Files belonging to an extension (`main.js`, `styles.css`, `manifest.json`) are displayed as clickable chips that jump directly into the editor for instant inspection and editing.
  - **Simplified Extension Creation & Forking**: Streamlined the creation flow for custom tools into personal `local/` workspaces, and updated the "Fork to Local" action to protect community extensions from being overwritten during updates.

### Fixes

- **Quick Switcher Query Synchronization**:
  - **Stale Result Prevention**: Implemented query ID checks to drop slow, out-of-order asynchronous search responses when you rapidly backspace or change your search term.

- **Overlay Stacking Sync**:
  - **Layering Retention on Focus**: Switching focus to the terminal or updating configuration settings immediately updates window depth orders, preventing floating views from being trapped underneath other surfaces.

## 0.1.0-alpha.21 - 2026-11-7

### New Features

- **Unified Extensions Manager**:
  - **Installed & Explore Tabs**: Consolidated plugins and scripts under a single, streamlined "Extensions" interface in Settings, making it easy to manage existing add-ons or browse the online community catalog.
  - **One-Click Installation**: Install community-authored plugins and automation scripts directly from the Explore catalog with zero build steps or manual downloading required.
  - **Fork to User Workspace**: Decouple any community extension into your personal `user/` extensions folder with a single click, allowing you to freely modify its code without risking community updates overwriting your changes.
  - **AI Remix & Synthesis Suite**: Multi-select existing extensions to merge their code into unified context bundles. Features real-time token estimation, one-click copying for LLM assistants (Claude, ChatGPT, Google AI Studio), and direct exports to the integrated terminal with pre-scaffolded `PROMPT.md` files.
  - **Built-in Extension Scaffolding**: Create new zero-build plugins or single-file scripts instantly via a "+ New Extension" modal, automatically creating starter code templates and opening them directly in the editor.

- **Plugin Setting Sliders**:
  - **Interactive Range Controls**: Plugin developers can now configure smooth slider inputs with custom minimums, maximums, and steps, complete with real-time numeric value feedback.

- **Terminal Directory Launcher**:
  - **Open Directly to Folder**: Launch a new shell tab inside the built-in terminal targeting specific vault or extension directories automatically.

### Improvements

- **Command Palette**:
  - **Authorship & Provenance Labels**: Automated scripts registered in the Command Palette now clearly indicate their origin (e.g., `User script` vs. `@author • Community script`) alongside configured hotkeys.

- **Settings Organization**:
  - **Restructured Navigation**: Cleaned up the Settings sidebar into dedicated categories—*General*, *Extensions*, *Core Features*, and dynamic *Installed Plugins*.
  - **Integrated Webview Shortcuts**: Moved Webview Domain Shortcuts directly into the Web Viewer settings panel for a more cohesive configuration experience.
  - **Clickable Extension File Chips**: Each installed extension card displays interactive chips for files like `main.js` and `styles.css`, letting you open code directly in the editor for instant inspection.

- **Toast Notifications**:
  - **In-Place Updates**: Reusable notification alerts now update existing toast text, status styles, and dimensions dynamically without spawning duplicate popups or flickering.

### Fixes

- **Web Viewer & Popup Detection**:
  - **Reliable Tab Opening for Login Links**: Replaced brittle domain whitelists with request-based window feature detection. Standard navigation links on services like Google, GitHub, Okta, and Speedpay now consistently open as workspace tabs, reserving floating popup windows strictly for explicit dialogs like payment flows and OAuth authorization windows.

- **Plugin Lifecycle & Style Isolation**:
  - **Clean Style Tag Cleanup**: Resolved issues where reloading or removing custom plugins could leave orphaned `<style>` tags in the workspace, ensuring changes take effect cleanly and immediately without restarting the app.

## 0.1.0-alpha.20 - 2026-11-5

### New Features

- **Floating Terminal**:
  - **Multi-Tab Shell Sessions**: Run multiple independent terminal tabs side-by-side within the same floating window. Create new tabs with the `+` button, by double-clicking empty tab bar space, or using `Cmd/Ctrl + T`. Close tabs with `Cmd/Ctrl + W`.
  - **Intuitive Tab Navigation**: Quickly switch between terminal tabs using `Cmd/Ctrl + Shift + ]` / `[` or `Cmd/Ctrl + 1–9`.
  - **Custom Tab Renaming**: Double-click any tab title to rename it. Native text editing shortcuts (like `Cmd/Ctrl + A`) stay scoped cleanly to the rename input without interfering with your shell session.
  - **Live Drag-and-Drop Reordering**: Rearrange terminal tabs seamlessly on the fly by dragging them across the tab bar.
  - **Focus Mode**: Dim and blur the workspace background with a dedicated Focus button or the command palette (`Terminal: Toggle Focus Mode`), isolating your active shell session for distraction-free command-line work. Clicking anywhere outside the window exits Focus Mode.

- **VaporNote**:
  - **Live Drag-and-Drop Reordering**: Reorder scratchpad and web tabs dynamically with smooth pointer drag-and-drop matching the main workspace experience.

### Improvements

- **Floating Terminal**:
  - **Centered Window Placement**: Recenter or open the floating terminal with auto-calculated horizontal and vertical centering tailored to your current display dimensions.
  - **Refined Scrollbar & Viewport Gutter**: Replaced hidden scrollbars with a custom scrollbar column and reserved margin so output text never overlaps the scroll gutter.
  - **Command Palette Commands**: Added quick commands to launch a new terminal tab or toggle focus mode from anywhere in the app.

- **Web Browser & Authentication Popups**:
  - **Expanded OAuth, SSO & Payment Support**: Added streamlined popup support for Okta, Speedpay, Western Union, SAML endpoints, Apple ID, Discord, GitHub, Auth0, Ping Identity, PayPal, and Stripe.
  - **Responsive Popup Dimensions**: Popup windows now automatically respect target dimensions requested by services rather than forcing a rigid window size.
  - **Seamless Window Positioning**: Auth and payment popups open centered over the main app, floating reliably over fullscreen spaces without disrupting your desktop layout.
  - **Preserved Form Submissions (POST Requests)**: Links and redirects that pass form data (POST bodies) and referrer headers now open correctly in new tabs without dropping session parameters.
  - **Clean Chrome User-Agent**: Synchronized webview network requests with a clean Chrome user-agent string to prevent login rejections on Google Accounts and sensitive SSO portals.

- **VaporNote**:
  - **Streamlined Navigation Buttons**: Browser-type tabs in VaporNote now update their Back and Forward buttons reliably as you navigate between pages.
 
### Fixes

- **Floating Terminal**:
  - **Shortcut Isolation**: Fixed an issue where editor shortcuts or shell signals would collide during text editing and tab renaming.
  - **Automatic Session Recovery**: If the shell process in your last remaining terminal tab exits, a fresh shell session automatically restarts without requiring a window reload.
  - **Buffer Preservation**: Passing through keystrokes like `Ctrl + C` preserves native UNIX interrupt (`SIGINT`) behavior without unintentionally triggering GUI clipboard events.

- **VaporNote**:
  - **Accidental Dismissal**: Removed the `Escape` shortcut that could unexpectedly minimize VaporNote while writing notes or interacting with inputs.
  - **Navigation State Sync**: Resolved navigation history synchronization issues when navigating backward or forward in embedded web views.

- **Web Viewer**:
  - **Background Throttling**: Disabled aggressive background throttling on browser tabs and popups, preventing stalled two-factor authentication prompts and interrupted payment flows when the window is in the background.

## 0.1.0-alpha.19 - 2026-11-4

### New Features

- **Universal Tab History & Navigation**:
  - **Cross-Type History Stack**: Workspace tabs now maintain a unified history stack across all content types. You can seamlessly navigate back and forth between Markdown notes, Web pages, and PDF documents within the same tab without losing your place.
  - **Editor Navigation Header**: Markdown note tabs now feature a top navigation bar with Back and Forward buttons alongside the active document path.
  - **Universal Shortcuts**: Standardized `Cmd+[` (Go Back) and `Cmd+]` (Go Forward) across the entire application—working consistently in Markdown notes, Web views, PDF files, and VaporNote.
  - **Dynamic Button States**: Back and Forward buttons across note headers, web toolbars, and PDF viewports now automatically enable or disable to visually reflect available history.

- **Native Spaces (Workspace Tab Groups)**:
  - **Seamless Core Integration**: Tab Groups have been upgraded from an optional plugin into a core workspace capability ("Spaces"), offering instant, zero-latency workspace switching.
  - **Live In-Memory State**: Switching spaces now preserves live webviews and tab states in memory, eliminating tab reloads, lost form inputs, and reset scroll positions.
  - **Status Bar Space Switcher**: A new status bar indicator displays your current space with one-click access to switch between workspaces.
  - **Dedicated Spaces Commands**: Manage multi-project setups effortlessly using the Command Palette to switch (`Cmd+Shift+P`), create, rename, delete, and move tabs between spaces.

- **PDF Navigation Toolbar**:
  - **Toolbar Navigation Controls**: Added dedicated Back and Forward buttons directly inside the PDF reader toolbar for smooth navigation through document links and precision anchors.

### Improvements

- **Interactive Frontmatter Links**:
  - **In-App URL Opening**: Clicking web links in YAML frontmatter properties now opens them directly within your workspace rather than launching an external browser.
  - **Modifier Key Support**: Holding `Cmd` (or `Ctrl`) or clicking with the middle mouse button opens frontmatter links into an adjacent tab, while standard clicks open them directly in the current tab.

- **VaporNote Navigation & Workflow**:
  - **Unified Vapor Tab History**: VaporNote tabs now track internal history across notes, web links, images, and PDFs, supporting full back-and-forward traversal.
  - **Intuitive Tab Insertion**: Opening a new tab now places it immediately adjacent to your active tab instead of appending it to the far end of the tab bar.

- **Workspace Persistence & Restoration**:
  - **History Restoration**: Restoring previously closed tabs (`Cmd+Shift+T`) now fully restores their complete history stacks.
  - **Layout Split Retention**: Horizontal and vertical multi-pane split layouts are now reliably preserved across space changes and application restarts.

- **Streamlined Settings**:
  - **Built-in Core Modules**: Core features are now permanently built-in, decluttering the Settings panel so you can focus on Community Plugins, Shortcuts, and customization.

### Fixes

- **Window & View Management**:
  - **Prevented Stray Popups**: External link requests triggered from webviews are now safely captured and routed into standard workspace tabs instead of opening unexpected blank windows.
  - **Eliminated Ghost Views**: Fixed tab teardown handling to ensure hidden WebContentsViews and PDF views are completely detached and concealed, preventing visual overlaps and background resource leaks.

- **Notification Cleanup**:
  - **Silent Vault Startup**: Suppressed redundant "Folder Opened" notifications when launching directly into an existing vault.
  - **Reduced Progress Planner Alerts**: Eliminated duplicate cache notifications on startup when tasks and goals are already indexed.

- **Progress Planner Task Parsing**:
  - **Cleaner Task Titles**: Streamlined priority parsing to strictly target `#high`, `#medium`, and `#low` tags, eliminating legacy clutter from task titles and frontmatter blocks.

## 0.1.0-alpha.18 - 2026-11-3

### New Features

- **Task Board & List View**:
  - **Kanban Board Mode**: Visualize your tasks across dedicated columns for High Priority, Medium Priority, Low Priority, No Priority, and Completed items.
  - **Compact List Table Mode**: Scan and manage tasks in a structured tabular view with columns for completion status, priority, task title, origin file, and note shortcuts.
  - **Comprehensive Filtering & Search**: Instantaneously filter tasks by completion state (Active, All, Completed), priority level, and source document, or search across task titles and note paths in real time.
  - **Keyboard Shortcut & Command**: Open the new Board & List view anytime using `Cmd+Shift+L` or through the command palette (`Open Task List & Board View`).
  - **Smooth Infinite Scrolling**: Built-in chunked rendering keeps scrolling fluid and responsive across vaults with large volumes of tasks.

### Improvements

- **Progress Dashboard Node Inspector**:
  - **Hierarchical Subtask Tree**: Subtasks are now organized using a preorder tree hierarchy with visual indentation, keeping nested tasks grouped under their respective parents.
  - **Ghosted Context Parents**: When applying priority filters in the inspector, parent items without the selected priority remain visible in a dimmed state (`▾`) so you never lose the structural context of nested items.
  - **Inline Task Actions**: Toggle task completion or change task priorities directly inside the inspector sidebar without having to open the note in the editor.
  - **Hide Completed Filter**: Added a toggle to hide completed subtasks in the inspector sidebar, saving your preference across sessions.
  - **Resizable Sidebar**: Freely adjust the inspector sidebar width between 260px and 800px with a new draggable resizer handle; widths are automatically remembered.
  - **Cross-Note Origin Badges**: Subtasks referenced from other notes now display origin badges (e.g., `from Daily`) to clarify where tasks are sourced.
  - **Persistent Inspector Selection**: Selecting a node on the dashboard graph now persists cleanly even when the graph canvas re-renders.

- **Priority Tagging & Frontmatter Handling**:
  - **Clean Priority Tags**: Migrated priority syntax to clean, standard tags (`#high`, `#medium`, `#low`), automatically stripping them from display titles to keep task labels readable.
  - **Frontmatter Tag Prioritization**: Note-level priority is now strictly driven by frontmatter `tags`, preventing priority tags written in the body text or checkboxes from incorrectly overriding file-level goals.
  - **Frontmatter Tag Formats**: Setting a note's priority now seamlessly updates standard YAML tags (inline lists, multi-line arrays, or single values) and cleans up legacy `impact:` keys.

### Fixes

- **Task Linking & Hierarchy**:
  - **Cleaner Subtask Creation**: Adding subtasks beneath parent items now links cleanly to the parent note (`[[Note]]`) without inserting messy block anchors (such as `^tsk-xxxx`) into your markdown files.
  - **Cross-File Checkbox Isolation**: Fixed an issue where tasks referencing checkboxes in different markdown files could attempt invalid cross-file block inheritance; tasks now reliably attach directly to the target document.
 
## 0.1.0-alpha.17 - 2026-10-30

### Improvements

- **Decluttered Goal Canvas (Progress Planner)**:
  - **Cleaner Hierarchy by Default**: Checkbox subtasks are now hidden on the goal graph canvas by default, keeping the visualizer clean and focused on high-level goals and project relationships.
  - **"Show subtasks on canvas" Toggle**: Added a toggle in the Dashboard view settings panel so you can easily show or hide individual checkbox tasks on demand.
  - **Saved Preference**: Your canvas subtask visibility preference is automatically saved and remembered across sessions.

## 0.1.0-alpha.16 - 2026-10-21

### New Features

- **Web History Navigation Shortcuts (`Cmd/Ctrl+[` and `Cmd/Ctrl+]`)**:
  - Added dedicated navigation commands to move backward (`Cmd/Ctrl+[`) and forward (`Cmd/Ctrl+]`) through your browsing history, as well as a quick reload shortcut (`Cmd/Ctrl+R`).
  - Navigation commands automatically target either the active workspace web tab or your active VaporNote web tab based on focus.
- **Full Web Navigation History Preservation**:
  - Reopening closed web tabs (`Cmd/Ctrl+Shift+T`) or restoring your workspace on launch now restores your full backward/forward navigation history stack, allowing you to seamlessly navigate back to prior pages.
- **VaporNote In-Editor List Formatting & Search**:
  - Added native list-toggling shortcuts directly into VaporNote Markdown notes:
    - **Bullet List**: `Cmd/Ctrl+Shift+8`
    - **Numbered List**: `Cmd/Ctrl+Shift+7`
    - **Checkbox List**: `Cmd/Ctrl+Shift+C`
    - **Find in Note**: `Cmd/Ctrl+F`

### Improvements

- **Native Text Navigation Preserved in Web Viewer**:
  - Web search bars and text inputs now preserve standard text editing shortcuts (`Cmd+Left` to jump to line start, `Cmd+Right` to jump to line end, and `Cmd+Shift+Left/Right` to highlight text). Tab navigation is now strictly bound to `Cmd+Option+Left/Right`, preventing conflicts while typing.
- **Native macOS Full-Screen Toggle (`Cmd+Ctrl+F`)**:
  - Added support for the standard macOS full-screen toggle (`Cmd+Ctrl+F`) across the main window, embedded Web Views, and VaporNote.
- **Robust Terminal Clipboard & Input Handling**:
  - Overhauled clipboard event handling in the floating terminal for faster, more dependable copying (`Cmd+C`), pasting (`Cmd+V`), selecting all (`Cmd+A`), and screen clearing (`Cmd+K`) via both hotkeys and the right-click context menu.
- **Universal Shift-Symbol Shortcut Mapping**:
  - Improved keyboard chord parsing across operating systems so shifted number keys (such as `*` for `Shift+8` or `&` for `Shift+7`) reliably trigger their assigned shortcuts regardless of keyboard layout.

### Fixes

- **VaporNote Shortcut Target Desync**:
  - Fixed an issue where triggering list formatting or search commands while working in VaporNote could mistakenly execute against the background editor tab rather than the active VaporNote note.
- **Browser Address Bar Focus Capture**:
  - Fixed an issue where embedded web views could intercept and swallow `Cmd+L`, preventing the address bar from being focused via keyboard shortcut.

## 0.1.0-alpha.15 - 2026-10-20

### New Features

- **Default Location for New Notes**:
  - Added a new setting under **General Settings** allowing you to customize where new notes are saved when clicking unresolved internal links:
    - **Vault root**: Saves all new notes at the top level of your vault.
    - **Same folder as active note**: Creates the new note alongside the file you are currently editing.
    - **Custom folder**: Automatically routes all newly created notes into a designated folder (such as `Inbox` or `Notes`).
- **Visual Unresolved Wikilinks**:
  - Internal links pointing to notes or attachments that do not yet exist are now displayed with a distinct muted opacity (50%), hover styling, and a tooltip indicator (*"does not exist"*). Once the target note is created, links instantly update to full opacity across all open tabs.
- **Clean Document Creation**:
  - Creating notes via unresolved wikilinks or in VaporNote now initializes clean, blank documents rather than automatically injecting forced `# Heading` titles at the top of the file.

### Improvements

- **High-Speed Link Resolution & Duplicate Disambiguation**:
  - **Negative Link Caching**: Implemented in-memory negative caching for missing links, eliminating filesystem traversal and typing lag in large vaults with hundreds of unresolved wikilinks.
  - **Intelligent Proximity Routing**: When multiple notes share the same name across different folders, links automatically resolve to the file residing in the same directory as the active note.
  - **Automatic Collision Disambiguation**: If creating a new note creates a filename conflict with an existing note elsewhere in your vault, Mirage Editor automatically updates existing references across the vault into path-qualified links (e.g., `[[Projects/Summary|Summary]]`), ensuring your existing backlinks never break or misroute.
  - **Pre-Indexed Attachments**: Media assets, PDFs, images, and audio files are now pre-indexed into memory alongside Markdown notes for near-instant link and embed resolution.
- **Native Application Menu & Universal `Cmd/Ctrl+W`**:
  - Added a native system application menu bar (`File`, `Edit`, `View`, `Window`).
  - Pressing `Cmd/Ctrl+W` now cleanly dismisses open modals (such as Settings or Quick Switcher) and integrates with the native application menu to close active tabs across both the main workspace and VaporNote.
- **Seamless Focus Handoff Between Web and Markdown Tabs**:
  - Switching between embedded web/PDF tabs and Markdown documents or custom views (such as Progress Planner Agenda) now immediately releases webview focus, ensuring keyboard events and shortcuts work without requiring extra mouse clicks.

### Fixes

- **Empty Workspace Collapse on Last Tab Close**:
  - Fixed an issue where closing the final open tab in the workspace could detach the pane and leave the window completely blank. The workspace now automatically preserves a clean, active editor leaf ready for use.
- **Note Titles Containing Dots**:
  - Fixed an issue where note titles with periods (such as `[[Dr. Jekyll and Mr. Hyde]]`) were misidentified as non-markdown file extensions, which prevented the target note from resolving correctly.

## 0.1.0-alpha.14 - 2026-10-18

### Added

- **iCloud Calendar Integration (CalDAV Sync)**:
  - **Native Apple Calendar Sync**: Connect your iCloud account using an App-Specific Password to display your Apple Calendars directly alongside your Markdown tasks in the Progress Planner Agenda view.
  - **Auto-Discovery & Calendar Colors**: Automatically discovers all personal and shared calendars associated with your Apple ID, preserving their native calendar colors and event names.
  - **Background & Manual Syncing**: Events sync automatically in the background on a configurable interval (defaulting to 15 minutes). Added a **🔄 Sync** button directly to the Agenda view navigation bar and a Command Palette shortcut (**Progress: Sync iCloud Calendar (CalDAV)**) for instant on-demand updates.
  - **Rich Event Inspector**: Clicking an iCloud event displays full location info, descriptions, and recurring schedule details, along with a one-click button to open iCloud Calendar in a dedicated Web Viewer tab.
- **Calendar & Source Multi-Select Filter**:
  - Added an interactive **🗓️ Calendars** dropdown menu to the Agenda navigation bar.
  - Easily toggle individual iCloud calendars or local Markdown tasks on and off, with convenient **All** and **None** quick actions. Your selected filter preferences are saved and remembered automatically across app restarts.

### Changed

- **Intelligent Wikilink Resolution for Attachments & PDFs**:
  - Wikilinks pointing to non-markdown files (such as `[[diagram.png]]` or `[[paper.pdf]]`) now resolve automatically across the vault. The cache searches relative note folders, dedicated `- Attachments` directories, and the vault root without requiring manual full path references.
- **Enhanced PDF Anchor Navigation & Tab Reuse**:
  - Clicking a PDF anchor link (e.g. `[[manual.pdf#p=4&pt=200,300]]` or `[[manual.pdf#p=4]]`) now detects and focuses existing open PDF tabs across all split panes instead of opening duplicate viewer tabs.
  - Page-only anchor references (without point coordinates) now gracefully center and focus on the target page.
- **Persistent Agenda Mode & Scroll Position Memory**:
  - Your preferred Agenda view mode (**Week** vs. **Month**) now persists across sessions and tab reloads.
  - The weekly schedule grid now remembers your exact vertical scroll position when switching between workspace tabs, eliminating jumpy resets. Clicking the **Today** button smoothly recenters the timeline to the current hour.
- **Refined Agenda Timeline Styling**:
  - Upgraded the weekly timeline with custom-styled scrollbars and visual cloud badges (`☁️`) to clearly differentiate external calendar events from local vault tasks.

### Fixed

- **PDF Anchor Link Loading Races**:
  - Fixed an issue where clicking a PDF anchor link from a Markdown note while the PDF viewer was still initializing would fail to scroll to the target coordinates. Navigations are now safely queued and executed once page canvases mount.
- **Attachment Wikilink Extension Corruption**:
  - Fixed a bug where non-markdown targets could mistakenly have `.md` appended during link normalization, breaking wikilinks to PDFs and media files.
- **Daily Recurring CalDAV Events**:
  - Fixed an issue where daily recurring events (`FREQ=DAILY`) from calendar feeds failed to display on subsequent dates following their initial start date.

## 0.1.0-alpha.13 - 2026-10-15

### Added

- **Clear Web Viewer Cache & Cookies**:
  - **Browsing Data Purge**: Added a new **Browsing Data & Cache** section in Web Viewer settings along with a dedicated Command Palette action (**Web Viewer: Clear Web Viewer Cache & Data**).
  - **Full Session Reset**: Easily wipe all cached files, cookies, network resolver entries, and storage data across browsing sessions with a single click.

### Changed

- **Expanded Website & Retail Compatibility**:
  - **Native Browser Request Handling**: Stopped mutating request headers on general web traffic and removed custom browser overrides to preserve native HTTP/2 framing, resolving compatibility issues and access errors across retail, banking, and other third-party sites.
  - **Consistent Browser User-Agent & Client Hints**: Replaced per-session User-Agent overrides with a clean Chromium User-Agent fallback so native `Sec-CH-UA` client hints and `navigator.userAgentData` stay aligned with the underlying engine (while preserving Electron's User-Agent on Google OAuth hosts and aligning brand hints where needed for SSO portals).
  - **Standardized Security Headers**: Preserved native Content Security Policies (CSP) and cookie-handling headers, preventing layout breakage and authentication failures on complex web applications.
- **CSP-Resistant VaporNote Transparency**:
  - Migrated VaporNote web translucency to native stylesheet injection. The opacity slider now applies smoothly and reliably across all websites, including sites with strict Content Security Policies (such as Reddit and Google).

### Fixed

- **Main Workspace Web Tab Opacity Leak**:
  - Fixed an issue where opacity adjustments in VaporNote could occasionally bleed into and dim web tabs open in the primary workspace. Workspace tabs now strictly maintain full opacity.
- **VaporNote PDF Backdrop Opacity**:
  - Fixed an issue where PDF tabs inside VaporNote initialized with a solid background color, preventing them from fading uniformly when using the opacity slider.

## 0.1.0-alpha.12 - 2026-10-13

### Added

- **Dedicated OAuth & Single Sign-On (SSO) Popups**:
  - **Isolated Login Windows**: Third-party authentication dialogs (Google, Apple, GitHub, Discord, Microsoft, etc.) now open inside dedicated, centered modal popup windows rather than hijacking your active tab or failing to load.
  - **Quick Cancellation**: Added a floating close button (✕) and full keyboard support (`Escape` or `Cmd/Ctrl+W`) to quickly dismiss login dialogs without interrupting your browsing session.
- **In-App Web Error & Offline Pages**:
  - Replaced blank screens and silent failures with a custom, dark-themed error page (*"This site can’t be reached"*) whenever a page fails to load due to connection loss, DNS errors, or server timeouts.
  - Features clear diagnostic details and an interactive **Try Again** button that preserves and retries your intended destination URL once your connection is restored.
- **"Open in Default Browser" Button & Command**:
  - Added an external browser button directly into the navigation bar of both the main Web Viewer and VaporNote web tabs.
  - Registered a new Command Palette action (**Web Viewer: Open in Default Browser**) to quickly hand off the current webpage to your system's default browser (Safari, Chrome, Firefox, etc.).

### Changed

- **Improved Google Sign-In Compatibility**:
  - Updated authentication request handling to align browser User-Agent metadata with native Chromium client hints (`Sec-CH-UA`), resolving Google sign-in rejections (*"This browser or app may not be secure"*).
  - Added automatic recovery that clears rejected sign-in session data (`accounts.google.com` cookies and local storage) when an account verification error occurs, preventing stuck login loops.
- **Accurate Surface Routing for Search & Quick Switcher**:
  - Opening links or searching via the Quick Switcher and Smart Web Search now reliably targets your main editor window whenever VaporNote is minimized or hidden, preventing tabs from quietly opening in background surfaces.

### Fixed

- **VaporNote Focus Theft on App Launch**:
  - Fixed an issue where VaporNote's background startup routine could steal keyboard focus away from the main workspace when launching Mirage Editor.
- **Error Page URL Recovery on Reload**:
  - Fixed an issue where clicking the reload button after a failed page load would attempt to reload the offline error page rather than retrying the actual target website.
- **URL Bar Integrity on Failed Navigation**:
  - Fixed an issue where failed navigation attempts could overwrite the address bar with raw error page data URLs.

## 0.1.0-alpha.11 - 2026-10-09

### Added

- **In-Vault Community Plugins System**:
  - **Zero-Build Plugin Architecture**: You can now create and run custom plugins directly within your vault (`.mirage-editor/plugins/`) using standard JavaScript, CSS, and JSON—no external build tools, Node installations, or bundlers required.
  - **One-Click Plugin Scaffolding**: Added a new **Community Plugins** section in Settings where you can instantly scaffold a new plugin. Mirage Editor automatically generates starter `main.js`, `manifest.json`, and `styles.css` files.
  - **Live Hot Reloading**: Mirage Editor actively watches plugin directories. Modifying and saving plugin code or styles immediately hot-reloads the plugin and updates the interface in real time.
  - **In-App Code Editing**: Installed plugins display direct file chips (`✎ main.js`, `✎ styles.css`, etc.) in Settings. Clicking any chip opens the file in Mirage Editor for instant editing.
  - **Dynamic Plugin Settings Tabs**: Plugins can register custom settings tabs and persistent data storage (`data.json`), which seamlessly appear in the Settings sidebar under a dedicated **Installed Plugins** section.
- **Dedicated Code & Config File Editor**:
  - Opening non-Markdown code or configuration files (`.js`, `.ts`, `.json`, `.css`, `.py`, `.sh`, `.yaml`, `.toml`, etc.) now launches a purpose-built code editing environment.
  - Features line number gutters, monospace typography, 2-space tab indentation, and lightweight syntax highlighting for keywords, strings, numbers, and comments.
- **Seamless Raw YAML Frontmatter Editing**:
  - Added a clickable **✎ Edit raw** action to note Properties headers, allowing you to instantly switch from the visual properties card to raw text YAML editing.
  - The editor automatically collapses raw YAML back into the visual Properties card as soon as your cursor navigates back down into the note body.

### Changed

- **Task Auto-Dating & Source Note Provenance (Progress Planner)**:
  - **Auto-Append Completion Date**: Added a Progress Planner setting to automatically stamp tasks with their completion date (`✅ YYYY-MM-DD`) when marked complete. Unchecking a task cleanly removes the date stamp.
  - **Auto-Append Source Note Link**: Added an option to automatically append a wikilink to the active note (`[[Note Name]]`) upon completion, preserving task provenance when copying or archiving tasks across files.

### Fixed

- **Frontmatter Deletion & Boundary Corruption**:
  - Fixed an issue where pressing `Backspace` at the top of a note body or using `Cmd/Ctrl+A` to select all text would delete into hidden frontmatter and corrupt note metadata. Deletions and selections are now strictly clamped to the note body.
- **Cursor Glitch on Note Open**:
  - Fixed a bug where opening a note placed the initial cursor at position `0` (above the properties widget). Cursors now land directly on the first line of the note body.
- **Task Block Anchor Invalidation**:
  - Fixed a bug where completing tasks with block references (e.g., `^task-123`) appended timestamps to the end of the line and broke the block syntax. Completion stamps are now inserted before the anchor.

## 0.1.0-alpha.10 - 2026-10-08

### Added

- **Terminal Context Menu & Native Shortcuts**:
  - **Native Context Menu**: Right-clicking anywhere inside the floating terminal now opens a context menu with quick actions for Copy, Paste, Select All, and Clear Buffer.
  - **Standard Terminal Shortcuts**: Added native keyboard shortcut support for `Cmd+C` (copy selection), `Cmd+V` (paste clipboard), `Cmd+A` (select all), and `Cmd+K` (clear screen and buffer). Shell signals such as `Ctrl+C` (SIGINT) remain untouched, while general app hotkeys continue to forward smoothly to the main workspace.
- **Interactive Input Prompts**:
  - Added an integrated, asynchronous input dialog system (`app.prompt`) that allows plugins, scripts, and commands to request text input via a clean modal popup with full keyboard navigation (Enter to submit, Escape to cancel).
- **Web Viewer Automation Bridge**:
  - Introduced background APIs allowing automation tools and notifier scripts to inspect active web tabs across both the main workspace and VaporNote, with support for running client-side JavaScript evaluations safely inside embedded pages.

### Changed

- **Intelligent "Close Active Tab" (`Cmd/Ctrl+W`)**:
  - Registered tab closing as a first-class app command that dynamically detects focus: pressing `Cmd/Ctrl+W` while interacting with VaporNote closes the active VaporNote tab, while pressing it in the editor closes the active workspace tab.
- **Terminal Selection Contrast & Stacking**:
  - Overhauled selection rendering in the terminal. Selected text is now stacked above the highlight layer with high-contrast colors, ensuring highlighted commands and log outputs remain sharp and readable.
- **VaporNote Focus Retention**:
  - Switching between web/PDF tabs and Markdown notes in VaporNote now automatically restores keyboard focus directly to the editor, eliminating the need to click into the note before typing.
- **Modal Dismissal Safety**:
  - Modal input dialogs now cleanly dispatch cancellation events when dismissed via Escape or backdrop clicks, preventing hanging actions or unintended trigger events in the command palette.

### Fixed

- **Terminal Text Selection Occlusion**:
  - Fixed an issue where selection highlight boxes in the terminal could render on top of the text layer, obscuring the characters underneath.
- **Cross-Surface Shortcut Routing**:
  - Fixed an issue where pressing `Cmd/Ctrl+W` could fail to register or close the wrong surface when transitioning focus between VaporNote and the primary editor window.

## 0.1.0-alpha.9 - 2026-10-07

### Added

- **Sidebar File & Folder Context Menu**:
  - **Move to Trash**: Right-clicking any file or folder in the sidebar now lets you safely move it to your system Trash (macOS) or Recycle Bin (Windows).
  - **Reveal in File Manager**: Added a native "Reveal in Finder" / "Show in File Manager" option to quickly jump to any note or asset in your operating system's file browser.
  - **Smart Cleanup**: Trashing a file or folder automatically closes any open editor tabs referencing it across both the main workspace and VaporNote, keeping your workspace clean.
- **Custom Stable Scrollbar for Markdown**:
  - **Overhauled Scroll Ergonomics**: Replaced inconsistent native browser scrollbars with a custom, fluid scrollbar designed specifically for the Markdown editor.
  - **Edge Snapping**: Dragging the scrollbar thumb to the extreme top or bottom edge now cleanly snaps the viewport to the absolute beginning or end of your document in a single, smooth drag.
  - **Dynamic Layout Sync**: The scrollbar automatically recalibrates its size and position as images load, math blocks (KaTeX) render, headings fold, or tabs switch—eliminating jumpy scroll behavior in long notes.
  - **Jump-Free Dragging**: Clicking and dragging the thumb preserves your relative cursor offset, preventing unexpected position shifts when grabbing the scrollbar.

### Changed

- **Google Sign-In Support in Web Viewer**:
  - Enhanced network request headers during Google authentication (`accounts.google.com`). This resolves the *"This browser or app may not be secure"* block, allowing seamless login to Google accounts and services directly inside Web Viewer tabs.
- **Trash-Aware "Reopen Closed Tab"**:
  - Reopening closed tabs (`Cmd/Ctrl+Shift+T`) now checks whether files still exist on disk. Any notes or folders that were moved to the trash or deleted externally are skipped automatically rather than failing to load.
  - Moving a note to the trash immediately purges it from your closed tab history.
- **Safer Document Autosave**:
  - The editor now verifies that a note still exists in the vault before saving background changes, preventing trashed or deleted files from being accidentally recreated by lingering editor buffers.
- **Folder Change Detection**:
  - Improved real-time vault file watching to actively monitor folder creation and removal, ensuring the sidebar stays synchronized when directories are moved or altered outside the app.

### Fixed

- **Eliminated Scrollbar Jumps on Tab Switching**:
  - Fixed an issue where switching between workspace tabs or unhiding VaporNote could cause editor scroll positions to misalign before the layout finished rendering.
- **Prevented Ghost Tab Restoration**:
  - Fixed an issue where pressing the reopen tab shortcut after deleting files could restore broken, empty editor panes.

## 0.1.0-alpha.8 - 2026-10-06

### Added
- **Smart Hotkey Conflict Prevention**:
  - **Collision Protection**: Assigning a shortcut that is already in use will no longer silently overwrite your existing command. Both commands now retain the shortcut, but execution is safely paused to prevent unintended actions until the conflict is resolved.
  - **Visual Conflict Badges**: The Hotkeys settings panel now highlights overlapping shortcuts with a warning banner and inline `⚠️ Conflict (Disabled)` badges.
  - **Helpful Alerts**: If you press a shortcut that has multiple assigned commands, a notification will pop up explaining which commands are conflicting so you can easily update them.
### Changed
- **Seamless VaporNote Opacity**:
  - Web and PDF tabs inside VaporNote now fade uniformly alongside the rest of the window when adjusting the opacity slider. Newly opened web tabs also inherit your current transparency level immediately.
- **Reliable Notification Popups**:
  - Notification popups will no longer get clipped or cut off when resizing the app window or switching in and out of fullscreen mode.
  - Repeated alerts with the same message (such as duplicate hotkey warnings) will now refresh cleanly in place instead of cluttering your screen with duplicate cards.
- **Cleaner Command Palette**:
  - Streamlined command subtitles in the palette by removing redundant labels, keeping the focus entirely on the command names and shortcut hints.
### Fixed
- **VaporNote Tab Overlap on Drag/Resize**:
  - Fixed an issue where switching from a Web or PDF tab to a Markdown or image note could cause the hidden web view to pop back into view when moving or resizing the VaporNote window.

## 0.1.0-alpha.7 - 2026-10-05

### Added

- **Isolated WebContentsView PDF Architecture**:
  - **Process & RAM Isolation**: Migrated the PDF viewer from an in-renderer DOM custom view to isolated `WebContentsView` instances across both the main workspace and VaporNote. Tab destruction now completely disposes of guest views and immediately releases physical memory back to the OS.
  - **LRU Canvas Caching**: Implemented a Least-Recently-Used (LRU) canvas eviction policy limiting high-DPI rendered canvases in GPU memory (capped at 18 pages). Off-screen canvases are unloaded dynamically while preserving the underlying text selection layer.
  - **Native Chromium Find in Page (`Cmd/Ctrl+F`)**: Added a floating search bar integrated with Chromium’s native `findInPage` engine, featuring active match ordinal counters (e.g., `3/12`), next/previous result navigation, and full keyboard navigation.
  - **Draggable Anchor Relocation**: Hold `Cmd` or `Ctrl` while dragging any anchor pin marker across a PDF page to interactively reposition it; updated coordinates are automatically written back to referencing Markdown notes across the vault.
- **VaporNote Multi-Format Tabs (PDF & Image Viewer)**:
  - **Isolated PDF Tabs in VaporNote**: Opened PDFs now render inside dedicated VaporNote tabs with full support for dark mode inversion, anchor drawers, and page navigation.
  - **Integrated Image Viewer**: Added native image tab rendering for common image formats (`.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.svg`, etc.), featuring click-to-zoom toggling between container-fit and natural dimensions, image context menu support, and missing file fallback states.
  - **Intelligent Wikilink Routing**: Wikilinks opened within VaporNote now parse target file extensions to automatically route into Markdown, PDF, or image tabs.
- **Universal Quick Switcher Search**:
  - Enhanced the Quick Switcher to index all files within the vault (including PDFs and images) alongside cached Markdown documents, allowing non-text assets to be searched and opened directly from the palette.

### Changed

- **Element-Anchored PDF Zoom**: Overhauled zooming algorithms to lock to cursor percentage coordinates on the active page shell, completely eliminating CSS gap drift and layout jumps during step and pinch zooming.
- **Inertia-Safe Pinch Zoom**: Trackpad pinch-to-zoom is now strictly bound to `Ctrl + Wheel` (excluding `Meta`), preventing accidental inertia and gesture-based over-zooming.
- **Vault File Listing API**: Updated `Vault.listFiles` and `Vault.listFilesAsync` to accept empty filter arrays or wildcard `*` patterns to retrieve all vault files regardless of extension.
- **Unified PDF Shortcut Forwarding**: Implemented input event interception inside isolated PDF views to transparently forward global workspace shortcuts, tab navigation chords, and tab closure (`Cmd/Ctrl+W`).
- **VaporNote State & Bounds Management**: Refactored VaporNote window management logic to handle drag deltas, edge resizing, state persistence, and bounds synchronization seamlessly across minimized, normal, and fullscreen states.

### Fixed

- **PDF Memory Retention**: Resolved memory leaks on tab closure by properly aborting active render tasks, destroying PDF.js worker instances, and unhooking resize observers.
- **Multi-Tab WebContentsView Clipping**: Fixed visibility state transitions in VaporNote and split panes to ensure underlying WebContentsViews are cleanly hidden or restored when switching between Markdown, Image, PDF, and Web tabs.
- **PDF Anchor Link Navigation**: Fixed a timing issue when navigating directly to PDF coordinates from Markdown wikilinks by coordinating bounds rendering with anchor beacon triggers.

## 0.1.0-alpha.6 - 2026-10-04

### Added

- **AirSketch Plugin**: Complete live bidirectional sketching and stylus drawing companion for iPad, tablets, and external devices:
  - **Embedded Local Server & Private Pairing**: Built-in HTTP server with Server-Sent Events (SSE) broadcasting, local network URL sharing, optional private security token authentication, and configurable port settings.
  - **Touch & Stylus-Optimized Canvas**: High-performance tablet canvas distinguishing Apple Pencil/stylus from finger input, enabling seamless palm rejection, finger panning, and pinch-to-zoom.
  - **Comprehensive Drawing Toolset**: Includes Pen, Eraser, Text, Marquee Box Select, Freeform Lasso Select, Hand/Pan tool, Fill toggle, and parametric vector Shapes (rectangles, squares, circles, ellipses, lines, and directional arrows).
  - **Non-Destructive SVG Architecture**: Drawings are serialized into clean, standard SVGs embedded with JSON state metadata (`data-state`), allowing drawings to render natively as images while maintaining full vector editability.
  - **Bidirectional Markdown Integration**: Run the `Create and Embed New Drawing at Cursor` command to generate an SVG drawing directly into your active note. Holding `Cmd` or `Ctrl` while clicking any embedded drawing in Markdown instantly loads that file onto the connected iPad.
- **Web Viewer Suite (Video Enhancer, Ad Blocker & Incognito Mode)**:
  - **Video Enhancer (YouTube & TikTok)**: Injected playback controls featuring keyboard shortcuts: `D` / `S` for variable speed stepping (0.1x), `R` to toggle/reset playback speed, `H` to hide player chrome, and `F` for seamless in-window pseudo-fullscreen without window detachment. Includes a floating speed badge overlay.
  - **Integrated Ad Blocker**: Network-level blocking of ad tracking domains combined with client-side cosmetic filter injection and automatic 16x accelerated video ad skipping on YouTube.
  - **Incognito Browsing Mode**: Optional ephemeral in-memory browsing session (`incognito-web`) that prevents caching of cookies, logins, and session history across tabs.
- **Script Runner Core Plugin**:
  - Migrated custom user script management into a modular core plugin (`script-runner`).
  - Automatically watches the vault for changes to `.js` files to reload automation scripts in real time.
  - Added dedicated commands and desktop notification feedback for reload and execution errors.

### Changed

- **PDF Selectable Text Layer**: Implemented a native PDF.js text layer overlay across all pages, enabling precise text selection, cursor highlighting, and clipboard copying.
- **PDF Hyperlinks & Document Destinations**: Added interactive annotation link handling for PDFs. External URLs automatically open in an adjacent Web Viewer tab within the current split pane, while internal references navigate directly to the target destination page.
- **PDF Direct Page Jump & Indicator**: Introduced a numeric `[ Page ] of Total` toolbar control supporting direct page entry on `Enter` alongside instant, non-animated page jumping.
- **Live Cursor-Anchored PDF Zoom**: Added interactive mouse-wheel and pinch zooming anchored to the cursor position, utilizing instant GPU layout scaling debounced before high-resolution rasterization.
- **Unified Address Bar Navigation (`Cmd/Ctrl+L`)**: Global address bar shortcut now contextually focuses and selects URL text in either the active split workspace webview or VaporNote depending on surface focus.
- **VaporNote Refinements**:
  - Updated default window opacity to 1.0 (opaque) and streamlined background styles.
  - Enabled right-click context menu handling on the URL input.
  - Relaxed tab deduplication constraints so duplicate web queries and URLs can be opened across multiple tabs.
  - Search queries now format dynamically in tab titles (e.g., `query - Search`).
- **Dynamic Settings Modal Navigation**: The settings sidebar now dynamically reflects enabled core plugins, displaying dedicated configuration tabs for User Scripts and AirSketch only when active.
- **Automated Config Migrations**: Updated configuration schema versioning (`configVersion: 4`) with automatic migrations to register newly introduced core plugins (`script-runner` and `airsketch`).

### Fixed

- **PDF.js Worker & Document Destruction**: Fixed an error caused by calling the deprecated `pdfDoc.destroy()` method by adopting proper `loadingTask.destroy()` and `cleanup()` lifecycle routines to prevent memory leaks and orphaned worker processes.
- **PDF Viewport Coordinate Deprecation**: Replaced deprecated `convertToViewportRectangle` coordinate calls with safe viewport affine transformation matrix calculations.
- **Modal Mounting Flicker**: Eliminated a visual flash and layout pop during modal rendering by maintaining `visibility: hidden` until the stage DOM layout is prepared.
- **VaporNote CSS Path Resolution**: Fixed broken relative asset paths in `vapornote.html` pointing to core main, workspace, and KaTeX stylesheets.
- **Live Preview Checkbox Sizing**: Added explicit width, height, and SVG fill/stroke constraints to checkbox widgets to prevent checkmark paths from rendering as large filled shapes if stylesheet rules fail to apply.
- **Split Pane Bounds Desync on Fullscreen Exit**: Added a bound resynchronization handler (`wcv:restore-bounds`) ensuring webviews restore their exact split pane positions after exiting in-window video fullscreen.

## 0.1.0-alpha.5 - 2026-10-03

### Added
- **PDF Anchor Plugin**: Precision spatial PDF reading and deep-linking suite natively integrated into the workspace via PDF.js:
  - **Precision Spatial Anchors**: Link exact two-dimensional coordinates on any PDF page using normalized `pt=x,y` syntax (`[[document.pdf#p=3&pt=420,680]]`). Includes instant cursor drop (`Cmd+Shift+P`), interactive crosshair placement, and automatic wikilink copying to the clipboard.
  - **Interactive On-Page Pins & Proximity Clustering**: Visual pill badges anchored directly over PDF pages. Closely grouped annotations (within 3% proximity) automatically collapse into clustered count badges.
  - **Drag-to-Relocate Link Syncing**: Hold `Cmd` or `Ctrl` while dragging any anchor pin on the canvas to reposition it. Mirage automatically finds and updates the coordinate references across all citing Markdown notes in your vault.
  - **Zotero-Style Slide-Out Drawer**: A collapsible panel listing all vault citations grouped by page number, featuring instant real-time search across note titles, cited snippets, and page numbers.
  - **Chalkboard Dark Mode**: High-contrast, inverted dark reading mode (`Alt+D`) tailored for reading light PDFs in dark environments.
  - **Glowing Ripple Beacon**: Navigating to an anchor or creating a new pin triggers an animated, 2-second glowing ripple beacon over the exact target coordinates.
  - **Non-Blocking Streaming Resolution**: Backlink indexing scans notes in background micro-batches (30 files/tick), maintaining a fluid 60 FPS even across vaults with thousands of citations. Includes per-tab job cancellation and automatic memory eviction upon tab close.
- **Split-Pane Multi-Webview Support**: Rewrote `WebContentsView` lifecycle management to support true multi-pane browsing. You can now tile independent browser tabs side-by-side across split leaves without panes hiding or hijacking visibility from one another.

### Changed
- **Co-Located Plugin Architecture**: Restructured plugins (`terminal`, `vapornote`, `quickSwitcher`, `progressPlanner`, and `pdfAnchor`) into self-contained directory modules. The build pipeline now automatically bundles scripts and mirrors co-located HTML and CSS assets directly to `dist/plugins/`.
- **Deep-Link Wikilink Routing**: Wikilinks targeting PDF pages and coordinates (`#p=X&pt=X,Y`) are now intercepted vault-wide, opening the PDF custom view, scrolling smoothly to the point, and pulsing the coordinate beacon.
- **Automated Config Migrations**: Introduced schema versioning (`configVersion: 2`) to the app configuration. Automatically injects newly introduced core plugins into existing installations without overriding user-disabled plugin preferences.
- **Virtualized PDF Canvas Rendering**: PDF page rendering is now driven by an `IntersectionObserver` with upfront viewport dimension reservation, eliminating layout jumping and vertical flex squashing during fast scrolling.
- **Pixel-Snapped Webview Bounds**: Rounded all WebContentsView bounds to exact integer coordinates, eliminating subpixel layout blurriness in high-DPI split views.

### Fixed
- **Split Pane Webview Occlusion**: Fixed an issue where switching tabs in one split pane broadcasted a global hide signal, causing active browser views in adjacent leaves to disappear.
- **Inactive Tab Display Overrides**: Removed conflicting `!important` CSS rules from `.webview-holder`, ensuring `.hidden` correctly suppresses inactive webview tabs across split leaves.
- **Orphaned WebContents Destruction**: Fixed an issue where recreating existing webview tabs could leave duplicate, orphaned `WebContentsView` instances attached to the main window.
- **Plugin Stage Bundle Paths**: Fixed broken asset and stage bundle paths for Terminal and VaporNote overlays following the co-located plugin reorganization.

## 0.1.0-alpha.4 - 2026-10-02

### Added
- **Progress Planner Plugin**: A comprehensive project, goal, and task management suite integrated into the workspace:
  - **Goals Graph Dashboard**: An interactive, force-directed canvas that visualizes relationships between high-level goals, projects, and subtasks. Features sunflower-spiral child placement, topological leveling, directed arrowheads, impact level color coding (high, medium, low), and sub-tree frontier expansion (`⋯N`) and folding (`⌃`).
  - **Agenda Calendar View**: Week and month views for time-scheduled and recurring tasks (`RRULE`). Features a 24-hour time grid, real-time "now" indicator line, drag-and-drop rescheduling with 15-minute snapping, and an overdue task inspector.
  - **Active Task Tracking**: Pin any checkbox task line directly to the status bar chip (`⚡ Active: ...`). Automatically tracks task text, auto-clears when checked off, and opens the note directly in VaporNote on click.
  - **Task Notifications & Chimes**: Automated reminder service that checks due times, plays a synthesized audio chime via the Web Audio API, and delivers system notifications.
  - **Assign Date, Time & Recurrence Modal**: A quick-input modal featuring high-contrast native pickers for assigning due dates, times, and recurrence rules to markdown checkbox items.
- **Global Vault Search & Tag Explorer**: Full text search across all notes in the vault with direct line jumping, alongside a dedicated tag browser that ranks tags by frequency and allows instant vault-wide tag filtering.
- **Native Full-Width Status Bar**: Added a permanent bottom status bar to anchor workspace indicators, plugin status chips, and active task tracking.
- **Interactive Markdown Tag Pills**: Inline `#tags` in the Live Preview editor now render as interactive badge pills that initiate a vault-wide tag search with a single click.
- **Dynamic Tab Reordering & Split-to-Leaf Dragging**: Drag tabs horizontally within the tab bar for smooth, live reordering, or drag a tab down into edge drop zones (top, bottom, left, right) to split panes and move tabs seamlessly.
- **Custom View Tab Framework**: Added an extensible view architecture allowing plugins to mount dedicated custom views (such as the Goals Graph and Agenda) with full state persistence across app restarts.

### Changed
- **Redesigned Web Viewer Chrome**: Modernized the in-app browser header with a dark pill address bar, SSL lock indicator, and custom minimalist navigation controls, removing native OS button styling.
- **Fast O(1) Wikilink Resolution**: Rebuilt link and backlink resolution with exact path and basename index maps, substantially accelerating link clicks and graph parsing in large vaults.
- **Asynchronous Chunked Cache Loading**: Vault cache disk reads now process in non-blocking batches of 2,500 entries, preventing UI stuttering and thread locking on startup.
- **Multi-Line YAML Frontmatter Support**: Frontmatter parsing now natively supports multi-line YAML lists, array syntax, booleans, and list-style aliases.
- **Software Layout-Aware Shortcuts**: Keyboard chord dispatching now strictly adheres to the active software keyboard layout (such as Dvorak or Colemak) instead of physical hardware key codes.
- **Hub Node Collapsing**: Graph nodes with a large number of children automatically collapse lower-impact subtasks into informative `+N` badges to keep dense project graphs legible.
- **Streamlined Indexing Notifications**: Progress notifications are now suppressed during small background updates, displaying toast notifications only when re-indexing large batches of notes.
- **Quick Switcher Locale Formatting**: Search result badges and vault item totals in Quick Switcher modals now format large numbers with locale digit separators.

### Fixed
- **Sidebar Scrollbar Bleed**: Fixed an issue where the file tree scrollbar thumb remained visible on the left window edge when the sidebar was collapsed.
- **Plugin Toggle Persistence**: Resolved a bug where disabled core plugins could re-enable themselves on application restart.
- **URL Bar Out-of-Sync State**: Fixed the browser address bar failing to reflect the current URL when pages redirected or changed titles dynamically.
- **Chromium Window Reload Interception**: Prevented native browser reload events from refreshing the entire application window, properly delegating the command to workspace actions.

## 0.1.0-alpha.3 - 2026-10-02

### Added
- **VaporNote Companion (`Alt + M`)**: A dedicated floating, translucent, multi-tab companion window for side-by-side note taking and web browsing. Features an opacity slider, 8-directional edge resizing, fullscreen toggle (`Alt + F`), and full state persistence across restarts.
- **Quick Switcher Plugin (`Cmd + O`)**: A redesigned quick switcher engine supporting search prefixes, note aliases (`↪ Alias`), token highlighting, extension badges, and instant note creation (`Cmd + Shift + Enter`).
- **Heading Switcher (`Cmd + Shift + H`)**: Quickly jump between sections in the current note. Features visual hierarchy bullets based on heading level (`#` to `######`), live match counts, and `Tab` to cycle between search results.
- **Focus Address Bar (`Cmd + L`)**: Quickly jump directly into the active browser tab's address bar to enter a new URL or search query.
- **URL Bar Context Menu**: Added a right-click context menu to browser URL bars supporting native Cut, Copy, Paste, and Select All actions.

### Changed
- **Modal Layering Above Web Views**: Moved Tab Groups prompts (create, switch, delete space) to the dedicated top-level modal stage, ensuring modals never get hidden behind active webviews.
- **VaporNote Tab Shortcuts**: Added full keyboard navigation to VaporNote tabs—cycle tabs with `Cmd + Option + Left / Right`, close tabs with `Cmd + W`, and restore recently closed tabs with `Cmd + Shift + T`.
- **Quick Switcher Prefix Rules**: Configure custom folder scopes, excluded extensions, and default destination folders per symbol prefix directly in Settings -> Quick Switcher.
- **VaporNote Minimize Options**: Added an **Invisible Minimize** setting to hide VaporNote completely (0% opacity) rather than collapsing into a 36×36px floating restore icon.
- **Checked Task Styling**: Checked task items (`- [x]`) now cleanly dim to muted grey without intrusive strikethroughs, maintaining markdown readability.
- **Dedicated Webpage Reload (`Cmd + R`)**: Rebound and isolated browser page reloads so they can be remapped independently in Settings -> Hotkeys without interfering with the editor window.

### Fixed
- **Embedded Web Compatibility**: Fixed rendering issues for sites that previously refused to load inside embedded workspace tabs. *(Superseded in `0.1.0-alpha.13`, which preserves native browser security headers.)*
- **Window Close Glitch (`Cmd + W`)**: Resolved an issue where pressing `Cmd + W` on an empty tab state or inside an overlay could close the main application window.
- **Modal Click Dead Zones**: Fixed modal bounds lingering after closing, which previously blocked clicks from reaching underlying workspace tabs.
- **Cross-Surface File Sync**: Edits made to Markdown notes inside VaporNote now immediately sync to open tabs in the main workspace and update the global file cache in real time.

## 0.1.0-alpha.2 - 2026-09-30

### Added
- **Web Viewer Plugin**: The in-app browser is now a dedicated core plugin with full search engine customization.
- **Smart Web Search (`Cmd + Shift + S`)**: Quickly search the web or jump to a URL from anywhere using a fast overlay prompt.
- **Configurable Search Engines**: Choose your default search engine in Settings (Google, DuckDuckGo, Bing, Brave, Ecosia, Kagi, or a custom search URL).
- **Customizable Start Page**: Set a default home page for new browser tabs (`Cmd + Shift + N`), or leave it set to your default search provider.
- **In-Tab Web Inspector**: Added a DevTools button (`🛠`) directly in the web navigation bar to inspect web pages with a single click.

### Changed
- **Recent Commands in Palette**: The Command Palette (`Cmd + P`) now remembers what you use most and pins your recently executed commands to the top.
- **Smart Hotkey Rebinding**: Assigning an existing shortcut to a new command now automatically clears the old binding instead of throwing a conflict error.
- **Better Link Handling**: Links set to open in a new window now open directly as adjacent tabs in your workspace instead of being blocked.
- **Cleaner Shortcut Labels**: Hotkeys throughout menus and the Command Palette now display clear, platform-native symbols (`Cmd`, `Opt`, `Ctrl`, `Shift`).
- **Smoother Pane Resizing**: Eliminated white flashes and unnecessary repaints when resizing or switching between web tabs.
- **Terminal Shortcut Cleanup**: Removed the default `Cmd + R` shortcut from the floating terminal to prevent conflicts with standard browser reloads.

### Fixed
- **Google Sheets Stability**: Fixed frequent crashes, blank screens, and formula calculation freezes when working inside Google Sheets and complex web apps.
- **Web Account Logins**: Fixed compatibility issues with third-party authentication and sign-in services inside embedded browser tabs.
- **DevTools Reload Glitch**: Pressing `Cmd + R` while inside the Developer Tools console no longer reloads the entire editor window.
- **Tab Focus Glitch**: Fixed an issue where switching between web tabs could occasionally cause the view to flicker or get stuck in a focus loop.

## 0.1.0-alpha.1 - 2026-09-29

### Added
- **CodeMirror 6 Live Preview**:
  - Interactive markdown rendering (headings, checkboxes, lists, images).
  - Offline, zero-flicker LaTeX math formulas powered natively by KaTeX.
  - Interactive wiki backlinks using `[[Note Name|Alias]]` syntax with bidirectional tracking.
  - Frontmatter cards with an interactive inline property editor.
- **Multi-Pane Workspace & Native Web Browser**:
  - 4-directional split panes (Top, Bottom, Left, Right).
  - Native WebBrowser tabs (`WebContentsView`) directly inside workspace panes.
  - Dynamic layout sync to preserve pane layouts, active tabs, and scroll positions across sessions.
- **Floating Background Terminal**:
  - Main-process native PTY session via `node-pty`.
  - Floats above notes/tabs with 8-direction resizing and zero repainting.
- **Workspace Spaces & Tab Groups**:
  - Virtual tab spaces (`Default`, `Work`, `Research`) switchable via fuzzy search (`Cmd + Shift + P`).
- **In-Memory File Encryption (`.mdenc`)**:
  - AES-256-GCM encryption with PBKDF2 (210,000 iterations). Plaintext is never written unencrypted to disk.
- **Vault Configuration & Quick Restart**:
  - Per-vault configuration stored at `<vault>/.mirage-editor/config.json`.
  - Sub-100ms cold start indexing via two-phase stat scanning.
  - Quick app restart via `Cmd + Shift + Alt + R` (preserves macOS fullscreen mode).
