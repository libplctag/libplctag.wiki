- [All Attributes](#all-attributes)


# All Attributes

This document describes all attributes that can be used with libplctag as of the 2.6.3 release.

The following is a key for the columns:

- Name - the name of the attribute.
- Cat. - the general category of control in which the attribute belongs.
  - **Form** - attributes that control the format or layout of specific data types.
  - **Func** - attributes that control some aspect of the library's functionality.
  - **Perf** - performance-related attributes.
  - **Misc** - catchall category for attributes which do not fall into other categories.
- Type - the type of the attribute.  This determines which libplctag functions you use to access the attribute.
  - **Int** - the attribute is an integer.
  - **Str** - the attribute is a string.
  - **Byte** - the attribute is a byte array.
- Prot. - the protocol types for which this attribute is valid.
- Req - Whether the attribute is required or not.
  - **Opt** - the attribute is optional.  Generally a default value will be applied if it is missing.
  - **Req** - the attribute is required.
- Scope - when the attribute can be used.
  - **Create** - the attribute can only used when a tag is created.
  - **Always** - the attribute can be used or set at any time.
- R/W - what access of the attribute is allowed.
  - **RO** - read only.
  - **RW** - reads and writes of this are allowed.
  - **WO** - the attribute can only be written/set.
- Description - a description of what the attribute controls and valid values if valid.

Attributes that are deprecated are marked with strike through, ~~italics~~.  Use of these attributes is highly discouraged.  Some have alternatives, others will be eventually eliminated.   Removing an attribute is considered a breaking change of the API.


|   Name    | Cat. | Type | Prot. | Req | Scope | R/W | Description |
| --------- | -------- | ---- | -------- | --- | ----- | --- | ----------- |
| allow_packing | Perf | Int | EIP | Opt | Always | WO |   |
|  |  | 1 = (default) allow use of multi-request CIP command, 0 = use only one CIP request per packet. This is specific to individual PLC models.   Generally only Control Logix-class PLCs support it.  It is the default for those PLCs that support it as it greatly increases the performance of the communication channel to the PLC. |
| allow_packing | Perf | Int | EIP | Opt | Always | WO |  1 = (default) allow use of multi-request CIP command, 0 = use only one CIP request per packet. This is specific to individual PLC models.   Generally only Control Logix-class PLCs support it.  It is the default for those PLCs that support it as it greatly increases the performance of the communication channel to the PLC. ||||||
| allow_field_resize | Func | Int | All | Opt | Always | WO | When set allows the library to resize a tag's data buffer when a field within it changes size.  This is the case when a string is set to a different size than it was when first read.  When a resize happens, the buffer is split at the site of the field and the part before the field is not changed.  The part after the field does not have changed contents, but the location of that contents will shift.  Default is off (zero, 0) to keep existing behavior. |
| auto_sync_read_ms | Func | Int | All | Opt | Always | WO | Use this attribute to automatically read data from the PLC on a set interval of milliseconds. This can be used in conjunction with the `PLCTAG_EVENT_READ_STARTED` and `PLCTAG_EVENT_READ_COMPLETED` events to respond to the data updates. |
| auto_sync_write_ms |  Func | Int | All | Opt | Always | WO | Use this attribute to automatically write data to the PLC a set duration of milliseconds after setting its value. This can be used to lower the actual number of write operations by locally buffering local writes, and only writing to the PLC the most recent changes value(s) when the wait completes.  You can determine when a write starts and completes by catching the `PLCTAG_EVEN_WRITE_STARTED` and `PLCTAG_EVENT_WRITE_COMPLETED` events with a callback. |
| ~~cpu~~ | Func | Str | EIP | Req | Create | WO | See `plc` attribute for replacement. Determines the type of the PLC. |
| debug | Misc | Int | All | Opt | Always | RW | An integer defining the current debugging level. Level ranges from 0 providing no debugging outputs to 5 providing very detailed outputs of all aspects of the library's actions.  Usually 3 or 4 are more useful.   Defined in the C header as: |
| | | | | | | | `PLCTAG_DEBUG_NONE` (0) used to turn off all debugging.|
| | | | | | | |  `PLCTAG_DEBUG_ERROR` (1)|
| | | | | | | | `PLCTAG_DEBUG_WARN` (2) |
| | | | | | | |  `PLCTAG_DEBUG_INFO` (3) |
| | | | | | | | `PLCTAG_DEBUG_DETAIL` (4) |
| | | | | | | | `PLCTAG_DEBUG_SPEW` (5) |
| | | | | | | | Defaults to `PLCTAG_DEBUG_NONE` (0). |
| elem_count | Func | Int | All | Opt | Create | RW | All tags are treated as arrays.   Tags that are not arrays are considered to have a length of one element.  This attribute determines how many elements are in the tag. Defaults to one (1) if not found.  Ignored for raw, tag listing and UDT decription tags. |
| elem_size | Func | Int | All | Opt | Create | RW | This attribute determines the size of a single element of the tag.  Most PLC types do not require this attribute. Where type information is available because of the tag name (such as the data file type for PCCC-based PLCs or Modbus register) or via other means, this attribute is ignored.  This may be deprecated in the future. Ignored for most tag types including raw, tag listing and UDT description tag types. |
| float32_byte_order | Form | Str | All | Opt | Create | WO | Sets the byte order for 32-bit floating point numbers. Defaults to `3210`, strict big-endian, for Modbus. Allen-Bradley PLCs default to the PLC-native order. Word swapping can be done using this.  E.g. `3201` for word swapped little-endian. |
| float64_byte_order | Func | Str | All | Opt | Create | WO | Sets the byte order for 64-bit floating point numbers. Defaults to `76543210`, strict big-endian, for Modbus. Defaults to `01234567` for Allen-Bradley PLCs. Word swapping can be done using this.  E.g. `32017654` for word swapped little-endian. |
| gateway | Func | Str | Modbus EIP | Req | Create | WO | This tells the library what host name or IP address to use for the PLC or the gateway to the PLC in the case that the PLC is remote and bridging is used. Can have an optional port at the end, e.g. `gateway=10.1.2.3:502` where the `:502` part specifies the port. |
| int16_byte_order | Form | Str | All | Opt | Create | WO | Sets the byte order for 16-bit integers, both signed and unsigned. Allowable values include `01` (little-endian) and `10` (big-endian).  Defaults to `10` for Modbus and `01` for Allen-Bradley.|
| int32_byte_order | Form | Str | All | Opt | Create | WO | Sets the byte order for 32-bit integers, both signed and unsigned. Defaults to `3210`, strict big-endian, for Modbus and `0123` for Allen-Bradley PLCs. Word swapped integers can be handled by changing the byte order.  E.g. `2301` for word swapped little-endian. |
| int64_byte_order | Form | Str | All | Opt | Create | WO | Sets the byte order for 32-bit integers, both signed and unsigned. Defaults to `76543210`, strict big-endian, for Modbus and `01234567` for Allen-Bradley PLCs. Word swapping can be done using this.  E.g. `32017654` for word swapped little-endian.|
| max_requests_in_flight | Perf | Int | Modbus | Opt | Create | WO | The Modbus specification allows devices to queue up to 16 requests at once. | The default is 1 and the maximum is 16.  This allows the host to send multiple requests without waiting for the device to respond.  Not all devices support up to 16 requests in flight. |
| name | Func | Str | Modbus EIP | Req | Create | WO | This is the full name of the tag.  For CIP-based PLCs, to access program tags, prepend `Program:<program name>.` where `<program name>` is the name of the program in which the tag is created. Example: `Program:MyProgram.MyTag`.  This will access the tag `MyTag` in the program `MyProgram`.|
| | | | | | | | For PCCC-based PLCs, examples include `N7:4`, `ST18:26`, `L20:2`, `B3:4/2`, `MG14:6.en` `O:0.1` etc.  Many common PCCC/DF1 field name abbeviations are supported. |
| | | | | | | | For Modbus the supported register type prefixes are: |
| | | | | | | | `co` for coil |
| | | | | | | | `di` for discrete inputs |
| | | | | | | | `hr` for holding registers |
| | | | | | | | `ir` for input registers. |
| | | | | | | | The type prefix must be present and the register number must be greater than or equal to zero and less than or equal to 65535. Modbus examples: `co21` - coil 21, `di22` - discrete input 22, `hr66` - holding register 66, `ir64000` - input register 64000. |
| path | Func | Str | EIP | Opt* | Create | WO | This attribute is **required** for CompactLogix/ControlLogix tags and for tags using a DH+ protocol bridge (i.e. a DHRIO module) to get to a PLC/5, SLC 500, or MicroLogix PLC on a remote DH+ link.  For PCCC PLCs the attribute is ignored if it is not a DH+ bridge route, but will generate a warning if debugging is active.  Note that Micro800 connections must **not** have a path attribute. |
| | | | | | | | For Modbus this is the server/unit ID.  Must be an integer value between 0 and 255. Servers may support more than one unit or may bridge to other units. Example: `path=4` for accessing device unit ID 4. |
| plc | Func | Str | Modbus EIP | Opt* | Create | WO | Not required for Modbus devices.  Required for all CIP devices. Determines the type of PLC.|
| | | | | | | | controllogix - **preferred** Tell the library that this tag is in a Control Logix-class PLC.|
| | | | | | | | ~~lgx~~ _deprecated_ synonym for `controllogix`.|
| | | | | | | |  logix - _deprecated_ synonym for `controllogix`. |
| | | | | | | | ~~contrologix~~ - _deprecated_ synonym for `controllogix`. |
| | | | | | | | compactlogix - For a CompatcLogix PLC. |
| | | | | | | | clgx - _deprecated_ synonym for `controllogix`. |
| | | | | | | | plc5 - **preferred** Tell the library that this tag is in a PLC/5 PLC. |
| | | | | | | | ~~plc~~ - _deprecated_ synonym for `plc5`. |
| | | | | | | | slc500 - **preferred** Tell the library that this tag is in a SLC 500 PLC. |
| | | | | | | | ~~slc~~ - _deprecated_ synonym for `slc500`. |
| | | | | | | | logixpccc - **preferred** Tell the library that this tag is in a Control Logix-class PLC using the PCCC protocol with tags mapped to PCCC data files. |
| | | | | | | | ~~lgxpccc~~ - _deprecated_ synonym for `lgxpccc`. |
| | | | | | | | ~~lgxplc5~~  _deprecated_ synonym for `lgxpccc`. |
| | | | | | | | ~~lgx-pccc~~ - _deprecated_ synonym for `lgxpccc`. |
| | | | | | | | logix-pccc - _deprecated_ synonym for `lgxpccc`. |
| | | | | | | | ~~lgx-plc5~~ - _deprecated_ synonym for `lgxpccc`. |
| | | | | | | | micro800 - **preferred**  Tell the library that this tag is in a Micro800-class PLC. |
| | | | | | | | ~~micrologix800~~ - _deprecated_ synonym for `micrologix800`. |
| | | | | | | | ~~mlgx800~~ - _deprecated_ synonym for `micrologix800`. |
| | | | | | | | micrologix - **preferred** Tell the library that this tag is in a Micrologix PLC. |
| | | | | | | | mlgx - _deprecated_ synonym for `micrologix`. |
| | | | | | | | omron-njnx - **preferred** Tell the library that this tag is in an Omron NJ/NX PLC. |
| read_cache_ms | Perf | Int | All | Opt | Create | WO | Use this attribute to cause the tag read operations to cache data the requested number of milliseconds.   This can be used to lower the actual number of requests against the PLC.  Example read_cache_ms=100 will result in read operations no more often than once every 100 milliseconds, _regardless of how often_ `plc_tag_read()` _is called._ Use this to rate limit the requests against the PLC. |
| str_count_word_bytes | Form | Int | All | Opt | Create | WO | Defines the word size for counted strings.  Defaults are set per PLC type.  AB Logix PLCs default to 4.  AB PCCC PLCs default to 2.   Must be used with **_str_is_counted_**. |
| str_is_byte_swapped |Form | Int | All | Opt | Create | WO | A boolean (1 for true, 0 for false) determining whether character bytes are swapped within 16-bit words. Defaults are set per PLC type.  AB Logix PLCs default to 0 (false) and PCCC PLCs default to 1 (true). |
| str_is_counted | Form | Int | All | Opt | Create | WO | A boolean (1 for true, 0 for false) determining whether strings have a count word or not. Defaults are set per PLC type.   AB PLCs default to 1 (true).  If set true, must be used with **_str_count_word_bytes_**. |
| str_is_fixed_length | Form | Int | All | Opt | Create | WO | A boolean (1 for true, 0 for false) determining whether strings have a fixed length that they occupy. Defaults are set per PLC and tag type.   AB defaults to 1 (true) for ControlLogix, CompactLogix and PCCC-based PLCs.  Listing tags is an exception as the tag names are counted, but not fixed length. |
| str_is_zero_terminated | Form | Int | All | Opt | Create | WO | A boolean (1 for true, 0 for false) determining whether strings are zero-terminated as is done in C. Defaults are set per PLC type.  AB defaults to 0 (false). |
| str_max_capacity | Form | Int | All | Opt | Create | WO | A positive integer value determining the maximum number of character bytes in a string. Defaults are set per PLC type.  AB Logix and PCCC PLCs default to 82. |
| str_pad_bytes | Form | Int | All | Opt | Create | WO | A positive integer value determining the total number of padding bytes at the end of a string. Defaults are set per PLC type.   AB Logix PLCs default to 2.   AB PCCC PLCs default to 0. |
| str_total_length | Form | Int | All | Opt | Create | WO | A positive integer value determining the total number of bytes used in the tag buffer by a string.   Must be used with **_str_is_fixed_length_**. Defaults are set per PLC type.   AB Logix PLCs default to 88.  AB PCCC PLCs default to 84. |
| use_connected_msg | Perf | Int | EIP | Opt | Always | WO | 1 = use CIP connection, 0 = use UCMM. Controls whether to use connected or unconnected messaging.  Only valid on Logix-class PLCs.   Connected messaging is required on Micro800 and DH+ bridged links.  Default is PLC-specific and link-type specific.  Generally you do not need to set this. This defaults to `1` (true) for PLCs that support it. This can influence performance as the negotiation for a connection can set the maximum packet size much higher than the allowed unconnected packet size.  |
