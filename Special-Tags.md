# Special Tags

- [Special Tags](#special-tags)
  - [Overview](#overview)
  - [@tags](#tags)
  - [@udt/nnn](#udtnnn)
  - [data\_format=json](#data_formatjson)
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

**Protocols:** AB EIP (ControlLogix, CompactLogix, Micro800, Omron NJ/NX)

```
name=@tags
name=Program:MainProgram.@tags
```

This special tag retrieves the tag listing from the PLC.  `@tags` lists the controller tags; `Program:X.@tags` lists the tags of program `X` (Logix only).  Omron has no programs: its `@tags` lists the user variables and then the system variables.

After a successful read, the tag data buffer contains a packed array of tag descriptors, one per tag, and `elem_count` / `ElemCount` is the number of descriptors.  Each descriptor is:

| Bytes | Field |
|---|---|
| 4 | instance ID |
| 2 | type: bit 15 structure, bit 12 system, bits 13-14 the number of dimensions, low 12 bits the UDT ID of a structure, low 8 bits the CIP type code of an atomic type |
| 2 | element size in bytes |
| 12 | three array dimensions, 4 bytes each |
| 2 | name length |
| n | name, no terminating byte |

Omron listings are built in this same layout, and Omron system variables carry the system bit.

To get the listing as JSON instead, see [data_format=json](#data_formatjson).  The `list_tags_cip` tool in the source repository prints every tag and UDT in a PLC this way.

---

## @udt/nnn

**Protocols:** AB EIP (ControlLogix, CompactLogix, Omron NJ/NX)

```
name=@udt/42
```

This special tag retrieves a User Defined Type (UDT) definition from the PLC, where `nnn` is the integer instance ID of the UDT.  After a successful read, the tag data buffer contains the UDT descriptor: field names, field types, offsets, and array dimensions.

UDT instance IDs can be discovered from the type information returned by `@tags`.  Field name strings within the payload are nul-terminated C strings with no count word.

To get the definition as JSON instead, see [data_format=json](#data_formatjson).

---

## data_format=json

**Protocols:** AB EIP (ControlLogix, CompactLogix, Micro800, Omron NJ/NX), `@tags` and `@udt/nnn` only

```
name=@tags&data_format=json
name=@udt/42&data_format=json
```

`data_format` / `DataFormat` is `raw` (the default, the layouts above) or `json`, in any case.  Any other value fails the create with `PLCTAG_ERR_BAD_PARAM`.  From 2.7.4 every other kind of tag, on every protocol, ignores the attribute, with a warning in the log.  The JSON is the same for every PLC type.  After a read, `plc_tag_get_size()` is the length of the JSON text, which has no terminating zero, and `elem_count` / `ElemCount` stays the number of entries.

`@tags`:

```json
{"format":"libplctag.tags","version":1,"tags":[
  {"name":"Grid","instance_id":8,"type":{"kind":"atomic","code":195,"name":"INT"},"elem_size":2,"dims":[2,3],
   "tag_string":"protocol=ab-eip&gateway=10.1.2.3&path=1,0&plc=ControlLogix&elem_count=6&name=Grid"},
  {"name":"Program:MainProgram.Count","instance_id":3,"type":{"kind":"udt","udt_id":1},"elem_size":12,"dims":[],
   "tag_string":"protocol=ab-eip&gateway=10.1.2.3&path=1,0&plc=ControlLogix&elem_count=1&name=Program:MainProgram.Count"}]}
```

The schema, `"format":"libplctag.tags"`, `"version":1`:

| Field | Type | Meaning |
|---|---|---|
| `format` | string | Always `"libplctag.tags"`. |
| `version` | integer | The schema version, `1`. |
| `tags` | array | One object per tag, in the order the PLC lists them. |
| `tags[].name` | string | The tag name, as UTF-8.  A program tag is `Program:X.Tag`. |
| `tags[].instance_id` | integer | The PLC's symbol instance ID. |
| `tags[].type` | object | The tag type: `{"kind":"atomic","code":N,"name":"DINT"}` or `{"kind":"udt","udt_id":N}`.  `name` is `null` for a code without one.  `kind` is `"system"` instead when the PLC marks the tag as a system tag; it still has `code` and `name`, or `udt_id`. |
| `tags[].elem_size` | integer | The size of one element in bytes. |
| `tags[].dims` | array of integers | The array dimensions, up to three; `[]` for a tag that is not an array. |
| `tags[].tag_string` | string | A tag string that creates a handle to the whole tag. |

A Logix BOOL array lists as type DWORD (`"code":211`) with a 4-byte element for each BOOL: a `BOOL[512]` has `"dims":[512]` and `elem_count=512` in its `tag_string`.  See [Bits and Booleans](Bits-and-Booleans).

`tag_rw2 --type=text` prints the JSON as it is on stdout, so it can be piped to a formatter such as `jq` or `python3 -m json.tool`.

- A controller `@tags` with `data_format=json` also lists every program's tags, named `Program:X.Tag`.  A program the PLC will not list is left out, with a warning in the debug log.  With `raw` it does not list programs.
- `type` is `{"kind":"udt","udt_id":N}` for a structure, or `{"kind":"atomic","code":N,"name":"DINT"}` (`name` is `null` for a code without one).  `kind` is `"system"` for either when the system bit is set.
- `tag_string` creates a handle to the whole tag: `protocol` / `Protocol`, `gateway` / `Gateway` and `path` / `Path` come from the `@tags` tag's own string, `plc` / `Plc` is the PLC type (found with Identity when it was not given), and `elem_count` / `ElemCount` is the product of the dimensions.

`@udt/nnn`:

```json
{"format":"libplctag.udt","version":1,"udt_id":1,"name":"Point","instance_size":12,"fields":[
  {"name":"x","offset":0,"type":{"kind":"atomic","code":196,"name":"DINT"}},
  {"name":"flag","offset":4,"type":{"kind":"atomic","code":193,"name":"BOOL"},"bit":3},
  {"name":"vals","offset":8,"type":{"kind":"atomic","code":195,"name":"INT"},"array":2}]}
```

A field has `"array":N` when it is an array, or `"bit":N` for a BOOL packed into a hidden byte.  A field with no name has `"name":null`.

---

## @raw

**Protocols:** AB EIP (ControlLogix, CompactLogix, Omron NJ/NX)

```
name=@raw
```

This special tag gives direct access to the CIP layer.  Write the raw CIP request bytes into the tag data buffer using the `plc_tag_set_raw_bytes()` function, then call `plc_tag_write()` to send the request.  The PLC's response is placed back into the tag data buffer and can be retrieved with `plc_tag_get_raw_bytes()`.

From version 2.7.4 an `@raw` tag's request is sent exactly as built: `allow_packing` defaults to `0` for `@raw`, so the library never wraps the request in a Multiple Service Packet (0x0A) with other requests.  Whatever the PLC answers, including a CIP error such as `0x08` (service not supported), comes back as the response bytes.  Add `&allow_packing=1` to let the library pack the request with others; the request must then be one that can go inside a Multiple Service Packet, and if the PLC refuses the whole packet the tag gets the matching error code (for example `PLCTAG_ERR_UNSUPPORTED`) instead of response bytes.  In 2.7.3 `@raw` requests were packed by default, which could make writes to a PLC without Multiple Service Packet support time out; add `&allow_packing=0` to the attribute string on 2.7.3.

**WARNING:** The `@raw` tag sends whatever bytes you provide directly to the PLC.  There is no validation.  Incorrect CIP commands can modify PLC data, disrupt connections, or cause unexpected PLC behavior.

---

## @connection

**Protocols:** AB EIP (ControlLogix, CompactLogix, Omron NJ/NX), Modbus TCP

```
name=@connection
```

The `@connection` tag monitors the lifecycle of the underlying TCP/IP session to the PLC.  It does not read or write any PLC data.  Instead it fires callback events whenever the connection state changes, allowing application code to react to connects, disconnects, and error conditions without polling.

### Creating a Connection Tag

A connection tag is created with the same attribute string used for data tags, replacing only the `name` / `Name` value.  A connection tag has no data to read or write, so from 2.7.4 the attributes that only make sense for a data tag, such as `auto_sync_read_ms` / `AutoSyncReadMs`, `destroy_tag_after_idle_sec` / `DestroyTagAfterIdleSec`, `data_format` / `DataFormat`, the byte orders and the `str_*` attributes, are ignored, with a warning in the log.  Setting one of them at runtime returns `PLCTAG_ERR_UNSUPPORTED`.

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

By default, a connection tag also fires `PLCTAG_EVENT_READ_STARTED`, `PLCTAG_EVENT_READ_COMPLETED`, `PLCTAG_EVENT_WRITE_STARTED`, and `PLCTAG_EVENT_WRITE_COMPLETED` events whenever any data tag on the same session performs an IO operation.  They mark traffic on the connection, not reads or writes of the `@connection` tag.  Set `io_events=0` in the attribute string to suppress these:

```
name=@connection&io_events=0
```

### Connection Settings

A connection tag reads and sets the settings of the connection it watches with `plc_tag_get_int_attribute()` and `plc_tag_set_int_attribute()`:

| Attribute | Protocols |
| --------- | --------- |
| `connection_status` / `ConnectionStatus` | AB EIP, Omron, Modbus TCP (read only) |
| `connection_inactivity_timeout_ms` / `ConnectionInactivityTimeoutMs` | AB EIP, Omron, Modbus TCP |
| `connection_retry_max_delay_ms` / `ConnectionRetryMaxDelayMs` | AB EIP, Omron, Modbus TCP |
| `max_requests_in_flight` / `MaxRequestsInFlight` | Modbus TCP |
| `conn_only_use_old_forward_open` / `ConnOnlyUseOldForwardOpen` | AB EIP, Omron |
| `io_events` / `IoEvents` | AB EIP, Omron, Modbus TCP (this tag only, not the connection) |

They can also be given in the connection tag's attribute string.  These are the same shared values a data tag on the connection reads and sets; see [Shared connections](Tag-String-Attributes#shared-connections).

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

The reverse also works: an `@connection` tag can be the *source* of `plc_tag_create_from_tag()`.  The new tag reuses the `@connection` tag's connection.  A `use_connected_msg` in the new tag's string that does not match that connection fails the create with `PLCTAG_ERR_BAD_PARAM`; other connection attributes there, such as `gateway`, are ignored.  For example, an `@connection` tag created with `use_connected_msg=0` on a ControlLogix has an unconnected connection, so a data tag created from it must also give `use_connected_msg=0`.

### Supported Protocols

| Protocol | Example attribute string |
|---|---|
| ControlLogix / CompactLogix | `protocol=ab-eip&gateway=192.168.1.42&path=1,0&plc=ControlLogix&name=@connection` |
| Omron NJ/NX | `protocol=ab-eip&gateway=192.168.1.42&path=18,192.168.1.42&plc=omron-njnx&name=@connection` |
| Modbus TCP | `protocol=modbus-tcp&gateway=192.168.1.42:502&path=0&name=@connection` |
