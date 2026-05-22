# Special Tags

- [Special Tags](#special-tags)
  - [Overview](#overview)
  - [@tags](#tags)
  - [@udt/nnn](#udtnnn)
  - [@raw](#raw)
  - [@connection](#connection)
    - [Creating a Connection Tag](#creating-a-connection-tag)
    - [Connection States](#connection-states)
    - [Connection Events](#connection-events)
    - [Querying Connection Status](#querying-connection-status)
    - [IO Events](#io-events)
    - [Late Join](#late-join)
    - [Creating from an Existing Tag](#creating-from-an-existing-tag)
    - [Supported Protocols](#supported-protocols)

## Overview

libplctag supports several special pseudo-tags that are created with a magic `name=` value instead of a real PLC tag name.  They follow the same lifecycle as normal tags — created with `plc_tag_create()` or `plc_tag_create_ex()` and destroyed with `plc_tag_destroy()` — but their data payloads or behaviors differ from ordinary data tags.

---

## @tags

**Protocols:** AB EIP (ControlLogix, CompactLogix, Omron NJ/NX)

```
name=@tags
```

This special tag retrieves the tag listing from a ControlLogix, CompactLogix, or Omron NJ/NX PLC.  After a successful read, the tag data buffer contains a packed array of tag descriptor structures.  Each descriptor includes the tag name, type information, and array dimensions.

The tag name strings within the payload use a variable-length format with a 2-byte count word and no terminating byte.  See [String Handling](https://github.com/libplctag/libplctag/wiki/Strings-and-String-Handling) for details.

The `list_tags_logix` example program in the source repository demonstrates how to read and decode the payload.

---

## @udt/nnn

**Protocols:** AB EIP (ControlLogix, CompactLogix, Omron NJ/NX)

```
name=@udt/42
```

This special tag retrieves a User Defined Type (UDT) definition from the PLC, where `nnn` is the integer instance ID of the UDT.  After a successful read, the tag data buffer contains the UDT descriptor: field names, field types, offsets, and array dimensions.

UDT instance IDs can be discovered from the type information returned by `@tags`.  Field name strings within the payload are nul-terminated C strings with no count word.

---

## @raw

**Protocols:** AB EIP (ControlLogix, CompactLogix, Omron NJ/NX)

```
name=@raw
```

This special tag gives direct access to the CIP layer.  Write the raw CIP request bytes into the tag data buffer using the `plc_tag_set_raw_bytes()` function, then call `plc_tag_write()` to send the request.  The PLC's response is placed back into the tag data buffer and can be retrieved with `plc_tag_get_raw_bytes()`.

**WARNING:** The `@raw` tag sends whatever bytes you provide directly to the PLC.  There is no validation.  Incorrect CIP commands can modify PLC data, disrupt connections, or cause unexpected PLC behavior.

---

## @connection

**Protocols:** AB EIP (ControlLogix, CompactLogix, Omron NJ/NX), Modbus TCP

```
name=@connection
```

The `@connection` tag monitors the lifecycle of the underlying TCP/IP session to the PLC.  It does not read or write any PLC data.  Instead it fires callback events whenever the connection state changes, allowing application code to react to connects, disconnects, and error conditions without polling.

### Creating a Connection Tag

A connection tag is created with the same attribute string used for data tags, replacing only the `name` value:

```c
int32_t conn_tag = plc_tag_create_ex(
    "protocol=ab-eip&gateway=192.168.1.42&path=1,0&plc=ControlLogix&name=@connection",
    my_callback, my_userdata, 0);
```

Using `plc_tag_create_ex()` with a callback is strongly recommended so that connection state events are not missed.

### Connection States

The connection state is represented by the `plc_tag_conn_status_t` enum:

| Constant | Value | Meaning |
|---|---|---|
| `PLCTAG_CONN_STATUS_UP` | 0 | Connected and ready for operations |
| `PLCTAG_CONN_STATUS_DOWN` | 1 | Not connected |
| `PLCTAG_CONN_STATUS_DISCONNECTING` | 2 | Disconnection in progress |
| `PLCTAG_CONN_STATUS_CONNECTING` | 3 | Connection attempt in progress |
| `PLCTAG_CONN_STATUS_IDLE_WAIT` | 4 | Waiting to reconnect after idle disconnect |
| `PLCTAG_CONN_STATUS_ERR_WAIT` | 5 | Waiting to retry after a connection error |

A typical successful connection cycle is: `DOWN` → `CONNECTING` → `UP`.  After an idle timeout: `UP` → `DISCONNECTING` → `DOWN` → `IDLE_WAIT` → `CONNECTING` → `UP`.  A failed connection attempt produces: `CONNECTING` → `DOWN` → `ERR_WAIT`.

### Connection Events

Each connection state change fires a callback event.  The event value is the connection status value plus `PLCTAG_EVENT_CONN_STATUS_OFFSET` (100):

| Event | Value | Meaning |
|---|---|---|
| `PLCTAG_EVENT_CONN_STATUS_UP` | 100 | Session is connected |
| `PLCTAG_EVENT_CONN_STATUS_DOWN` | 101 | Session is not connected |
| `PLCTAG_EVENT_CONN_STATUS_DISCONNECTING` | 102 | Session is disconnecting |
| `PLCTAG_EVENT_CONN_STATUS_CONNECTING` | 103 | Session is connecting |
| `PLCTAG_EVENT_CONN_STATUS_IDLE_WAIT` | 104 | Waiting to reconnect after idle |
| `PLCTAG_EVENT_CONN_STATUS_ERR_WAIT` | 105 | Waiting to reconnect after error |

Test for a connection event in a callback with:

```c
if (event >= PLCTAG_EVENT_CONN_STATUS_OFFSET) {
    int state = event - PLCTAG_EVENT_CONN_STATUS_OFFSET; /* plc_tag_conn_status_t */
}
```

### Querying Connection Status

The current connection state can also be read at any time without a callback:

```c
int state = plc_tag_get_int_attribute(conn_tag, "connection_status", PLCTAG_CONN_STATUS_DOWN);
```

The returned value is one of the `plc_tag_conn_status_t` constants above.

### IO Events

By default, a connection tag also fires `PLCTAG_EVENT_READ_STARTED`, `PLCTAG_EVENT_READ_COMPLETED`, `PLCTAG_EVENT_WRITE_STARTED`, and `PLCTAG_EVENT_WRITE_COMPLETED` events whenever any data tag on the same session performs an IO operation.  Set `io_events=0` in the attribute string to suppress these:

```
name=@connection&io_events=0
```

### Late Join

If the session is already connected when the connection tag is created, the tag will immediately fire a synthetic event for the current state.  Application code does not need special handling to learn the initial state — the first callback after `PLCTAG_EVENT_CREATED` will reflect whether the session was already `UP` at creation time.

### Creating from an Existing Tag

A connection tag can be created from an existing data tag using `plc_tag_create_from_tag()`.  The new tag inherits the session from the source tag without repeating the connection attributes:

```c
int32_t conn_tag = plc_tag_create_from_tag(
    existing_data_tag,
    "name=@connection",
    my_callback, my_userdata, 0);
```

This is useful when a data tag already exists and monitoring of its session is needed later.

### Supported Protocols

| Protocol | Example attribute string |
|---|---|
| ControlLogix / CompactLogix | `protocol=ab-eip&gateway=192.168.1.42&path=1,0&plc=ControlLogix&name=@connection` |
| Omron NJ/NX | `protocol=ab-eip&gateway=192.168.1.42&path=18,192.168.1.42&plc=omron-njnx&name=@connection` |
| Modbus TCP | `protocol=modbus-tcp&gateway=192.168.1.42:502&path=0&name=@connection` |
