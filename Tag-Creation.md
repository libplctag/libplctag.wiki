# Tag Creation

What `plc_tag_create()` guarantees, how it fails, and how each kind of tag behaves.

## What "created" means

A created tag has been checked against the device.  Before a create reports success, the
library has connected to the PLC and read the tag once.  For most tags the buffer then holds
the PLC's current values.

There are two exceptions, described under [Special tags](#special-tags): `@raw` tags only
wait for the connection, and `@connection` tags do no I/O at all.

## Errors a create can return

Once the attribute string has parsed, a create can only fail with:

| Mode | Errors |
|---|---|
| Sync (`timeout > 0`) | the PLC's own error, or `PLCTAG_ERR_TIMEOUT` |
| Async (`timeout == 0`) | the PLC's own error |

Two other kinds of error can also occur:

- **Library errors.**  Examples are a bad attribute string or running out of memory.  These
  come straight back from `plc_tag_create()`, before any I/O, in both modes.
- **`PLCTAG_ERR_ABORT`.**  This ends a create when the app calls `plc_tag_abort()` or
  `plc_tag_shutdown()` before the create finishes.

Connection problems are never reported as a create's result:

- An async create stays `PLCTAG_STATUS_PENDING` until it has a connection and the PLC has
  answered.  The library retries refused, dropped and timed-out connections in the background.
- A sync create that never gets a connection returns `PLCTAG_ERR_TIMEOUT`.

## Retryable and final failures

| What happens during the create | Result |
|---|---|
| The read succeeds | the tag is usable |
| No connection yet, the connection drops, or a reply is lost | the create keeps waiting and the request is resent after reconnect |
| The PLC refuses the TCP connection, or the host is unreachable | the library retries; a sync create eventually returns `TIMEOUT` |
| The PLC answers with any error, e.g. tag not found, route not found, or no privilege | the create fails with that error |
| The PLC rejects the CIP connection (Forward Open), e.g. a bad route | every tag waiting on that connection fails with that error |
| The PLC refuses the CIP connection because it has no connection or size to give | the library retries; a sync create eventually returns `TIMEOUT` |
| `plc_tag_abort()` | the create fails with `PLCTAG_ERR_ABORT` |
| `plc_tag_shutdown()` | the create fails and nothing reconnects |
| A sync create's timeout expires | `PLCTAG_ERR_TIMEOUT` |

A sync create that fails returns only the error.  There is no handle, and a callback given to
`plc_tag_create_ex()` is never called.

A failed async create is final.  Every later read, write and status call on that tag returns the
same error until the app destroys the tag.  A later `plc_tag_read()` cannot bring it back.
To try again, destroy the tag and create a new one.  The connection is shared, so this costs
little.

## Async creation

The usual async pattern is to create many tags at startup, often before the PLC is reachable.
Each create returns a handle at once with status `PENDING`.  Each tag's create read goes out
once the connection comes up, and a dropped connection resends it.  To learn when a tag is
ready, the app can either:

- poll `plc_tag_status()` until it is no longer `PENDING`;
- wait for the `PLCTAG_EVENT_CREATED` callback, which carries the create's status.  The create
  read itself raises no read events.

Until the create finishes, reads and writes on the tag return `PLCTAG_ERR_BUSY`.

## Normal tags

Normal tags are data tags addressed by a name (Logix, OMRON) or a file address (PCCC).  All
of them read once at create.

| PLC | What the create read does |
|---|---|
| ControlLogix, CompactLogix, Micro800, generic CIP | learns the type and size from the PLC |
| OMRON NJ/NX | learns the type and size from the PLC |
| PLC/5, SLC 500, MicroLogix — direct, DH+ or bridged | checks that the file exists, the elements are in range and the device is that family |
| `lgx-pccc` | the same checks as PLC/5 and SLC |
| Modbus | no create read; a bad register shows up on the first read |

For PCCC tags this means:

- a missing file (e.g. `N250:0`) or an element past the end of the file fails at create;
- a `plc=` value that does not match the device fails at create;
- write-only apps still send one read per tag at create.

## Special tags

| Tag | What happens at create | What "created" means |
|---|---|---|
| `@udt/<id>` | the full read | the UDT exists and its definition is in the buffer; a bad id fails the create |
| `@identity` | the full read | the device answered, and the identity data is in the buffer |
| `@tags`, `PROGRAM:<name>.@tags` | one probe request | the symbol table exists and the program exists; the buffer is empty until the first read |
| `@raw` | waits for the connection | the connection, and so the route, is up |
| `@connection` | nothing | created at once, and works while the connection is down |
| `@version`, `@debug` and other system tags | nothing; they are local | usable at once |

Notes:

- **`@tags`** reads only one entry at create.  The full symbol walk can take hundreds of
  requests and runs again on every read, so it waits for the first `plc_tag_read()`.
- **`@raw`** has no target until the app builds a request, so the connection is all a create
  can check.
- **`@connection`** reports connection state, including "down", so it cannot depend on the
  connection being up.

See [Special Tags](https://github.com/libplctag/libplctag/wiki/Special-Tags) for how to use each one.
