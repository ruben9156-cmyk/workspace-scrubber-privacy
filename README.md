# Privacy policy (Workspace Scrubber)

**Date:** 1 December 2026. This policy will be updated if this changes.

**Publisher:** Andreas Hansen

**Contact email:** moniman.team+support@gmail.com

Workspace Scrubber itself collects no personal data, and everything it reads stays on your PC. The only exception is support email. If you email support, we receive your email address and message and use them only to answer you. We do not share them, and we delete them when the request is closed.

## What the app reads locally

On your PC, the app may read:

- File and folder names
- Full paths, which can include the Windows user name
- File sizes and last-modified times in the folders it knows
- Startup entries (Startup folder shortcuts, current-user and machine Run/RunOnce values, and scheduled task actions) to see whether they point to a missing file
- Process names and command lines of running processes, read locally and then filtered to known coding-agent patterns. Raw command lines are not written into findings or sent anywhere
- File contents only as needed to skip files that look like passwords, keys or tokens, or to mark them for review, and to check Git status before a worktree or checkout can be moved

It does not search system folders as cleanup sources, and it does not change registry Run keys, scheduled tasks, or other Windows settings. Quarantining a user Startup shortcut does change what runs at logon, and that needs per-item confirmation.

## Where data is stored

If you choose to move an item, it is stored in the quarantine folder at `%USERPROFILE%\Scrubber`. That folder is outside the app package. Uninstalling the app does not delete the quarantine folder.

The app writes operation logs only as quarantine manifests next to those items on your PC.

## Network

The app does not send data over the network. It does not include advertising, analytics or telemetry.

## Changes

If this policy changes, the date at the top will be updated.
