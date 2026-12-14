# Email ID for Claude

Outlook add-in that shows the open email's Graph message ID (the `AAMk…` form the Microsoft 365 connector can open) and its internet Message-ID, with copy buttons and an "Ask Claude about this email" button that opens a new claude.ai chat with the prompt prefilled.

Served by GitHub Pages at https://jay-franco.github.io/outlook-ask-claude/

## Install for yourself
Outlook on the web → Get Add-ins → My add-ins → Custom add-ins → Add from file → `manifest.xml`.

## Install for others
M365 admin center → Settings → Integrated apps → Upload custom apps → Office Add-in → `manifest.xml`.

No secrets live here: the email ID never leaves Outlook except in the Claude link you open.
