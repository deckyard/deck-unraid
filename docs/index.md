<!-- SPDX-License-Identifier: LGPL-3.0-only -->
<!-- SPDX-FileCopyrightText: Copyright (C) 2026 mplx <mplx@jennifer-lang.dev> -->

# @deckyard/unraid

A client for the [Unraid™ API](https://docs.unraid.net/API/), the GraphQL API
Unraid 7.2 and newer serve at `/graphql` (older releases with the Unraid
Connect plugin). `query` sends any document; typed functions cover the
system, the array and its disks, shares, parity checks, Docker™ containers,
virtual machines, notifications, logs and API keys.

The API manages what exists: it cannot create containers or virtual
machines (Unraid's web UI does that from templates) and does not move
files (use SMB or NFS).

## Conventions

Snippets assume this import and a client:

```jennifer
import "@deckyard/unraid/" as unraid;

def c as unraid.Client init unraid.withApiKey(unraid.client("tower.local"), $key);
io.printf("%s\n", unraid.version($c).unraid);
```

A `Client` is a value: the `with*` functions return a changed copy. An id
is one the API returned (`Container.id`, `Vm.id`); Unraid prefixes them with
the server's id (`abc:`) and accepts them with or without it.

Sizes follow the API: array disks and shares in kilobytes (`sizeKb`),
physical disks, containers and memory in bytes. Times are ISO 8601 strings
in UTC.

## Guides

| Page | What it covers |
|---|---|
| [Connecting](connecting.md) | API keys, plain HTTP, any query |
| [System](system.md) | server info, metrics and logs |
| [Array, disks and shares](storage.md) | the array, physical disks, shares, parity checks |
| [Containers](containers.md) | listing, restarting, logs and autostart |
| [Virtual machines](vms.md) | finding, starting and waiting for a virtual machine |
| [Notifications](notifications.md) | what the web UI shows and mails out |
| [Administration](admin.md) | API keys, plugins, flash and rclone, identity |
| [Errors](errors.md) | `UnraidError` and the error kinds |

## Requirements

Jennifer 0.29.0 or newer, default `jennifer` binary: the deck needs the
`net` capability, which `jennifer-tiny` lacks. The server needs Unraid 7.2
or newer, or the Unraid Connect plugin.

## Trademarks

Unraid™ is a trademark of Lime Technology, Inc. Docker™ is a trademark of
Docker, Inc. Other product and company names may be trademarks of their
respective owners. They are used only to identify the products this deck
works with. This deck is an independent project, not affiliated with,
sponsored or endorsed by Lime Technology, Inc. or Docker, Inc.
