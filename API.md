# C API Documentation

This page describes the C API.  Please see the examples directory in the source for code.

A tag is a named data element in a PLC.  Use of the term _named_ might be a little strong.  Some protocols use numbered data files or just numbered register addresses.

The _plc_tag_ data type is an opaque pointer.  Behind it, all the data necessary to support the tag is hidden.  

Tags are not transparent to the network.  You must read a tag explicitly in order to get the data from the PLC.  Similarly any changes to a tag's data must be explicitly written.  

Tags are treated like arrays.  A tag that contains a single data element is treated like an array of size one.

Most functions return a status code.   It will be one of the following:

* PLCTAG_STATUS_PENDING (1) - Operation in progress. Not an error.
* PLCTAG_STATUS_OK (0) - No error.
* PLCTAG_ERR_NULL_PTR (-1) - A null pointer was found during processing.  Often this is returned when an argument is null.
* PLCTAG_ERR_OUT_OF_BOUNDS (-2) - An attempt to access a value outside of the allow limits was made.  Usually this is in conjunction with accessing a data word in a tag.
* PLCTAG_ERR_NO_MEM (-3) - Unable to allocate memory.
* PLCTAG_ERR_LL_ADD (-4) - Unable to add to a linked list internally.  
* PLCTAG_ERR_BAD_PARAM (-5) - Illegal or unknown parameter value.
* PLCTAG_ERR_CREATE (-6) - Error creating a tag or internal value.
* PLCTAG_ERR_NOT_EMPTY (-7) 
* PLCTAG_ERR_OPEN (-8) - Error opening a socket or other OS-level item.
* PLCTAG_ERR_SET (-9) - Error setting socket options or similar.
* PLCTAG_ERR_WRITE (-10) - Error writing.
* PLCTAG_ERR_TIMEOUT (-11) - Operation did not complete in the time allowed.
* PLCTAG_ERR_TIMEOUT_ACK (-12) - Did not receive an ACK in the time allowed.
* PLCTAG_ERR_RETRIES (-13) - Exceeded allowed number of retries.
* PLCTAG_ERR_READ (-14) - Error reading.
* PLCTAG_ERR_BAD_DATA (-15) - Garbled or unexpected response from remote system.
* PLCTAG_ERR_ENCODE (-16) - Unable to encode part of the transaction.
* PLCTAG_ERR_DECODE (-17) - Unable to decode part of the returned transaction.
* PLCTAG_ERR_UNSUPPORTED (-18) - Unsupported operation (i.e. tag type does not support the operation).
* PLCTAG_ERR_TOO_LONG (-19) - Argument too long. Usually a string or name.
* PLCTAG_ERR_CLOSE (-20) - Error closing a socket or similar OS construct.
* PLCTAG_ERR_NOT_ALLOWED (-21) - Operation not permitted.
* PLCTAG_ERR_THREAD (-22) - Unable to set up background thread.
* PLCTAG_ERR_NO_DATA (-23) - No data received.
* PLCTAG_ERR_THREAD_JOIN (-24) - Unable to join with thread.
* PLCTAG_ERR_THREAD_CREATE (-25) - Unable to create thread.
* PLCTAG_ERR_MUTEX_DESTROY (-26) - Error while attempting to destroy OS-level mutex.
* PLCTAG_ERR_MUTEX_UNLOCK (-27) - Error while attempting to unlock mutex.
* PLCTAG_ERR_MUTEX_INIT (-28) - Error while attempting to initialize mutex.
* PLCTAG_ERR_MUTEX_LOCK (-29) - Error while attempting to lock mutex.
* PLCTAG_ERR_NOT_IMPLEMENTED (-30) - Tag operation not implemented.
* PLCTAG_ERR_BAD_DEVICE (-31) - Illegal or unknown value for device type (CPU).
* PLCTAG_ERR_BAD_GATEWAY (-32) - Garbled or unknown gateway IP.
* PLCTAG_ERR_REMOTE_ERR (-33) - Error reported from remote end.
* PLCTAG_ERR_NOT_FOUND (-34) - Operation failed due to target object not found.
* PLCTAG_ERR_ABORT (-35) - Operation aborted.
* PLCTAG_ERR_WINSOCK (-36) - (Windows only) Error initializing/terminating use of Windows sockets.




### Creating a Tag

In order to create a tag, you must know what protocol you are going to use and any arguments that that protocol requires.  The entire set of information for accessing a tag is contained in a string that is passed to the _plc_tag_create_ function.  This string is formatted in a manner similar to a URL.  It is composed of key-value pairs delimited by ampersands.


***


```c
plc_tag plc_tag_create(const char *attrib_str);
```

**Returns** an opaque pointer to a tag in most cases.  If there was an error that prevented any creation of the tag at all (i.e. no memory), a NULL pointer will be returned.

The _attrib_str_ argument depends on the protocol type.  It is not copied or kept internally, the caller is responsible for managing it.  For AB EIP, the following values apply:

**Allen-Bradley EIP-specific Options**

* **protocol**=ab_eip - **Required.**  Currently only ab_eip supported.
* **gateway**=192.168.1.42 - **Required.** IP address of the gateway for this protocol.  Could be the IP address of the PLC you want to access.
* **path**=1,0 - **Required for LGX, Optional for PLC/SLC/MLGX** IOI path to access the PLC from the gateway.  This example translates as _BACKPLANE_->_SLOT 0_.
* **cpu**=LGX - **Required.** Case-insensitive.  Can be any one of _compactlogix_, _clgx_, _lgx_, _controllogix_, _contrologix_ (I kant spel), _flexlogix_, or _flgx_.
* **elem_size**=4 - **Required.** The size of an element in bytes.  The tag is assumed to be composed of elements of the same size.   For structure tags, use the total size of the structure.
* **elem_count**=10 - **Optional.** The number of elements in the array.  This defaults to one (1).
* **name**=myDINTArray - **Required** The textual name of the tag to access.  The name is anything allowed by the protocol.  E.g. _myDataStruct.rotationTimer.ACC_, myDINTArray[42] etc.
* **share_session**=1 - **Optional.** Defaults to 1.  This enables/disables the tag from sharing a TCP connection with other tags that have the exact same gateway.

**Note** The _share_session_ option is somewhat dangerous. A value of one (1) is default and will allow all tags created with the same gateway (that want shared sessions) to use the same TCP socket to connect to the gateway.  A value of zero (0) will create a new TCP socket for the tag.  PLCs often have extremely limited TCP resources, so use zero carefully and do a lot of testing first.  PCs have far more network stack resources than PLCs.  Even relatively modern PLCs can be overwhelmed by reading 100 tags frequently.  A relatively new ENBT module for an Allen-Bradley/Rockwell ControlLogix system can only support 64 TCP connections.

**Example**

```c
plc_tag tag = plc_tag_create("protocol=ab_eip&gateway=192.168.1.42&path=1,0&cpu=LGX&elem_size=4&elem_count=10&name=myDINTArray");
```


***

### Destroying a Tag

Tags use internal resources and must be freed.  **DO NOT** use _free()_.  Tags are more than a single block of memory internally (though we'd like that level of simplicity).  To free a tag, the _plt_tag_destroy_ function must be called:

```c
int plc_tag_destroy(plc_tag tag);
```
**Returns** an error code from above.  

***



### Controlling Multithreaded Access to a Tag

Internally, the library is not designed for multithreaded use.  So, you need to wrap access to 
API functions with a mutex or something similar.  The C API provides _plc_tag_lock_ and _plc_tag_unlock_ for use with C/C++.  However, if you are using a wrapper like Java, you should use the native synchronization facilities of that language!

We did go down the path of trying to make the API calls work multithreaded but realized quickly that
the way the API is structured makes this pointless.  For example, if you call _plc_tag_read_ from two different threads simultaneously, you must block access until the read completes **and** you read back 
your data from the tag.

In the example code, there is a small program, multithread.c, that illustrates the use of the built-in locking.

```c
int plc_tag_lock(plc_tag tag);
int plc_tag_unlock(plc_tag tag);
```
**Returns** an error code.  

Use it like this (example taken from multithread_plc5.c):

```c
	do {
		rc = plc_tag_lock(tag);
			
		if(rc != PLCTAG_STATUS_OK) {
			value = 1000;
			break; /* punt, no lock */
		} 

		rc = plc_tag_read(tag, DATA_TIMEOUT);

		if(rc != PLCTAG_STATUS_OK) {
			value = 1001;
		} else {
			value =  plc_tag_get_float32(tag,0);
		
			/* increment the value */
			value = (value > 500.0 ? 0.0 : value + 1.5);
			
			/* yes, we should be checking this return value too... */
			plc_tag_set_float32(tag, 0, value);
			
			/* write the value */
			rc = plc_tag_write(tag, DATA_TIMEOUT);
		}
		
		/* yes, we should look at the return value */
		plc_tag_unlock(tag);
	} while(0);
```


***


### Aborting an Operation

In some cases, the application using the library may decide to termination a pending operation on the tag.  For instance, if the tag operation was done without a timeout value, the application will do the timeout itself and will call the _plc_tag_abort_ function to stop any operation in progress.  This frees up resources internally.  The only operations that are not immediate are read and write.

```c
int plc_tag_abort(plc_tag tag);
```
**Returns** an error code from above.  

***

### Reading a Tag

Reading a tag brings the data at the time of read into the local memory of the PC running the library.  The data is not automatically kept up to date.  If you need to find out the data periodically, you need to read the tag periodically.

```c
int plc_tag_read(plc_tag tag, int timeout);
```
**Args**
* **tag** - the opaque pointer to the tag data structure created by calling _plc_tag_create_.
* **timeout** - A timeout value in milliseconds.  If the value is zero, the function will set up the read request and immediately return.  If the timeout value is greater than zero, then the function will wait up to that number of milliseconds for the read operation to complete.  If the read does not complete in the timeout period, the operation will be aborted and the function will return _PLCTAG_ERR_TIMEOUT_.

**Returns** the status code (one of the ones above).  _PLCTAG_STATUS_OK_ will be returned if the read operation completed successfully.  If the timeout was zero, the function will usually return _PLCTAG_STATUS_PENDING_.  If there was a failure or error, the appropriate status code will be returned.


***

### Retrieving Tag Status

The status of a tag can be retrieved with the _plc_tag_status_ function.  If there is an operation pending, this will return _PLCTAG_STATUS_PENDING_.  All API operations set the tag status.  

```c
int plc_tag_status(plc_tag tag);
```
**Returns** the status code representing the current tag status.


***

### Writing a Tag

A tag can be written to the target PLC with the _plc_tag_write_ function.  The _plc_tag_set_XXX_ functions should be called first in order to set the data. 

**Note:** If you are accessing a tag in a Logix-class PLC, the type encoding rules for AB are quite
arcane.  In order to work around this, if you write before reading, a read will be transparently done
first to get the type encoding data for the tag.

As for _plc_tag_read_, a timeout value is passed.  If it is zero, then the write operation queues the operation for later completion and returns immediately.

```c
int plc_tag_write(plc_tag tag, int timeout);
```
**Returns** the status of the operation.  Return values as for _plc_tag_read_.


***

### Retrieving Tag Size

The _plc_tag_size_ function retrieves the size of the tag in bytes.  If there is an error (they are negative) that will be returned instead.

```c
int plc_tag_get_size(plc_tag tag);
```
**Returns** The size of the tag data in bytes or the error code (negative values).


***

### Data Accessor Functions

The following functions support getting and setting integer and floating point values from or in a tag.

The getter functions return the value of the size in the function name from the tag at the **byte** offset in the tag's data.

The setter functions do the opposite and put the passed value (using the appropriate number of bytes) at the passed byte offset in the tag's data.

Unsigned getters return the appropriate INT_MAX value for the type size on error.  I.e. _plc_tag_get_uint16_ 
returns 65535 if there is an error.  You can check for this value and then call _plc_tag_status_ to determine what went wrong.  Signed getters return the appropriate INT_MIN value on error.

Setters return one of the status codes above.  If there is no error then _PLCTAG_STATUS_OK_ will be returned.

**NOTE** the implementation of the floating point getter and setter may not be totally portable.  Please test before use on big-endian machines.

All getters and setters convert their data into the correct endian type.  A setter will convert the host endian data into the target endian data.  A getter will convert the target endian data it retrieves into the host endian format.

```c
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
```