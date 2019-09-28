Introduction
============

The AB PLC tag types support various attributes.   See the following table for AB-specific values and features.

Note that attributes (and values) are case-insensitive unless otherwise noted.  Attributes in **bold** are required.

It is important to get these attributes as accurate as possible.   Certain features or specializations of the protocol are turned on or off depending on the specific attributes.

| Attribute | Value | Notes |
| --------- | ----- | ----- |
| auto_disconnect_ms | number of milliseconds to idle before disconnecting from the PLC.  Valid values are from 0 to 120000ms (two minutes) | This value defaults to 5000ms.   A value of 0 will disable automatic idle disconnection.  It must be 0 for all tags for the given PLC.   Any tag which has a non-zero value will "win" and idle disconnection will be re-enabled.   |
| **cpu** | lgx | Tell the library that this tag is in a Control Logix-class PLC. |
|  | logix | synonym for `lgx` |
|  | controllogix | synonym for `lgx` |
|  | compactlogix | synonym for `lgx` |
|  | clogix | synonym for `lgx` |
|  | plc5 | Tell the library that this tag is in a PLC/5 PLC. |
|  | plc | synonym for `plc5` |
|  | slc500 | Tell the library that this tag is in a SLC 500 PLC. |
|  | slc | synonym for `slc500` |
|  | lgxpccc | Tell the library that this tag is in a Control Logix-class PLC using the PLC/5 protocol. |
|  | logixpccc | synonym for `lgxpccc` |
|  | lgxplc5 | synonym for `lgxpccc` |
|  | lgx-pccc | synonym for `lgxpccc` |
|  | logix-pccc | synonym for `lgxpccc` |
|  | lgx-plc5 | synonym for `lgxpccc` |
|  | micrologix800 | Tell the library that this tag is in a Micrologix 800-class PLC. |
|  | mlgx800 | synonym for `micrologix800` |
|  | micro800 | synonym for `micrologix800` |
|  | micrologix | Tell the library that this tag is in a Micrologix PLC. |
|  | mlgx | synonym for `micrologix` |
| elem_count | an integer number of elements per tag | All tags are treated as arrays.   Tags that are not arrays are considered to have a length of one element.  This attribute determines how many elements are in the tag. |
| **elem_size** | an integer number of bytes per element | This attribute determines the size of a single element of the tag.  All tags are considered to be arrays, even those with only one entry.  Required. |
| **name** | the full name of a tag | This is the full name of the tag.   For program tags, prepend `Program:<program name>.` where `<program name>` is the name of the program in which the tag is created. |
| **path** | CIP path to PLC CPU | This attribute is required for Compact Logix tags and for tags using a DH+ protocol bridge (i.e. a DHRIO module) to get to a PLC/5 PLC on a remote DH+ link.  The attribute is not allowed on direct PLC/5, SLC 500, Micrologix or Micrologix 800 connections. |
| plc | see `cpu` attribute | The attribute `plc` can be used in place of the attribute `cpu`. |
| read_cache_ms | integer number of milliseconds to cache read data. | Use this attribute to cause the tag read operations to cache data the requested number of milliseconds.   This can be used to lower the actual number of requests against the PLC.  Example read_cache_ms=100 will result in read operations no more often than once every 100 milliseconds. |


