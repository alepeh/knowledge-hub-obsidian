# Knowledge Hub Sync

An Obsidian plugin that turns a vault into a knowledge hub repository, on desktop and phone.

- **Sign in** with the hub's own sign-in (email code or passkey). The vault belongs to one repository.
- **Edit as usual.** Notes, `[[links]]`, properties and dropped files sync over HTTPS. No git on your device.
- **Rights come from the hub.** An owner's edits go in at once; a contributor's become a proposal an owner approves; a reader's vault follows the hub.
- **Nothing is lost.** When someone changed the same note, the hub's version stays and yours is saved beside it as `… (Konflikt <date>).md`.
- **Files** you drop into a note go to `_dateien/` and are stored by their sha256.

## Install (BRAT)

1. Install the community plugin **BRAT** and enable it.
2. BRAT → *Add beta plugin* → this repository's address.
3. Enable **Knowledge Hub Sync**, open its settings, enter the repository's full address (`https://<hub>/mcp/<repository>`) and tap **Anmelden**.

This repository holds only the built plugin. It is published from the knowledge hub's release pipeline.
