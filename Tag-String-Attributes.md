# Introduction

The tag types support various attributes.

Note that attributes (and values) are case-insensitive unless otherwise noted.

It is important to get these attributes as accurate as possible.   Certain features or specializations of the protocol are turned on or off depending on the specific attributes.

Attributes in **bold** are required.

## Generic Attributes

| Attribute | Value | Notes |
| --------- | ----- | ----- |
| debug | **Optional** 0-5 | An integer defining the current debugging level. Level ranges from 1 providing only hard error outputs to 5 providing very detailed outputs of all aspects of the library's actions.  Usually 3 or 4 are more useful.   Defined in the C header as `PLCTAG_DEBUG_ERROR` (1), `PLCTAG_DEBUG_WARN` (2) , `PLCTAG_DEBUG_INFO` (3), `PLCTAG_DEBUG_DETAIL` (4), `PLCTAG_DEBUG_SPEW` (5), with `PLCTAG_DEBUG_NONE` (0) used to turn off all debugging.   Defaults to `PLCTAG_DEBUG_NONE` (0). |
| elem_count | **Optional** An integer number of elements per tag | All tags are treated as arrays.   Tags that are not arrays are considered to have a length of one element.  This attribute determines how many elements are in the tag. Defaults to one (1). |
| elem_size | **Required** _for some protocols or PLC types_. An integer number of bytes per element | This attribute determines the size of a single element of the tag.  All tags are considered to be arrays, even those with only one entry. Ignored for Modbus and for ControlLogix-class Allen-Bradley PLCs. This parameter will become optional for as many PLC types as possible|
| int16_byte_order | **Optional** A string indicating the byte order of 16-bit integers. | Allowable values include `01` (little-endian) and `10` (big-endian).  Defaults to `10` for Modbus and `01` for Allen-Bradley.|
| int32_byte_order | **Optional** A string indicating the byte order of 32-bit integers. | Defaults to `3210`, strict big-endian, for Modbus and `0123` for Allen-Bradley PLCs. |
| int64_byte_order | **Optional** A string indicating the byte order of 64-bit integers. | Defaults to `76543210`, strict big-endian, for Modbus and `01234567` for Allen-Bradley PLCs. |
| float32_byte_order | **Optional** A string indicating the byte order of 32-bit floating point values. | Defaults to `3210`, strict big-endian, for Modbus. Allen-Bradley PLCs default to the PLC-native order. |
| float64_byte_order | **Optional** A string indicating the byte order of 64-bit floating point values. | Defaults to `76543210`, strict big-endian, for Modbus. Defaults to `01234567` for Allen-Bradley PLCs. |
| **protocol** | **Required** `ab_eip` or `ab-eip` for Allen-Bradley PLCs and `modbus-tcp` or `modbus_tcp` for Modbus TCP PLCs. | Determines the type of the PLC protocol.|
| read_cache_ms | **Optional** An integer number of milliseconds to cache read data. | Use this attribute to cause the tag read operations to cache data the requested number of milliseconds.   This can be used to lower the actual number of requests against the PLC.  Example read_cache_ms=100 will result in read operations no more often than once every 100 milliseconds. |
| auto_sync_read_ms | **Optional** An integer number of milliseconds to periodically read data from the PLC. | Use this attribute to automatically read data from the PLC on a set interval. This can be used in conjunction with the `PLCTAG_EVENT_READ_STARTED` and `PLCTAG_EVENT_READ_COMPLETED` events to respond to the data updates. |
| auto_sync_write_ms | **Optional** An integer number of milliseconds to buffer tag data changes before writing to the PLC. | Use this attribute to automatically write data to the PLC a set duration after setting its value. This can be used to lower the actual number of write operations by locally buffering local writes, and only writing to the PLC the most recent one when the wait completes.  You can determine when a write starts and completes by catching the `PLCTAG_EVEN_WRITE_STARTED` and `PLCTAG_EVENT_WRITE_COMPLETED` events with a callback. |

## AB-Specific Attributes

| Attribute | Value | Notes |
| --------- | ----- | ----- |
| **plc** | **preferred** **required** Determines the type of the PLC | See the table below for options. |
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
| **gateway** | IP address or host name | This tells the library what host name or IP address to use for the PLC or the gateway to the PLC (in the case that the PLC is remote). |
| **name** | the full name of a tag, e.g. `TestBigTag[10,42]` for Allen-Bradley. | This is the full name of the tag.  For program tags, prepend `Program:<program name>.` where `<program name>` is the name of the program in which the tag is created. |
| **path** | AB: CIP path to PLC CPU.   I.e. 1,0. | This attribute is **required** for CompactLogix/ControlLogix tags and for tags using a DH+ protocol bridge (i.e. a DHRIO module) to get to a PLC/5, SLC 500, or MicroLogix PLC on a remote DH+ link.  The attribute is ignored if it is not a DH+ bridge route, but will generate a warning if debugging is active.  Note that Micro800 connections must not have a path attribute. |
| cpu | **deprecated** see `plc` attribute | Determines the type of the PLC. |
| use_connected_msg | **Optional** 1 = use CIP connection, 0 = use UCMM | Control whether to use connected or unconnected messaging.  Only valid on Logix-class PLCs.   Connected messaging is required on Micro800 and DH+ bridged links.  Default is PLC-specific and link-type specific.  Generally you do not need to set this. |

## Modbus-Specific Attributes

| Attribute | Value | Notes |
| --------- | ----- | ----- |
| **gateway** | **Required** IP address or host name and optional port | This tells the library what host name or IP address to use for the PLC.  Can have an optional port at the end, e.g. `gateway=10.1.2.3:502` where the `:502` part specifies the port. |
| **name** | **Required** the type and first register number of a tag, e.g. `co42` for coil 42 (counts from zero). | The supported register type prefixes are `co` for coil, `di` for discrete inputs, `hr` for holding registers and `ir` for input registers.  The type prefix must be present and the register number must be greater than or equal to zero and less than or equal to 65535. Modbus examples: `co21` - coil 21, `di22` - discrete input 22, `hr66` - holding register 66, `ir64000` - input register 64000. |
| **path** | **Required**  The server/unit ID.  Must be an integer value between 0 and 255. | Servers may support more than one unit or may bridge to other units. |
