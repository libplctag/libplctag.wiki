# C API Documentation

This page describes the C API.  Please see the examples directory in the source for code.

A tag is a named data element in a PLC.  Use of the term _named_ might be a little strong.  Some protocols use numbered data files or just numbered register addresses.

The _plc_tag_ data type is an opaque pointer.  Behind it, all the data necessary to support the tag is hidden.  

Tags are not transparent to the network.  You must read a tag explicitly in order to get the data from the PLC.  Similarly any changes to a tag's data must be explicitly written.  

Tags are treated like arrays.  A tag that contains a single data element is treated like an array of size one.

Most functions return a status code.   It will be one of the following:



### Creating a Tag

In order to create a tag, you must know what protocol you are going to use and any arguments that that protocol requires.  The entire set of information for accessing a tag is contained in a string that is passed to the _plc_tag_create_ function.  This string is formatted in a manner similar to a URL.  It is composed of key-value pairs delimited by ampersands.


***


```c
plc_tag plc_tag_create(const char *attrib_str);
```

The _attrib_str_ argument depends on the protocol type.  For AB EIP, the following values apply:

* **protocol**=ab_eip - **Required.**  Currently only ab_eip supported.
* **gateway**=192.168.1.42 - **Required.** IP address of the gateway for this protocol.  Could be the IP address of the PLC you want to access.
* **path**=1,0 - **Required.** IOI path to access the PLC from the gateway.  This example translates as _BACKPLANE_->_SLOT 0_.
* **cpu**=LGX - **Required.** Case-insensitive.  Can be any one of _compactlogix_, _clgx_, _lgx_, _controllogix_, _contrologix_ (I kant spel), _flexlogix_, or _flgx_.
* **elem_size**=4 - **Required.** The size of an element in bytes.  The tag is assumed to be composed of elements of the same size.   For structure tags, use the total size of the structure.
* **elem_count**=10 - **Optional.** The number of elements in the array.  This defaults to one (1).
* **name**=myDINTArray

**Example**

```c
int rc = plc_tag_create("protocol=ab_eip&gateway=192.168.1.42&path=1,0&cpu=LGX&elem_size=4&elem_count=10&name=myDINTArray");
```


***


int plc_tag_abort(plc_tag tag);
int plc_tag_destroy(plc_tag tag);
int plc_tag_read(plc_tag tag, int timeout);
int plc_tag_status(plc_tag tag);
int plc_tag_write(plc_tag tag, int timeout);

int plc_tag_get_size(plc_tag tag);

uint32_t plc_tag_get_uint32(plc_tag tag, int offset);
int plc_tag_set_uint32(plc_tag tag, int offset, uint32_t val);

int32_t plc_tag_get_int32(plc_tag tag, int offset);
int plc_tag_set_int32(plc_tag, int offset, int32_t val);

uint16_t plc_tag_get_uint16(plc_tag tag, int offset);
int plc_tag_set_uint16(plc_tag tag, int offset, uint16_t val);

int16_t plc_tag_get_int16(plc_tag tag, int offset);
int plc_tag_set_int16(plc_tag, int offset, int16_t val);

uint8_t plc_tag_get_uint8(plc_tag tag, int offset);
int plc_tag_set_uint8(plc_tag tag, int offset, uint8_t val);

int8_t plc_tag_get_int8(plc_tag tag, int offset);
int plc_tag_set_int8(plc_tag, int offset, int8_t val);

float plc_tag_get_float32(plc_tag tag, int offset);
int plc_tag_set_float32(plc_tag tag, int offset, float val);