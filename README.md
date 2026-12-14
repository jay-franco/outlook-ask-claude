# Ask Claude for Outlook

Outlook add-in that puts a **Claude** group on the ribbon when you read an email:

- **Ask Claude** opens a new claude.ai chat prefilled with "Let's discuss this email." plus the email's subject and ID, so Claude can open it with the Microsoft 365 connector. Edit if you like, then press Send.
- **Email ID** opens a pane showing the email's Graph message ID (the `AAMk…` form Claude can open directly) and its internet Message-ID, with copy buttons. Paste the ID into an existing Claude chat.

## Install for yourself

1. Download the manifest: [manifest.xml](https://raw.githubusercontent.com/jay-franco/outlook-ask-claude/main/manifest.xml) (right-click → Save link as).
2. Open **[Outlook add-ins → My add-ins](https://aka.ms/olksideload)** (opens Outlook on the web).
3. Under **Custom add-ins**, choose **Add a custom add-in → Add from file** and pick `manifest.xml`.

The add-in then appears in Outlook on the web, new Outlook and classic Outlook on the same account.

If **Add from file** is missing, your tenant blocks self-installed add-ins; ask an admin to deploy it (below).

## Install for others (admin)

[M365 admin center → Integrated apps](https://admin.microsoft.com/#/Settings/IntegratedApps) → Upload custom apps → Office Add-in → upload `manifest.xml` → assign users. Can take a few hours to appear.

## Privacy

No secrets live here: the email ID never leaves Outlook except in the Claude link you open.
