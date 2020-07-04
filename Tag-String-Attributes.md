Introduction
============

The tag types support various attributes.

Note that attributes (and values) are case-insensitive unless otherwise noted.  

It is important to get these attributes as accurate as possible.   Certain features or specializations of the protocol are turned on or off depending on the specific attributes.

Attributes in **bold** are required.

# Generic Attributes

| Attribute | Value | Notes |
| --------- | ----- | ----- |
| debug | 1-5 | Optional.  Outputs debugging information with 1 providing only hard error outputs and 5 providing very detailed outputs of all aspects of the library's actions.  Usually 3 or 4 are more useful. |
| elem_count | an integer number of elements per tag | All tags are treated as arrays.   Tags that are not arrays are considered to have a length of one element.  This attribute determines how many elements are in the tag. |
| **elem_size** | an integer number of bytes per element | This attribute determines the size of a single element of the tag.  All tags are considered to be arrays, even those with only one entry.  Required. |
| **protocol** | ab_eip or ab-eip | Currently only supported for AB. Determines the type of the PLC protocol.|
| read_cache_ms | integer number of milliseconds to cache read data. | Use this attribute to cause the tag read operations to cache data the requested number of milliseconds.   This can be used to lower the actual number of requests against the PLC.  Example read_cache_ms=100 will result in read operations no more often than once every 100 milliseconds. |



# AB-Specific Attributes

| Attribute | Value | Notes |
| --------- | ----- | ----- |
| **cpu** | lgx | Tell the library that this tag is in a Control Logix-class PLC. |
|  | logix | synonym for `lgx` |
|  | controllogix | synonym for `lgx` |
|  | contrologix | synonym for `lgx` |
|  | compactlogix | synonym for `lgx` |
|  | clgx | synonym for `lgx` |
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
|  | micrologix800 | Tell the library that this tag is in a Micro800-class PLC. |
|  | mlgx800 | synonym for `micrologix800` |
|  | micro800 | synonym for `micrologix800` |
|  | micrologix | Tell the library that this tag is in a Micrologix PLC. |
|  | mlgx | synonym for `micrologix` |
| **gateway** | IP address or host name | This tells the library what host name or IP address to use for the PLC or the gateway to the PLC (in the case that the PLC is remote). |
| **name** | the full name of a tag, e.g. _TestBigTag[10,42]_ | This is the full name of the tag.   For program tags, prepend `Program:<program name>.` where `<program name>` is the name of the program in which the tag is created. |
| **path** | CIP path to PLC CPU.   I.e. 1,0 | This attribute is required for Compact Logix tags and for tags using a DH+ protocol bridge (i.e. a DHRIO module) to get to a PLC/5, SLC 500, or MicroLogix PLC on a remote DH+ link.  The attribute is ignored if it is not a DH+ bridge route, but will generate a warning if debugging is active.  Note that Micro800 connections may not have a path attribute. |
| plc | see `cpu` attribute | The attribute `plc` can be used in place of the attribute `cpu`. |
| use_connected_msg | 1 = use CIP connection, 0 = use UCMM | Control whether to use connected or unconnected messaging.  Only valid on Logix-class PLCs.   Connected messaging is required on Micro800 and DH+ bridged links. |


