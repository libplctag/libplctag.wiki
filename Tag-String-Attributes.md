# Introduction

The tag types support various attributes.

Note that attributes (and values) are case-insensitive unless otherwise noted.  

It is important to get these attributes as accurate as possible.   Certain features or specializations of the protocol are turned on or off depending on the specific attributes.

Attributes in **bold** are required.

## Generic Attributes

| Attribute | Value | Notes |
| --------- | ----- | ----- |
| debug | 1-5 | Optional.  Outputs debugging information with 1 providing only hard error outputs and 5 providing very detailed outputs of all aspects of the library's actions.  Usually 3 or 4 are more useful. |
| elem_count | an integer number of elements per tag | All tags are treated as arrays.   Tags that are not arrays are considered to have a length of one element.  This attribute determines how many elements are in the tag. |
| **elem_size** | an integer number of bytes per element | This attribute determines the size of a single element of the tag.  All tags are considered to be arrays, even those with only one entry.  Required for some protocols or PLC types. |
| **protocol** | ab_eip or ab-eip | Currently only supported for AB. Determines the type of the PLC protocol.|
| read_cache_ms | integer number of milliseconds to cache read data. | Use this attribute to cause the tag read operations to cache data the requested number of milliseconds.   This can be used to lower the actual number of requests against the PLC.  Example read_cache_ms=100 will result in read operations no more often than once every 100 milliseconds. |

## AB-Specific Attributes

| Attribute | Value | Notes |
| --------- | ----- | ----- |
| **plc** | **preferred** **required** Determines the type of the PLC | See the table below for options. |
|  | lgx | **deprecated value** Tell the library that this tag is in a Control Logix-class PLC. |
|  | logix | synonym for `lgx` |
|  | controllogix | **preferred** synonym for `lgx` |
|  | contrologix | **deprecated** synonym for `lgx` |
|  | compactlogix | **deprecated** synonym for `lgx` |
|  | clgx | **deprecated** synonym for `lgx` |
|  | plc5 | **preferred** Tell the library that this tag is in a PLC/5 PLC. |
|  | plc | **deprecated** synonym for `plc5` |
|  | slc500 | **preferred** Tell the library that this tag is in a SLC 500 PLC. |
|  | slc | **deprecated** synonym for `slc500` |
|  | lgxpccc | **deprecated** Tell the library that this tag is in a Control Logix-class PLC using the PLC/5 protocol. |
|  | logixpccc | **preferred** synonym for `lgxpccc` |
|  | lgxplc5 | **deprecated** synonym for `lgxpccc` |
|  | lgx-pccc | **deprecated** synonym for `lgxpccc` |
|  | logix-pccc | **deprecated** synonym for `lgxpccc` |
|  | lgx-plc5 | **deprecated** synonym for `lgxpccc` |
|  | micrologix800 | **deprecated** Tell the library that this tag is in a Micro800-class PLC. |
|  | mlgx800 | **deprecated** synonym for `micrologix800` |
|  | micro800 | **preferred** synonym for `micrologix800` |
|  | micrologix | **preferred** Tell the library that this tag is in a Micrologix PLC. |
|  | mlgx | **deprecated** synonym for `micrologix` |
| **gateway** | IP address or host name | This tells the library what host name or IP address to use for the PLC or the gateway to the PLC (in the case that the PLC is remote). |
| **name** | the full name of a tag, e.g. _TestBigTag[10,42]_ | This is the full name of the tag.   For program tags, prepend `Program:<program name>.` where `<program name>` is the name of the program in which the tag is created. |
| **path** | CIP path to PLC CPU.   I.e. 1,0 | This attribute is required for Compact Logix tags and for tags using a DH+ protocol bridge (i.e. a DHRIO module) to get to a PLC/5, SLC 500, or MicroLogix PLC on a remote DH+ link.  The attribute is ignored if it is not a DH+ bridge route, but will generate a warning if debugging is active.  Note that Micro800 connections may not have a path attribute. |
| cpu | **deprecated** see `plc` attribute | Determines the type of the PLC. |
| use_connected_msg | **Optional** 1 = use CIP connection, 0 = use UCMM | Control whether to use connected or unconnected messaging.  Only valid on Logix-class PLCs.   Connected messaging is required on Micro800 and DH+ bridged links. |

## Modbus-Specific Attributes

| Attribute | Value | Notes |
| --------- | ----- | ----- |
| **gateway** | **Required** IP address or host name and optional port | This tells the library what host name or IP address to use for the PLC.  Can have an optional port at the end, e.g. `gateway=10.1.2.3:502` where the `:502` part specifies the port. |
| **name** | **Required** the type and first register number of a tag, e.g. `co42` for coil 42 (counts from zero). | The supported register type prefixes are `co` for coil, `di` for discrete inputs, `hr` for holding registers and `ir` for input registers.  The type prefix must be present and the register number must be greater than or equal to zero and less than or equal to 65535. |
| **path** | **Required**  The server/unit ID.  Must be an integer value between 0 and 255.     | Servers may support more than one unit or may bridge to other units. |
| int16_byte_order | **Optional** A string indicating the byte order of 16-bit integers. | Allowable values include `01` (little-endian) and `10` (big-endian).  Defaults to `10`.|
| int32_byte_order | **Optional** A string indicating the byte order of 32-bit integers. | Defaults to `3210`, strict big-endian. |
| int64_byte_order | **Optional** A string indicating the byte order of 64-bit integers. | Defaults to `76543210`, strict big-endian. |
| float32_byte_order | **Optional** A string indicating the byte order of 32-bit floating point values. | Defaults to `3210`, strict big-endian. |
| float64_byte_order | **Optional** A string indicating the byte order of 64-bit floating point values. | Defaults to `76543210`, strict big-endian. |
