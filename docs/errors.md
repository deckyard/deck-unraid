<!-- SPDX-License-Identifier: LGPL-3.0-only -->
<!-- SPDX-FileCopyrightText: Copyright (C) 2026 mplx <mplx@jennifer-lang.dev> -->

# Errors

Every failure the deck raises itself is an `unraid.UnraidError` (kind
`"unraid"`), with a message
that starts with `unraid:` and names the operation. Its `status` field holds
the HTTP status of a failed request and `codes` the GraphQL error codes, so
`lists.contains($e.codes, "FORBIDDEN")` tells a missing role apart without
reading the message. The kinds every library shares keep their kind, as a
plain `Error` with the same `unraid: <operation>:` message: a reply over its
size cap is `"limit"`, a request past its idle timeout `"timeout"`, a reply cut
short `"closed"`, a cancelled task `"cancelled"`. A server that cannot be
reached is a `net.NetError` (kind `"net"`, below).
The failures:

- a GraphQL error, with the server's message and code:
  `unraid: startContainer "abc:9f2": Forbidden resource [FORBIDDEN]`. A key
  without the role for an operation gets `FORBIDDEN`; no key or a wrong one,
  `UNAUTHENTICATED`.
- an HTTP failure: `unraid: online: HTTP 502: ...`.
- a bad argument, before anything is sent: an address with credentials, a
  query or a fragment, an unknown role, importance or VM state, an empty id,
  a negative offset or a limit below 1, a passphrase that would go over
  `http://`, an API key that would go over `http://` to another machine
  without `withPlainHttp`.

A server that cannot be reached (connection refused or reset, DNS, TLS, a
close before any answer) is not an `UnraidError`: the `http` module's
`net.NetError` (kind `"net"`) comes through unchanged, its `reason` saying
which, and `sent` false meaning the server never got the request.

The API key never appears in a message.

```jennifer
try {
    unraid.startVm($c, unraid.vmByName($c, "win11").id);
} catch (e) {
    io.printf("%s\n", $e.message);
}
```

Mutations are never retried. `withRetries` retries only queries answered 429
or 5xx.
