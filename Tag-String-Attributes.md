# Introduction

- [Introduction](#introduction)
  - [Generic Attributes](#generic-attributes)
    - [Required Generic Attributes](#required-generic-attributes)
    - [Optional Generic Attributes](#optional-generic-attributes)
    - [Optional Generic Byte-order Attributes](#optional-generic-byte-order-attributes)
    - [Optional Generic String Attributes](#optional-generic-string-attributes)
    - [Optional Generic Auto-Sync Attributes](#optional-generic-auto-sync-attributes)
  - [AB-Specific Attributes](#ab-specific-attributes)
    - [Required AB-Specific Attributes](#required-ab-specific-attributes)
    - [Optional AB-Specific Attributes](#optional-ab-specific-attributes)
  - [Modbus-Specific Attributes](#modbus-specific-attributes)

The tag types support various attributes. **Note** that attributes (and values) are case-insensitive unless otherwise noted.It is important to get these attributes as accurate as possible.   Certain features or specializations of the protocol are turned on or off depending on the specific attributes.

**Unless specifically stated otherwise, tag attribute names and values are case-insensitive.**

Attribute names also ignore `_`: `elem_count`, `ElemCount` and `ELEM_COUNT` are the same attribute, in a tag string and in `plc_tag_get_int_attribute()` and the other attribute calls.  If one name appears twice in a tag string, in any spelling, the last value wins.  This applies to names only; values keep their `_` characters.  The tables below show each name in snake case and in camel case; either works.  With `find_or_create_tag=1`, two tag strings that differ only in how names are spelled find the same tag, while any difference in a value, or in the order of the attributes, makes a new tag.

## Generic Attributes

### Required Generic Attributes

Valid as of version **2.5.0**.

| Attribute | Value | Notes |
| --------- | ----- | ----- |
| protocol / Protocol | **Required** `ab_eip` or `ab-eip` for Allen-Bradley PLCs and `modbus-tcp` or `modbus_tcp` for Modbus TCP PLCs. | Determines the type of the PLC protocol.|

### Optional Generic Attributes

| Attribute | Value | Notes |
| --------- | ----- | ----- |
| allow_field_resize / AllowFieldResize | **Optional** 0,1 | When set allows the library to resize a tag's data buffer when a field within it changes size.  This is the case when a string is set to a different size than it was when first read.  When a resize happens, the buffer is split at the site of the field and the part before the field is not changed.  The part after the field does not have changed contents, but the location of that contents will shift.  Default is off (zero, 0) to keep existing behavior. |
| connection_status / ConnectionStatus | **Optional** Read-only integer | Returns the current connection status of the PLC session/connection. This is a read-only attribute that can be queried at any time after tag creation. Values are: `0` = UP (connected and ready), `1` = DOWN (not connected), `2` = DISCONNECTING (disconnection in progress), `3` = CONNECTING (connection in progress), `4` = IDLE_WAIT (waiting to reconnect after an idle disconnect), `5` = ERR_WAIT (waiting to retry after a connection error). Supported for AB EIP, Omron and Modbus TCP tags only. A tag that does not yet have a session or connection returns `1` (DOWN) rather than an error. |
| connection_group_id / ConnectionGroupId | **Optional** Write-only integer | The ID of the connection group to which the tag belongs. Tags with the same connection group ID share the same underlying PLC session/connection.  You can have more than one connection group ID per PLC session/connection.  This attribute can be set during tag creation only. |
| connection_inactivity_timeout_ms / ConnectionInactivityTimeoutMs | **Optional** Read/Write integer | The number of milliseconds before an idle connection is automatically disconnected. Can be set during tag creation as an attribute (e.g., `&connection_inactivity_timeout_ms=23000`) or at runtime. Valid range is 100-30000 ms on all protocols, default 30000 ms. A value outside the range is clamped to the nearest boundary and a warning is logged, whether it came from the tag string or from `plc_tag_set_int_attribute()`; the runtime call also returns `PLCTAG_ERR_OUT_OF_BOUNDS`. A later release may reject an out-of-range value instead of clamping it, so stay inside the range. |
| connection_retry_max_delay_ms / ConnectionRetryMaxDelayMs | **Optional** Read/Write integer | The longest the library waits between attempts to reconnect after a connection error, in milliseconds. The wait grows with each successive failure; this is the ceiling it stops growing at. Set it in the tag string (e.g., `&connection_retry_max_delay_ms=5000`) or at runtime with `plc_tag_set_int_attribute()`; a new value applies from the next reconnect attempt. Valid range is 100-300000 ms, default 10000 ms, on all protocols. A value outside the range is clamped to the nearest boundary and a warning is logged; the runtime call also returns `PLCTAG_ERR_OUT_OF_BOUNDS`. The value belongs to the connection (see [Shared connections](#shared-connections)). |
| io_events / IoEvents | **Optional** 1 = (default) fire IO events, 0 = suppress IO events | Only meaningful on `@connection` tags. Controls whether the connection tag fires `PLCTAG_EVENT_READ_STARTED`, `PLCTAG_EVENT_READ_COMPLETED`, `PLCTAG_EVENT_WRITE_STARTED`, and `PLCTAG_EVENT_WRITE_COMPLETED` events when data tags on the same session perform IO operations. Set to `0` to receive only connection state change events.  It can be changed at any time with `plc_tag_set_int_attribute()` on the `@connection` tag; values other than 0 or 1 return `PLCTAG_ERR_OUT_OF_BOUNDS`. |
| debug / Debug | **Optional** 0-5 | An integer defining the current debugging level. Level ranges from 1 providing only hard error outputs to 5 providing very detailed outputs of all aspects of the library's actions.  Usually 3 or 4 are more useful.   Defined in the C header as `PLCTAG_DEBUG_ERROR` (1), `PLCTAG_DEBUG_WARN` (2) , `PLCTAG_DEBUG_INFO` (3), `PLCTAG_DEBUG_DETAIL` (4), `PLCTAG_DEBUG_SPEW` (5), with `PLCTAG_DEBUG_NONE` (0) used to turn off all debugging.   Defaults to `PLCTAG_DEBUG_NONE` (0). |
| elem_count / ElemCount | **Optional** An integer number of elements per tag | All tags are treated as arrays.   Tags that are not arrays are considered to have a length of one element.  This attribute determines how many elements are in the tag. Defaults to one (1) if not found. |
| elem_size / ElemSize | **Optional/Required** An integer number of bytes per element | This attribute determines the size of a single element of the tag.  Modbus PLCs do not need this as the register type defines the size.   Some Allen-Bradley PLCs (generally Logix-class PLCs) do not require this attribute.  Some PLCs do.  Please look at the PLC-specific sections for more detail. |
| read_cache_ms / ReadCacheMs | **Optional** An integer number of milliseconds to cache read data. | Use this attribute to cause the tag read operations to cache data the requested number of milliseconds.   This can be used to lower the actual number of requests against the PLC.  Example read_cache_ms=100 will result in read operations no more often than once every 100 milliseconds.  Local changes not yet written are returned by a cache hit, so write before reading; see [Read Caching](API#read-caching). |
| share_session / ShareSession | **deprecated** see `connection_group_id` / `ConnectionGroupId` | **Optional** 0,1.  AB EIP only.  Whether the tag shares an underlying PLC session with other tags using the same gateway and path.  Defaults to 1.  Using it logs a warning at the `WARN` debug level.  Give tags different `connection_group_id` / `ConnectionGroupId` values instead of setting this to 0. |

### Shared connections

Tags share one connection to the PLC when they name the same `gateway` / `Gateway`, `path` / `Path` and `connection_group_id` / `ConnectionGroupId` (on AB EIP and Omron, also the same `use_connected_msg` / `UseConnectedMsg` when `plc` / `Plc` is given).  The first tag creates the connection.

These settings belong to the connection, not to the tag.  The connection takes the latest value it is given:

* from the tag string of the tag that creates the connection,
* from the tag string of a tag that joins an existing connection, or
* from `plc_tag_set_int_attribute()` on any tag of the connection, data tag or `@connection` tag, at any time.

The string given to `plc_tag_create_from_tag()` does not change them: these settings are ignored there.  A tag string that does not name a setting leaves the connection's value as it is.  Because the value is shared, a tag that sets it changes it for every tag on the connection.

| Attribute | Protocols | Takes effect |
| --------- | --------- | ------------ |
| `connection_inactivity_timeout_ms` / `ConnectionInactivityTimeoutMs` | AB EIP, Omron, Modbus TCP | At once: the idle deadline moves |
| `connection_retry_max_delay_ms` / `ConnectionRetryMaxDelayMs` | AB EIP, Omron, Modbus TCP | From the next reconnect attempt; a wait already started keeps its length |
| `conn_only_use_old_forward_open` / `ConnOnlyUseOldForwardOpen` | AB EIP, Omron | At the next Forward Open, when the connection reconnects from scratch |
| `max_requests_in_flight` / `MaxRequestsInFlight` | Modbus TCP | Raised: at once.  Lowered: no new request is sent until the requests already in flight drop below the new limit, so for a moment more may be in flight than the setting |

A value outside a setting's range is clamped to the nearest boundary and a warning is logged.  A tag string with such a value still creates the tag; `plc_tag_set_int_attribute()` returns `PLCTAG_ERR_OUT_OF_BOUNDS`.  `conn_only_use_old_forward_open` / `ConnOnlyUseOldForwardOpen` is not clamped: a value other than 0 or 1 is ignored with a warning in a tag string and refused by a set.

Reading any of these with `plc_tag_get_int_attribute()` returns the connection's current value, not the value in the tag's own string.

### Optional Generic Byte-order Attributes

These attributes control how the library interprets the binary data sent from and to the PLC.   Generally the defaults are correct.   However, if you are using a PLC that is not directly supported, you may need to set some of these to get correct results.

| Attribute | Value | Notes |
| --------- | ----- | ----- |
| int16_byte_order / Int16ByteOrder | **Optional** A string indicating the byte order of 16-bit integers. | Allowable values include `01` (little-endian) and `10` (big-endian).  Defaults to `10` for Modbus and `01` for Allen-Bradley.|
| int32_byte_order / Int32ByteOrder | **Optional** A string indicating the byte order of 32-bit integers. | Defaults to `3210`, strict big-endian, for Modbus and `0123` for Allen-Bradley PLCs. |
| int64_byte_order / Int64ByteOrder | **Optional** A string indicating the byte order of 64-bit integers. | Defaults to `76543210`, strict big-endian, for Modbus and `01234567` for Allen-Bradley PLCs. |
| float32_byte_order / Float32ByteOrder | **Optional** A string indicating the byte order of 32-bit floating point values. | Defaults to `3210`, strict big-endian, for Modbus. Allen-Bradley PLCs default to the PLC-native order. |
| float64_byte_order / Float64ByteOrder | **Optional** A string indicating the byte order of 64-bit floating point values. | Defaults to `76543210`, strict big-endian, for Modbus. Defaults to `01234567` for Allen-Bradley PLCs. |

### Optional Generic String Attributes

These attributes control how string data is interpreted.  The defaults generally work for standard types.   Modbus does not have defaults.  If you want to use the string API functions for a Modbus PLC, you will need to set these.   Rockwell/Allen-Bradley PLCs have defaults that work with standard types.   If you create your own string-like UDTs on Control/CompactLogix systems, you will need to provide the correct string definitions to the library in tag attribute strings for tags that access strings.   **You must do this if you use your own UDT definitions otherwise data corruption and overwrite may be possible!**

| Attribute | Value | Notes |
| --------- | ----- | ----- |
| str_count_word_bytes / StrCountWordBytes | **Optional** A positive integer value of 1, 2, 4, or 8 determining how big the leading count word is in a string. | Defaults are set per PLC type.  AB Logix PLCs default to 4.  AB PCCC PLCs default to 2.   Must be used with **_str_is_counted_** / **_StrIsCounted_**. |
| str_is_byte_swapped / StrIsByteSwapped | **Optional** A boolean (1 for true, 0 for false) determining whether character bytes are swapped within 16-bit words. | Defaults are set per PLC type.  AB Logix PLCs default to 0 (false) and PCCC PLCs default to 1 (true). |
| str_is_counted / StrIsCounted | **Optional** A boolean (1 for true, 0 for false) determining whether strings have a count word or not. | Defaults are set per PLC type.   AB PLCs default to 1 (true).  If set true, must be used with **_str_count_word_bytes_** / **_StrCountWordBytes_**. |
| str_is_fixed_length / StrIsFixedLength | **Optional** A boolean (1 for true, 0 for false) determining whether strings have a fixed length that they occupy. | Defaults are set per PLC and tag type.   AB defaults to 1 (true) for ControlLogix, CompactLogix and PCCC-based PLCs.  Listing tags is an exception as the tag names are counted, but not fixed length. |
| str_is_zero_terminated / StrIsZeroTerminated | **Optional** A boolean (1 for true, 0 for false) determining whether strings are zero-terminated as is done in C. | Defaults are set per PLC type.  AB defaults to 0 (false). |
| str_max_capacity / StrMaxCapacity | **Optional** A positive integer value determining the maximum number of character bytes in a string.  | Defaults are set per PLC type.  AB Logix and PCCC PLCs default to 82. |
| str_pad_bytes / StrPadBytes | **Optional** A positive integer value determining the total number of padding bytes at the end of a string. | Defaults are set per PLC type.   AB Logix PLCs default to 2.   AB PCCC PLCs default to 0. |
| str_total_length / StrTotalLength | **Optional** A positive integer value determining the total number of bytes used in the tag buffer by a string.   Must be used with **_str_is_fixed_length_** / **_StrIsFixedLength_**. | Defaults are set per PLC type.   AB Logix PLCs default to 88.  AB PCCC PLCs default to 84. |

### Optional Generic Auto-Sync Attributes

| Attribute | Value | Notes |
| --------- | ----- | ----- |
| auto_sync_read_ms / AutoSyncReadMs | **Optional** An integer number of milliseconds to periodically read data from the PLC. | Use this attribute to automatically read data from the PLC on a set interval. This can be used in conjunction with the `PLCTAG_EVENT_READ_STARTED` and `PLCTAG_EVENT_READ_COMPLETED` events to respond to the data updates.  Not supported on system, `@connection` and `@raw` tags: from 2.7.4 it is ignored in the tag string, and setting it at runtime returns `PLCTAG_ERR_UNSUPPORTED`. |
| auto_sync_write_ms / AutoSyncWriteMs | **Optional** An integer number of milliseconds to buffer tag data changes before writing to the PLC. | Use this attribute to automatically write data to the PLC a set duration after setting its value. This can be used to lower the actual number of write operations by locally buffering local writes, and only writing to the PLC the most recent one when the wait completes.  You can determine when a write starts and completes by catching the `PLCTAG_EVENT_WRITE_STARTED` and `PLCTAG_EVENT_WRITE_COMPLETED` events with a callback.  Not supported on system, `@connection`, `@tags`, `@udt/nnn` and `@identity` tags: from 2.7.4 it is ignored in the tag string, and setting it at runtime returns `PLCTAG_ERR_UNSUPPORTED`. |
| destroy_tag_after_idle_sec / DestroyTagAfterIdleSec | **Optional** An integer number of seconds, 0 or at least 10. | Destroy the tag after this many seconds with no read or write.  0 (the default) is off, 1 to 9 are refused (`PLCTAG_ERR_OUT_OF_BOUNDS`), 10 is the minimum.  The end of each read or write restarts the count; a runtime write restarts it from now.  When it runs out, the tag is destroyed as by `plc_tag_destroy()`: a callback gets `PLCTAG_EVENT_DESTROYED` with `PLCTAG_STATUS_OK`, and later calls with the handle return `PLCTAG_ERR_NOT_FOUND`.  Cannot be used with `auto_sync_read_ms` / `AutoSyncReadMs` or `auto_sync_write_ms` / `AutoSyncWriteMs`: `PLCTAG_ERR_BAD_PARAM` at create, `PLCTAG_ERR_NOT_ALLOWED` at runtime.  `plc_tag_lock()` and this attribute refuse each other: `plc_tag_lock()` on a tag with it set, and setting it above 0 on a tag held by `plc_tag_lock()`, return `PLCTAG_ERR_NOT_ALLOWED`.  A destroy does not reconnect an idle connection.  Not supported on system and `@connection` tags: from 2.7.4 it is ignored in the tag string, and setting it at runtime returns `PLCTAG_ERR_UNSUPPORTED`. |
| find_or_create_tag / FindOrCreateTag | **Optional** 0 or 1. | Return the same tag for the same tag string.  `1` turns it on; `0` or no attribute is off; any other value is refused (`PLCTAG_ERR_BAD_PARAM`).  With `1`, a create whose attribute string matches a live tag also created with `find_or_create_tag=1` returns that tag's handle instead of making a new tag.  The strings match when they have the same attributes in the same order with the same values, byte for byte.  Attribute names are compared ignoring case, `_` and the spaces around them, so `elem_count=1` and `ElemCount=1` match; values, and the order of the attributes, must be exactly the same, and `find_or_create_tag=1` must be in both strings.  A create that finds a tag still being created waits for it with its own timeout.  A tag whose create failed is not returned; the next create makes a new one.  All holders share one tag: its data, its runtime attributes and its destroy.  `plc_tag_destroy()` by any holder destroys it for all; their later calls return `PLCTAG_ERR_NOT_FOUND`.  Once it is destroyed, by a holder, by `destroy_tag_after_idle_sec` / `DestroyTagAfterIdleSec` or by `plc_tag_shutdown()`, the old handle never works again: the next create with the same string makes a new tag with a new handle, and each holder must create again to get it.  See [Sharing a Tag Handle](API#sharing-a-tag-handle) for an example.  A create with a callback (`plc_tag_create_ex()`) that finds a tag registers the callback on it as `plc_tag_register_callback_ex()` does: if the tag already has a callback, the create fails with `PLCTAG_ERR_DUPLICATE`.  To change the callback, call `plc_tag_unregister_callback()` first.  Cannot be used with `plc_tag_create_from_tag()`: `PLCTAG_ERR_NOT_ALLOWED`.  Read only after create. |

The two attributes `auto_sync_read_ms` / `AutoSyncReadMs` and `auto_sync_write_ms` / `AutoSyncWriteMs` control automatic reading and writing of tags providing a level of transparent operation.  Using these you can avoid most use of `plc_tag_read()` and `plc_tag_write()`.  You should continue to check `plc_tag_status()` from time to time or use callbacks to capture the status asynchronously.  Note that the underlying operating system controls how long threads run and how long a thread may wait before getting CPU time.  It is important to make sure that your platform, network and PLC will support your requested read period or write wait time.  Values under 10-20ms will probably not work well.

Use of auto-sync is not appropriate for all uses.   When it can be used, it can simplify application code.

Setting `auto_sync_read_ms` / `AutoSyncReadMs` will cause the tag to automatically update every `auto_sync_read_ms` / `AutoSyncReadMs` period.  The library will make a best effort attempt to read the PLC's value for the tag each period.  If the tag is being read for the first time, the size of the tag may change as the the data responses are received.  Read data is copied into the tag buffer as it comes in from the PLC.  **You may see partially read tag data if you are accessing the tag at the same time new responses are received.**  Note that such data _tearing_ can occur when the PLC's network module reads a large tag as the PLC program is modifying it as well, so this is a problem that will occur even if auto-sync is not used.

Writes are handled in a different way.  Setting a value using one of the `plc_tag_set_X()` functions will mark the tag as needing to be written to the PLC.  Instead of writing immediately, the library will wait at least `auto_sync_write_ms` / `AutoSyncWriteMs` before writing out the tag value.  Writes are only done when the value of the tag was possibly changed, not periodically!

The delay allows the user program to do multiple changes to a tag before they get written out.  Updating a tag value automatically prevents any new reads from running and will end any read in flight, with `PLCTAG_ERR_BUSY`, to prevent the new tag value from being overwritten until the write completes.  Using larger values of `auto_sync_write_ms` / `AutoSyncWriteMs` will allow the library to do more write combining and lower the number of writes to the PLC.

Each of these attributes may be used independently.   You can set up a tag that only does automatic reading but requires explicit calls to trigger writes.  You can set up a tag that does automatic writes but requires explicit calls to `plc_tag_read()` to retrieve the PLC value.

## AB-Specific Attributes

### Required AB-Specific Attributes

| Attribute | Value | Notes |
| --------- | ----- | ----- |
| cpu / Cpu | **deprecated** see `plc` / `Plc` attribute | Determines the type of the PLC. |
| gateway / Gateway | **Required** IP address or host name, **Optional** port | This tells the library what host name or IP address to use for the PLC or the gateway to the PLC (in the case that the PLC is remote). An optional port number can be appended to the gateway separated with a colon. For example if you have PLC that is accessible via the non-standard port 44819, then you can use `...&gateway=10.1.2.3:44819&...` for the gateway attribute. The IP address `10.1.2.3` should be replaced with the actual IP address on which your PLC can be accessed. |
| elem_size / ElemSize | **Required/Optional** A positive integer number of bytes per tag element | Only **required** for some PLC types. Generally not required as of version 2.4.0 |
| name / Name | **Required** the full name of a tag, e.g. `TestBigTag[10,42]` for CIP-based PLCs. | This is the full name of the tag.  For CIP-based PLCs, to access program tags, prepend `Program:<program name>.` where `<program name>` is the name of the program in which the tag is created. Example: `Program:MyProgram.MyTag`.  This will access the tag `MyTag` in the program `MyProgram`.  For PCCC-based PLCs, examples include `N7:4`, `ST18:26`, `L20:2`, `B3:4/2`, `MG14:6.en` etc.  Many common field name abbeviations are supported. |
| path / Path | **Required/Optional** Only for PLCs with additional routing | This attribute is **required** for ControlLogix tags (`plc=controllogix`, `lgx` or `logix`) and for tags using a DH+ protocol bridge (i.e. a DHRIO module) to get to a PLC/5, SLC 500, or MicroLogix PLC on a remote DH+ link.  It is optional for `plc=compactlogix` and for OMRON NJ/NX PLCs, which answer on their own Ethernet port.  A path that does not parse fails with `PLCTAG_ERR_BAD_PARAM`, and one that is too long with `PLCTAG_ERR_TOO_LARGE`.  The attribute is ignored if it is not a DH+ bridge route, but will generate a warning if debugging is active.  Note that Micro800 connections must **not** have a path attribute. |
| plc / Plc | **Optional** **preferred** Determines the type of the PLC | See the table below for options.  Without `plc` / `Plc`, the library reads the device's CIP Identity object when it connects and picks the PLC type from the product name.  This recognises ControlLogix CPUs (`1756-L...`), PLC/5 (`PLC-5...`) and MicroLogix 1100 (`1763-...`).  Any other device is treated as a generic CIP device, which supports only special tags such as `@identity`; give `plc` / `Plc` for it.  `plc` / `Plc` is also required for DH+ bridged PLCs and for PCCC-mapped Logix (`logixpccc`), which the Identity object cannot tell apart.  If the Identity object names a 1756 module that is not a CPU, such as an ENBT, the path does not reach a CPU and the create fails with `PLCTAG_ERR_BAD_PARAM`.  When `plc` / `Plc` is given, the Identity object is not read. |
|  | controllogix | **preferred** Tell the library that this tag is in a Control Logix-class PLC. |
|  | lgx | _deprecated_ synonym for `controllogix` |
|  | logix | _deprecated_ synonym for `controllogix` |
|  | contrologix | _deprecated_ synonym for `controllogix` |
|  | compactlogix | _deprecated_ synonym for `controllogix` |
|  | clgx | _deprecated_ synonym for `controllogix` |
|  | plc5 | **preferred** Tell the library that this tag is in a PLC/5 PLC. |
|  | plc | _deprecated_ synonym for `plc5` |
|  | slc500 | **preferred** Tell the library that this tag is in a SLC 500 PLC. |
|  | slc | _deprecated_ synonym for `slc500` |
|  | logixpccc | **preferred** Tell the library that this tag is in a Control Logix-class PLC using the PLC/5 protocol. |
|  | lgxpccc | _deprecated_ synonym for `lgxpccc` |
|  | lgxplc5 | _deprecated_ synonym for `lgxpccc` |
|  | lgx-pccc | _deprecated_ synonym for `lgxpccc` |
|  | logix-pccc | _deprecated_ synonym for `lgxpccc` |
|  | lgx-plc5 | _deprecated_ synonym for `lgxpccc` |
|  | micro800 | **preferred**  Tell the library that this tag is in a Micro800-class PLC. |
|  | micrologix800 | _deprecated_ synonym for `micrologix800` |
|  | mlgx800 | _deprecated_ synonym for `micrologix800` |
|  | micrologix | **preferred** Tell the library that this tag is in a Micrologix PLC. |
|  | mlgx | _deprecated_ synonym for `micrologix` |
|  | omron-njnx | **preferred** Tell the library that this tag is in an Omron NJ/NX PLC. |

### Optional AB-Specific Attributes

| Attribute | Value | Notes |
| --------- | ----- | ----- |
| use_connected_msg / UseConnectedMsg | **Optional** 1 = use CIP connection, 0 = use UCMM | Control whether to use connected or unconnected messaging.  Only valid on Logix-class PLCs.   Connected messaging is required on Micro800 and DH+ bridged links.  Default is PLC-specific and link-type specific.  Generally you do not need to set this. This defaults to `1` (true) for PLCs that support it.  Without `plc` / `Plc`, this attribute is ignored and a Logix PLC is always connected; give `plc=controllogix` for unconnected messaging.  The setting belongs to the connection: every tag on one connection, `@connection` included, uses the same value, and a tag that asks for the other value fails to create with `PLCTAG_ERR_BAD_PARAM`.  Use a different `connection_group_id` / `ConnectionGroupId` for tags that need it. |
| allow_packing / AllowPacking |  **Optional** 1 = (default) allow use of multi-request CIP command, 0 = use only one CIP request per packet. | This is specific to individual PLC models.   Generally only Control Logix-class PLCs support it.  It is the default for those PLCs that support it as it greatly increases the performance of the communication channel to the PLC.  This is the tag's own setting: with 0, this tag's requests are always sent alone, never packed with other requests.  It can be changed at any time with `plc_tag_set_int_attribute()` and applies from the tag's next request.  Setting 1 on a PLC type that does not pack returns `PLCTAG_ERR_NOT_ALLOWED`; values other than 0 or 1 return `PLCTAG_ERR_OUT_OF_BOUNDS`.  On a PLC type that packs, a request that allows packing is sent inside a Multiple Service Packet even when it is the only one ready; use 0 for a device that does not support that service.  From 2.7.4 the default is 0 for an `@raw` tag, so its request is sent as built; see [@raw](Special-Tags#raw). |
| conn_only_use_old_forward_open / ConnOnlyUseOldForwardOpen | **Optional** 0 (default) or 1 | Use only the original Forward Open, which allows about 500 bytes per packet, never the Large Forward Open, which allows up to 4000.  0 (the default) tries the Large Forward Open first and falls back to the original one if the PLC refuses it.  Set to 1 for devices that mishandle the Large Forward Open.  It is a connection setting (see [Shared connections](#shared-connections)): the connection takes the latest value, from a creating or joining tag's string or from `plc_tag_set_int_attribute()`, and uses it from the next Forward Open, when the connection reconnects from scratch.  Values other than 0 or 1 return `PLCTAG_ERR_OUT_OF_BOUNDS`.  Reading it back returns the connection's setting, which is always 1 on PLC types without the Large Forward Open. |
| data_format / DataFormat | **Optional** `raw` (default) or `json` | Only on `@tags` and `@udt/nnn` tags.  `json` returns the listing or UDT definition as JSON, the same for every PLC type; see [Special Tags](Special-Tags#data_formatjson).  Any other value fails the create with `PLCTAG_ERR_BAD_PARAM`.  Not supported on any other tag: from 2.7.4 it is ignored in the tag string. |
| write_pad_alignment_bytes / WritePadAlignmentBytes | **Optional** 1 (default), 2 or 4 | Pad the data of a write that fits in one request out to a multiple of this many bytes, with zero bytes. Applies to all data types, not only strings. Writes that take several requests are never padded. Valid values are 1 (no padding), 2 and 4; 0 is treated as 1, and any other value fails tag creation with `PLCTAG_ERR_BAD_PARAM`. Defaults to 1 on all CIP PLCs. Padding breaks counted strings on Omron NJ/NX PLCs. |

## Modbus-Specific Attributes

| Attribute | Value | Notes |
| --------- | ----- | ----- |
| **gateway / Gateway** | **Required** IP address or host name and optional port | This tells the library what host name or IP address to use for the PLC.  Can have an optional port at the end, e.g. `gateway=10.1.2.3:502` where the `:502` part specifies the port. |
| **name / Name** | **Required** the type and first register number of a tag, e.g. `co42` for coil 42 (counts from zero). | The supported register type prefixes are `co` for coil, `di` for discrete inputs, `hr` for holding registers and `ir` for input registers.  The type prefix must be present and the register number must be greater than or equal to zero and less than or equal to 65535. Modbus examples: `co21` - coil 21, `di22` - discrete input 22, `hr66` - holding register 66, `ir64000` - input register 64000. |
| **path / Path** | **Required**  The server/unit ID.  Must be an integer value between 0 and 255. | Servers may support more than one unit or may bridge to other units. Example: `path=4` for accessing device unit ID 4. |
| **max_requests_in_flight / MaxRequestsInFlight** | **Optional** The Modbus specification allows devices to queue up to 16 requests at once. | The default is 1 and the maximum is 16.  This allows the host to send multiple requests without waiting for the device to respond.  Not all devices support up to 16 requests in flight.  It can be changed at runtime with `plc_tag_set_int_attribute()`.  The value belongs to the connection (see [Shared connections](#shared-connections)). |
