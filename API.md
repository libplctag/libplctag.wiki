- [C API Documentation (2.7.4 API)](#c-api-documentation-274-api)
	- [Tag Model](#tag-model)
	- [Status Codes](#status-codes)
		- [Printing Status Codes](#printing-status-codes)
	- [Versions and Checking Library Compatibility](#versions-and-checking-library-compatibility)
	- [Experimental API](#experimental-api)
	- [Tag Life Cycle](#tag-life-cycle)
		- [Creating a Tag Handle](#creating-a-tag-handle)
			- [Example](#example)
		- [Creating a Tag from an Existing Tag](#creating-a-tag-from-an-existing-tag)
		- [Sharing a Tag Handle](#sharing-a-tag-handle)
		- [Destroying a Tag](#destroying-a-tag)
		- [Shutting Down the Library](#shutting-down-the-library)
	- [Callbacks](#callbacks)
		- [Event Callback](#event-callback)
		- [Log Callback](#log-callback)
	- [Controlling Multi-threaded Access to a Tag](#controlling-multi-threaded-access-to-a-tag)
	- [Aborting an Operation](#aborting-an-operation)
	- [Reading a Tag](#reading-a-tag)
			- [Args](#args)
	- [Retrieving Tag Status](#retrieving-tag-status)
	- [Writing a Tag](#writing-a-tag)
	- [Retrieving/Setting Tag Size](#retrievingsetting-tag-size)
	- [Getting Tag Data Elements](#getting-tag-data-elements)
		- [Tag Data Accessors](#tag-data-accessors)
			- [64-bit Integer Accessors.](#64-bit-integer-accessors)
			- [32-bit Integer Accessors](#32-bit-integer-accessors)
			- [16-bit Integer Accessors](#16-bit-integer-accessors)
			- [8-bit Integer Accessors](#8-bit-integer-accessors)
			- [Bit Accessors](#bit-accessors)
			- [64-bit Floating Point Accessors](#64-bit-floating-point-accessors)
			- [32-bit Floating Point Accessors](#32-bit-floating-point-accessors)
		- [Handling Single Bits](#handling-single-bits)
		- [Handling Strings](#handling-strings)
			- [Reading A String](#reading-a-string)
			- [Writing A String](#writing-a-string)
			- [Getting A String Length](#getting-a-string-length)
			- [Getting A String Capacity](#getting-a-string-capacity)
			- [Getting the Space Occupied by a String](#getting-the-space-occupied-by-a-string)
		- [Handling Raw Bytes](#handling-raw-bytes)
			- [Reading Raw Bytes](#reading-raw-bytes)
			- [Writing Raw Bytes](#writing-raw-bytes)
		- [Tag Internal Attribute Functions](#tag-internal-attribute-functions)
		- [Connection Status](#connection-status)
	- [Debugging](#debugging)
		- [Setting Global Debug Level](#setting-global-debug-level)
		- [Getting Global Debug Level](#getting-global-debug-level)
		- [Module-Specific Debug Control](#module-specific-debug-control)
			- [Available Debug Modules](#available-debug-modules)
			- [Setting Module Debug Level](#setting-module-debug-level)
			- [Getting Module Debug Level](#getting-module-debug-level)

# C API Documentation (2.7.4 API)

This page describes the C API.  Please see the examples directory in the source for code.

A tag is a named data element in a PLC.  Use of the term _named_ might be a little strong.  Some protocols use numbered data files or just numbered register addresses.  Older PLCs such as AB PLC/5, SLC and MicroLogix use a form of logical addressing.

The library provides access to individual tags _or fields within them_ with PLCs.  The tag is the fundamental unit that the library uses.   The PLCs themselves are not represented directly in the library API.   This is to easier support applications that need to monitor and manipulate data across a network of PLCs.

Tags are treated like arrays.  A tag that contains a single data element is treated like an array of size one.

## Tag Model

Before describing the concrete parts of the API a brief explanation of the model is needed.   The library models each tag, or field within a tag, as an individual handle that your program can use.   There is no exposed concept of a PLC.  Just tags.

A tag is a local reference to a region of PLC memory.  Depending on the PLC type and protocol the region may be named. For some protocols, the region is simply a type and register number (e.g. Modbus).  For other protocols, it is a name, possible array element, field names etc. (e.g. a CIP-based PLC).

The library provides functions to retrieve and set the values in the PLC's memory as well as many functions to extract and set specific data elements within a tag.  Note that a tag may not correspond directly to a named area in a PLC.  For instance, `MyNiftyArray[14]` with a length of 2 elements will get elements `MyNiftyTag[14]` and `MyNiftyTag[15]` from the tag `MyNiftyTag`.  Tags are referenced by an integer (32-bit) tag handle.

Tag handles are designed to be very long lived.   They can live weeks or months.   In order to use the library to its full potential, it is important to note this.   Setting up and tearing down connections to a PLC are the heaviest operations possible.   They take significant time and multiple packets to handshake the connection set up.  The library automatically closes PLC connections after periods of no use (30 seconds by default, set with `connection_inactivity_timeout_ms` / `ConnectionInactivityTimeoutMs`) and automatically reopens them when you try to do something with a tag handle.

**Performance Tip:** Avoid creating and destroying tag handles often.

Your program directly controls the lifetime of a handle.   It opens a handle to a PLC tag through the `plc_tag_create()` or `plc_tag_create_ex()` functions and frees the resources used with the `plc_tag_destroy()` function.   All other resources are handled internally within the library.  Tag handles are positive 32-bit integers, about two billion of them.  You will likely run into system constraints such as available memory, network bandwidth and CPU long before exhausting the internal limits of the library.

The lowest level of access to a tag is via the `plc_tag_read()` and `plc_tag_write()` operations.   In most cases you must explicitly call these functions to write to the PLC or read from the PLC.   There are also attributes that can be passed when creating a tag handle to make it either automatically write to the PLC when the local copy of the tag is updated or read from the PLC periodically, or both.  See the wiki page on [auto sync tag string attributes](https://github.com/libplctag/libplctag/wiki/Tag-String-Attributes#optional-generic-auto-sync-attributes) for more information.

## Status Codes

Most functions return a status code.  The type of the status code is `plctag_error_code_t`.  It will be one of the following (the numeric value is given in parentheses):

- PLCTAG_STATUS_PENDING (1) - Operation in progress. Not an error.
- PLCTAG_STATUS_OK (0) - No error.  The operation was successful or the state of the tag is good.
- PLCTAG_ERR_ABORT (-1) - The operation was aborted.
- PLCTAG_ERR_BAD_CONFIG (-2) - the operation failed due to incorrect configuration.  Usually returned from a remote system.
- PLCTAG_ERR_BAD_CONNECTION (-3) - the connection failed for some reason.  This can mean that the remote PLC was power cycled, for instance.
- PLCTAG_ERR_BAD_DATA (-4) - the data received from the remote PLC was undecipherable or otherwise not able to be processed.  Can also be returned from a remote system that cannot process the data sent to it.
- PLCTAG_ERR_BAD_DEVICE (-5) - usually returned from a remote system when something addressed does not exist.
- PLCTAG_ERR_BAD_GATEWAY (-6) - usually returned when the library is unable to connect to a remote system.
- PLCTAG_ERR_BAD_PARAM (-7) - a common error return when something is not correct with the tag creation attribute string.
- PLCTAG_ERR_BAD_REPLY (-8) - usually returned when the remote system returned an unexpected response.
- PLCTAG_ERR_BAD_STATUS (-9) - usually returned by a remote system when something is not in a good state.
- PLCTAG_ERR_CLOSE (-10) - an error occurred trying to close some resource.
- PLCTAG_ERR_CREATE (-11) - an error occurred trying to create some internal resource.
- PLCTAG_ERR_DUPLICATE (-12) - an error returned by a remote system when something is incorrectly duplicated (i.e. a duplicate connection ID).
- PLCTAG_ERR_ENCODE (-13) - an error was returned when trying to encode some data such as a tag name.
- PLCTAG_ERR_MUTEX_DESTROY (-14) - an internal library error.  It would be very unusual to see this.
- PLCTAG_ERR_MUTEX_INIT (-15) - as above.
- PLCTAG_ERR_MUTEX_LOCK (-16) - as above.
- PLCTAG_ERR_MUTEX_UNLOCK (-17) - as above.
- PLCTAG_ERR_NOT_ALLOWED (-18) - often returned from the remote system when an operation is not permitted.
- PLCTAG_ERR_NOT_FOUND (-19) - often returned from the remote system when something is not found.
- PLCTAG_ERR_NOT_IMPLEMENTED (-20) - returned when a valid operation is not implemented.
- PLCTAG_ERR_NO_DATA (-21) - returned when expected data is not present.
- PLCTAG_ERR_NO_MATCH (-22) - similar to NOT_FOUND.
- PLCTAG_ERR_NO_MEM (-23) - returned by the library when memory allocation fails.
- PLCTAG_ERR_NO_RESOURCES (-24) - returned by the remote system when some resource allocation fails.
- PLCTAG_ERR_NULL_PTR (-25) - usually an internal error, but can be returned when an invalid handle is used with an API call.
- PLCTAG_ERR_OPEN (-26) - returned when an error occurs opening a resource such as a socket.
- PLCTAG_ERR_OUT_OF_BOUNDS (-27) - usually returned when trying to write a value into a tag outside of the tag data bounds or reading a value outside of the tag data bounds.
- PLCTAG_ERR_READ (-28) - returned when an error occurs during a read operation.  Usually related to socket problems.
- PLCTAG_ERR_REMOTE_ERR (-29) - an unspecified or untranslatable remote error causes this.
- PLCTAG_ERR_THREAD_CREATE (-30) - an internal library error.  If you see this, it is likely that everything is about to crash.
- PLCTAG_ERR_THREAD_JOIN (-31) - another internal library error.  It is very unlikely that you will see this.
- PLCTAG_ERR_TIMEOUT (-32) - an operation took too long and timed out.
- PLCTAG_ERR_TOO_LARGE (-33) - more data was returned than was expected.
- PLCTAG_ERR_TOO_SMALL (-34) - insufficient data was returned from the remote system.
- PLCTAG_ERR_UNSUPPORTED (-35) - the operation is not supported on the remote system.
- PLCTAG_ERR_WINSOCK (-36) - a Winsock-specific error occurred (only on Windows).
- PLCTAG_ERR_WRITE (-37) - an error occurred trying to write, usually to a socket.
- PLCTAG_ERR_PARTIAL (-38) - partial data was received or something was unexpectedly incomplete.
- PLCTAG_ERR_BUSY (-39) - the operation cannot be performed as some other operation is taking place.

### Printing Status Codes

Use the `plc_tag_decode_error()` API function to print out status codes.   It just translates the status code above to the string equivalent.

```c
const char *plc_tag_decode_error(int err);
```

The string returned is a static C-style string. You may copy it, but do not attempt to free it in your program.

***

## Versions and Checking Library Compatibility

The libplctag code guarantees compatibility across versions within some limits.  The version of the library breaks down into three parts:

- A major version.   This indicates a high level API version.   Different major version are _not_ guaranteed to be compatible with each other.   There has been only one such change in the history of libplctag.
- A minor version.   This indicates an API feature level.   Addition of new API features will come with a higher minor version.   API features are never removed on a minor version bump.  We hold the guarantee that if you code to minor version X, your code will work with minor version X+1, X+2... as long as the major version is the same.
- A patch version.  This increments for either non-API feature additions or bug fixes.  Note that non-API feature additions can be significant, such as the addition of Modbus TCP support!

An example of a version is **2.1.9**.   This is:

- Major version 2 of the overall API.  This is a breaking change compared to version 1.
- Minor version 1 of the overall API.  There are several feature additions compared to 2.0.x such as the callback, bit handling and log handling API functions.
- Patch version 9.  This is the ninth incremental patch version and contains both bug fixes and non-API feature additions over previous releases.

If you need at least a specific version of the library, the `plc_tag_check_lib_version()` function can help.   It takes three integer parameters: a major version number, a minor version number, and a patch version number.   These are used in SemVer-like fashion.  The function will return `PLCTAG_STATUS_OK` if the following are true and `PLCTAG_ERR_UNSUPPORTED` if the following are not all true:

- The version major value you request is exactly the same as the library's version major value.
- The version minor value you request is less than or equal to the library's version minor value.
- The patch version is:
  - less than or equal to the library's version _if_ the minor version you request is the same as the library's version.
  - is ignored if the minor version you request is less than the library's minor version.

```c
int plc_tag_check_lib_version(int req_major, int req_minor, int req_patch);
```

It is strongly recommended that you start off your programs or wrappers with a call to `plc_tag_check_lib_version()` if you use dynamic linking to get the C library!

## Experimental API

Some functions are marked with the `LIBPLCTAG_EXPERIMENTAL` attribute in the header.  On GCC and Clang this expands to a `__attribute__((deprecated(...)))` annotation; on MSVC it expands to `__declspec(deprecated(...))`.  On unknown compilers the attribute expands to nothing.

A function marked `LIBPLCTAG_EXPERIMENTAL` will generate a compiler deprecation warning when called.  It is available for use but its signature or behavior may change between releases without a major version bump.  Do not rely on it for production code unless you are prepared to update call sites on upgrade.

## Tag Life Cycle

### Creating a Tag Handle

In order to create a tag handle, you must know what protocol you are going to use and any arguments that that protocol requires.  The entire set of information for accessing a tag is contained in a string that is passed to one of the `plc_tag_create()` or `plc_tag_create_ex()` functions.  This string is formatted in a manner similar to a URL.  It is composed of key-value pairs delimited by ampersands.   **Note that calling one of these functions does not create a tag in the PLC**.  They create or open a handle to a tag or field within a tag that already exists in the PLC.

Use the second function if you need to create a tag handle and immediately set a callback to catch events on it.  The first function is equivalent to calling the second function with _NULL_ for the callback and user data pointers.

```c
int32_t plc_tag_create(const char *attrib_str, int timeout);
int32_t plc_tag_create_ex(const char *attrib_str, void (*tag_callback_func)(int32_t tag_id, int event, int status, void *userdata), void *userdata, int timeout);
```

**Arguments** 

`attrib_str`: A C-style string (nul character terminated) that contains all the attributes needed to create the tag.  

`tag_callback_func`: a C function pointer to a callback function that will be used when various events within the tag's lifecycle are generated.   If you need events early in the tag's lifetime, use the extended create function.

`userdata`: A C void pointer value.   This will be passed to every invocation of the callback.   It is your responsibility to make sure that the pointer is always pointing to valid memory.   The library does not do anything with the pointer other than pass it back to you.  For systems such as Java that have garbage collected memory, you must only pass values that either are pinned so that the garbage collector does not move them or pass values that are not pointers.

`timeout`: a value in milliseconds.  A negative value is an error, `PLCTAG_ERR_BAD_PARAM`.  Greater than zero: the function waits up to that long for the tag handle creation to complete; if it does not, the new tag is destroyed and the function returns `PLCTAG_ERR_TIMEOUT`.   Most types of tags will automatically do a read before the create process is considered complete. Zero: the function returns the handle at once, usually before the underlying PLC connection is set up.  Use `plc_tag_status()` or the `PLCTAG_EVENT_CREATED` event to determine when the tag handle is ready for use; a tag whose create fails then stays, in error, until you destroy it. Generally connections are shared, so a second tag created against a given PLC may return almost immediately if the another tag is already connected to the same PLC.

**Returns** an integer handle to a tag in most cases.  If there was an error that prevented any creation of the tag at all (i.e. no memory), a negative value will be returned.  The value will be one of the above errors.  With a timeout greater than zero, a create that fails for any reason returns only the error: there is no handle, and the callback is never called.  One that succeeds delivers `PLCTAG_EVENT_CREATED` before it returns.

The _attrib_str_ argument depends on the protocol type.  The caller is responsible for managing the memory of the attribute string.  For tag string options see the [Tag String Attributes](https://github.com/libplctag/libplctag/wiki/Tag-String-Attributes) wiki page.

#### Example

```c
int32_t tag = plc_tag_create("protocol=ab_eip&gateway=192.168.1.42&path=1,0&cpu=LGX&elem_count=10&name=myDINTArray[0]", 1000);
```

### Creating a Tag from an Existing Tag

When you already have a tag handle open to a device, you can create additional tags against the same device and protocol without repeating all the connection attributes.  The new tag inherits the protocol and device connection from the source tag.

```c
int32_t plc_tag_create_from_tag(int32_t src_tag_id, const char *attrib_str,
                                void (*tag_callback_func)(int32_t tag_id, int event, int status, void *userdata),
                                void *userdata, int timeout);
```

**Arguments**

`src_tag_id`: The tag handle of an existing tag.  The new tag reuses the source tag's underlying connection to the device; it does not open or look up a connection of its own.  The source can be a data tag or an `@connection` tag, and the new tag can be either too.  A source with no connection, such as a system tag, produces `PLCTAG_ERR_NOT_ALLOWED`.

`attrib_str`: Additional attributes specific to the new tag (e.g. `name=MyOtherTag`).  `protocol` / `Protocol`, `gateway` / `Gateway`, `path` / `Path`, `plc` / `Plc` and `connection_group_id` / `ConnectionGroupId` come from the source tag's connection.  In `attrib_str` they are ignored, even when they name a different device.  The connection's own settings, such as `connection_inactivity_timeout_ms` / `ConnectionInactivityTimeoutMs`, are ignored there too; change them with `plc_tag_set_int_attribute()` (see [Shared connections](Tag-String-Attributes#shared-connections)).  Only `use_connected_msg` / `UseConnectedMsg` is checked: a value that does not match the connection makes the create fail with `PLCTAG_ERR_BAD_PARAM`.  For example, an `@connection` tag created with `use_connected_msg=0` on a ControlLogix has an unconnected connection, and a tag created from it must also give `use_connected_msg=0`: without it the new tag asks for connected messaging, the default, and gets `PLCTAG_ERR_BAD_PARAM`.

The new tag also takes the source tag's data encoding: the byte order attributes (`int16_byte_order` / `Int16ByteOrder`, `int32_byte_order` / `Int32ByteOrder`, `int64_byte_order` / `Int64ByteOrder`, `float32_byte_order` / `Float32ByteOrder`, `float64_byte_order` / `Float64ByteOrder`), the string attributes (`str_*`) and `write_pad_alignment_bytes` / `WritePadAlignmentBytes`.  Any of them named in `attrib_str` overrides the source's value for the new tag.  These describe the device's raw data, so they are set only when a tag is created.  A tag created with `plc_tag_create()` on a connection that already has tags does not inherit them; it gets the PLC type's defaults unless its own tag string sets them.

`tag_callback_func`: Optional callback function pointer (may be NULL).

`userdata`: Optional user-supplied pointer passed back to every callback invocation (may be NULL).

`timeout`: Milliseconds to wait for creation, as for `plc_tag_create()`: negative is an error, zero returns at once, greater than zero waits.

**Returns** an integer handle to the new tag (>0 on success, <0 on error with a `PLCTAG_ERR_xyz` code).

### Sharing a Tag Handle

With `find_or_create_tag=1` in the tag string, every create with that string returns the handle of one tag, so separate parts of a program can each "open" a PLC tag without the library making, connecting and reading a tag for each of them.  They share the tag's data, its attributes and its destroy.  `destroy_tag_after_idle_sec` / `DestroyTagAfterIdleSec` pairs well with it: no holder has to know when the others are done, because the library destroys the tag once nobody reads or writes it.  After any destroy, the old handle never works again; a create with the same string makes a new tag with a new handle.  See `find_or_create_tag` / `FindOrCreateTag` and `destroy_tag_after_idle_sec` / `DestroyTagAfterIdleSec` under [Tag Internal Attribute Functions](#tag-internal-attribute-functions).

The example program [`src/examples/shared_tag.c`](https://github.com/libplctag/libplctag/blob/release/src/examples/shared_tag.c) shows two parts of a program sharing a tag this way, the idle destroy, and how each part gets the tag back after it with a new handle.  It runs against `ab_server`.

### Destroying a Tag

Tags handles use internal resources and must be freed.  **DO NOT** use `free()`.  Tags are more than a single block of memory internally (though we'd like that level of simplicity).  To free a tag, the `plc_tag_destroy()` function must be called:

```c
int plc_tag_destroy(int32_t tag);
```

**Your program is responsible for creating and destroying tags when you are done with them!**  The library will manage all internal resources, but your program is responsible for determining when to destroy a tag handle.  The library hands out tag handles in sequence and does not reuse a handle until it has used all of the positive 32-bit values.  It never gives out a handle that is still in use.  The sequence continues across `plc_tag_shutdown()` and restart.

**Returns** an error code from above.

### Shutting Down the Library

Some wrappers and systems are not able to trigger the standard POSIX or Windows functions when the library is being unloaded or the program is shutting down.   In those cases, you can call:

```c
int32_t plc_tag_shutdown(void);
```

**Returns** `PLCTAG_STATUS_OK`, or an error code from above.  Called from inside a tag callback or the logging callback, it does nothing and returns `PLCTAG_ERR_NOT_ALLOWED`: callbacks can run on the library's own threads, and shutdown waits for those threads to exit.

After this function returns, the library will have cleaned up all internal threads and resources.   You can immediately turn around and call `plc_tag_create()` again and the library will start up again.

You do not need to destroy your tags first.  `plc_tag_shutdown()` destroys every tag still open: each one's callback gets `PLCTAG_EVENT_DESTROYED`, and later calls with their handles return an error.

***

## Callbacks

### Event Callback

The event callback API comprises three functions:

```c
int plc_tag_register_callback(int32_t tag_id, void (*tag_callback_func)(int32_t tag_id, int event, int status));
int plc_tag_register_callback_ex(int32_t tag_id, void (*tag_callback_func)(int32_t tag_id, int event, int status, void *userdata), void *userdata);
int plc_tag_unregister_callback(int32_t tag_id);
```

Each tag may have zero or one callback functions registered.   Attempting to register a callback on a tag with a callback will return the error `PLCTAG_ERR_DUPLICATE`.  A successful registration will return `PLCTAG_STATUS_OK`.
Attempting to unregister a callback from a tag without one will return `PLCTAG_ERR_NOT_FOUND`.  If there is a callback registered on the tag, it will be removed and `PLCTAG_STATUS_OK` returned.

You may only register one callback regardless of which register function you call.

To replace a callback, unregister the old one and register the new one while the tag is idle.  If a read or write is in flight, its events are dropped while no callback is registered, and events queued but not yet delivered when the new callback is registered go to the new callback, with the new user data.

The library provides a function to register a callback on a tag.   All event types are values of the `plctag_event_t` enum.  The following events generate a call to the callback function:

- PLCTAG_EVENT_CREATED (7) - The tag's create has ended.  The status is the result of the create.  Raised once per tag, and not to a callback registered after the create ended.  A timed create that fails returns only its error and never calls the callback.
- PLCTAG_EVENT_READ_STARTED (1) - A read of the tag has started: from `plc_tag_read()`, from the read cache, or automatic (`auto_sync_read_ms`).  A read refused before it starts raises this event with the error, and no READ_COMPLETED.
- PLCTAG_EVENT_READ_COMPLETED (2) - The read has ended.  The status is its result: OK, an error, `PLCTAG_ERR_TIMEOUT`, `PLCTAG_ERR_ABORT` if it was aborted, or `PLCTAG_ERR_BUSY` if new data for an automatic write ended it.
- PLCTAG_EVENT_WRITE_STARTED (3) - A write of the tag has started: from `plc_tag_write()` or automatic (`auto_sync_write_ms`).  Set the data before calling `plc_tag_write()`; this event is a notification, and data set in its callback is not guaranteed to be in the write.  A write refused before it starts raises this event with the error, and no WRITE_COMPLETED.
- PLCTAG_EVENT_WRITE_COMPLETED (4) - The write has ended.  The status is its result.
- PLCTAG_EVENT_ABORTED (5) - Deprecated and no longer raised.  An aborted read or write raises its COMPLETED event with `PLCTAG_ERR_ABORT`.
- PLCTAG_EVENT_DESTROYED (6) - The tag is being destroyed.  This is the last event of the tag.  It is not safe to call any API functions on the tag at this time.  This is purely for the callback to manage any application state.

A tag's events are delivered in the order they happen.  Delivery itself is best effort: the time between what raised an event and the callback is not fixed, and an application whose callback blocks or falls far behind can miss events.

This is the behavior from version 2.7.4.  Earlier versions differ, for example in what an abort, a timeout or a read answered from the read cache raises; see the [CHANGELOG](https://github.com/libplctag/libplctag/blob/release/docs/CHANGELOG.md).

In addition, connection lifecycle changes generate events with values starting at 100:

- PLCTAG_EVENT_CONN_STATUS_UP (100) - The underlying connection is established and ready for operations.
- PLCTAG_EVENT_CONN_STATUS_DOWN (101) - The connection is not established.
- PLCTAG_EVENT_CONN_STATUS_DISCONNECTING (102) - The connection is in the process of disconnecting.
- PLCTAG_EVENT_CONN_STATUS_CONNECTING (103) - The connection is in the process of being established.
- PLCTAG_EVENT_CONN_STATUS_IDLE_WAIT (104) - Waiting to reconnect after an idle disconnect.
- PLCTAG_EVENT_CONN_STATUS_ERR_WAIT (105) - Waiting to reconnect after an error.

Use `PLCTAG_EVENT_CONN_STATUS_OFFSET` (100) to test whether an event value is a connection status event: `if (event >= PLCTAG_EVENT_CONN_STATUS_OFFSET) { /* connection event */ }`.

`PLCTAG_EVENT_MAX` (105) is the highest defined event value and can be used for bounds checking.

The second callback type allows your application to pass a pointer-sized value and get it back when the callback is called.   **WARNING** If you use a language where objects can move in memory such as Java or .Net, you must make sure that the objects are pinned and cannot move! If you do not, you may crash the application.  The library has no idea that the garbage collector in those types of languages exists and has no way of correcting pointers.

Event callbacks have some restrictions:

1. Do not do anything that could block!  The callback is called from within very performance-sensitive code, while the tag's internal mutex is held.  That keeps another thread from removing the callback or its user data while it runs: `plc_tag_unregister_callback()` and `plc_tag_destroy()` on another thread wait for it to return.  The mutex is recursive, so the callback may call API functions on its own tag, but in the callback do not:
    - call `plc_tag_lock()`.  It returns `PLCTAG_ERR_NOT_ALLOWED`: it waits, with no timeout, for whoever holds the lock.
    - take an application lock that any thread holds while calling API functions on this tag.  The two lock orders are opposite and this deadlocks.  Copy what you need and hand it off without blocking instead.
    - wait for another thread that may call an API function on this tag, such as a synchronous post to a UI thread.  That is a deadlock.
    - call `plc_tag_create()`, `plc_tag_create_ex()`, `plc_tag_create_from_tag()`, `plc_tag_read()` or `plc_tag_write()` with a timeout greater than zero, on any tag.  It returns `PLCTAG_ERR_NOT_ALLOWED` and does nothing.  With a timeout of zero the call starts the operation and returns, which is allowed; its completion arrives as an event.
    - call API functions on another tag whose callback may call API functions on this tag.  Two such callbacks running at once on different threads deadlock.
    - call `plc_tag_shutdown()`.  It returns `PLCTAG_ERR_NOT_ALLOWED` and does nothing.
2. The callback function _may_ be called by an internal thread in the library.  Your code is responsible for ensuring safe access to the internals of your application.   Some events will result in the callback being called in the same thread that called the underlying API function.  For instance, when your code calls plc_tag_abort() during a read, the callback for the read's completion may be called in the same thread context.   If you are using asychronous calls to read and write tags, the callback will be called by one of the library's internal threads.   Do not assume either case!
3. The one callback receives all of the tag's events.   The event parameter passed to the callback function tells your application which event is happening.
4. A single tag's events are delivered in the order they were raised.  There is no ordering guarantee between the events of different tags.

Event callback functions should do as little as possible before returning and should do nothing that could block.

### Log Callback

You can redirect all logging to your own provided callback function.   The two API calls are:

```c
int plc_tag_register_logger(void (*log_callback_func)(int32_t tag_id, int debug_level, const char *message));
int plc_tag_unregister_logger(void);
```

You can only register one logger callback.   The entire library will use that callback to output logs instead of the default code which outputs to `stderr`.

The registration function `plc_tag_register_logger()` will return `PLCTAG_STATUS_OK` on successful registration of the callback.   If there is already a callback registered, it will return `PLCTAG_ERR_DUPLICATE`.   The function to remove the logging callback, `plc_tag_unregister_logger()` will return `PLCTAG_STATUS_OK` on success and `PLCTAG_ERR_NOT_FOUND` if there was no logging function registered.  Called from inside the logging callback, both return `PLCTAG_ERR_NOT_ALLOWED`.

Log messages are sent to the callback as they would be printed on stderr normally.   The arguments are as follows:

- `tag_id` The tag handle of the tag to which the message applies, if that is applicable.  Some messages are sent from background tasks or for things that are not specific to a single tag.
- `debug_level` The debug level of the originating debug printout statement.  This will let you know if the message is a warning, informational or merely detailed debugging.  This level will be filtered by the global debug level setting.
- `message` The text string of the log message.   This string is *NOT* owned by the application.  It is owned by the library.   If you need to store it or change it, you must make a copy and modify or store that.   Do not free the string.  The library will manage it.

**WARNING** There are some important restrictions on logging callback functions:

- The logging callback will be called from multiple threads, sometimes simultaneously!  Your code must be thread aware and thread-safe.
- The logging callback will be called with one or more mutexes held in almost all cases.   **You must not call any tag API functions other than** `plc_tag_decode_error()`.   If you do there is a large chance that the library will hang.  Log messages raised by library calls made from inside the callback are not passed to the callback; they are dropped.  `plc_tag_register_logger()`, `plc_tag_unregister_logger()`, `plc_tag_shutdown()`, `plc_tag_lock()`, and creates, reads and writes with a timeout greater than zero return `PLCTAG_ERR_NOT_ALLOWED` there.
- Logging messages come from deep within the library's core routines.  Many of these are very delay sensitive.   Do not do anything that would block or delay the return of the logging callback to the library!
- The message string passed to your callback function will be managed by the library.  Do not attempt to free its memory or modify the string.   If you need to do modifications, make your own copy and return.

***

## Controlling Multi-threaded Access to a Tag

The library is designed for multi-threaded use, but only within single API calls.  If more than one thread uses a tag, put a lock of your own, such as a mutex or whatever your language provides, around each sequence of API calls that belongs together.  Do not take that lock in a tag callback: that can deadlock, see [Event Callback](#event-callback).

**Deprecated:** `plc_tag_lock()` and `plc_tag_unlock()` still work, but do not use them in new code.  The rest of this section describes them for programs that already do.

**WARNING:** Do not use `plc_tag_lock()` and `plc_tag_unlock()` in a callback function!  The callback is called with internal mutexes held and would deadlock if it waited for the tag lock; `plc_tag_lock()` returns `PLCTAG_ERR_NOT_ALLOWED` there.  These two functions are only for use in your application code.  The library will manage its own internal locking.

`plc_tag_lock()` returns `PLCTAG_ERR_NOT_ALLOWED` on a tag with `destroy_tag_after_idle_sec` set: the library destroys such a tag on its own, and the application cannot know whether that has happened while it holds the lock.  If a locked tag is destroyed (by `plc_tag_destroy()`, by another holder of a `find_or_create_tag=1` tag, or by `plc_tag_shutdown()`), the lock goes with it: `plc_tag_unlock()` returns `PLCTAG_ERR_NOT_FOUND`, and so does a `plc_tag_lock()` waiting for it.

`plc_tag_lock()` only excludes other threads that call `plc_tag_lock()`.  It does not stop the library from changing the tag data.  Values read with several getter calls while a read is in flight, or while auto-sync is on, can come from different PLC scans.

Do not use or change the tag data while a read or write is in flight:

- A setter during a read is overwritten by the reply.  The setter still returns `PLCTAG_STATUS_OK`.
- A getter during a read that takes several packets can see a mix of two PLC scans.
- A write copies the data when the request is built, not when `plc_tag_write()` is called.  A change made before the write ends may be sent, may be lost without an error, or, for a write that takes several packets, may leave the PLC with a mix of old and new values.

Wait for the operation to end, by its return value, by `plc_tag_status()`, or by the completion callback, before touching the data.

```c
int plc_tag_lock(int32_t tag);
int plc_tag_unlock(int32_t tag);
```

**Returns** an error code.

***

## Aborting an Operation

In some cases, the application using the library may decide to termination a pending operation on the tag.  For instance, if the tag operation was done without a timeout value, the application will do the timeout itself and will call the `plc_tag_abort()` function to stop any operation in progress.  This may free up resources internally.

Though this operation immediately returns, it may take some amount of time for the operation to clear any internal queues if it was in flight at the time of the call.  This is generally a very short period of time (milliseconds) and will not usually impact subsequent API calls.

A read or write in flight ends with its COMPLETED event and `PLCTAG_ERR_ABORT`.  With nothing in flight, `plc_tag_abort()` raises no event and returns `PLCTAG_STATUS_OK`.  An abort before the tag's create has ended fails the create, for good, with `PLCTAG_ERR_ABORT`.

An abort applies to the tag, not to one operation:

- If another thread starts a read or write at the same time, the abort may stop that new operation instead.  That operation ends with `PLCTAG_ERR_ABORT`.
- The tag is not guaranteed to be idle when `plc_tag_abort()` returns.  The callback for the COMPLETED event, or another thread, may already have started a new operation.

```c
int plc_tag_abort(int32_t tag);
```

**Returns** an error code from above.

***

## Reading a Tag

Reading a tag brings the data at the time of read into the local memory of the PC running the library.  The data is not automatically kept up to date.  If you need to find out the data periodically, you need to read the tag periodically.

```c
int plc_tag_read(int32_t tag, int timeout);
```

#### Args

- **tag** - the handle to the tag created by calling `plc_tag_create()`.
- **timeout** - A timeout value in milliseconds.  A negative value is an error, `PLCTAG_ERR_BAD_PARAM`.  If the value is zero, the function will set up the read request and immediately return; use `plc_tag_status()` or the `PLCTAG_EVENT_READ_COMPLETED` event to find out when it completes.  If the timeout value is greater than zero, then the function will wait up to that number of milliseconds for the read operation to complete.  If the read does not complete in the timeout period, the operation will be aborted and the function will return `PLCTAG_ERR_TIMEOUT`.

**Returns** the status code (one of the ones above).  `PLCTAG_STATUS_OK` will be returned if the read operation completed successfully.  If the timeout was zero, the function will usually return `PLCTAG_STATUS_PENDING`.  If there was a failure or error, the negative appropriate status code will be returned.

A read is refused with `PLCTAG_ERR_BUSY`, and nothing is sent, before the tag's create has ended, while another read or write of the tag is in flight, and while a tag with `auto_sync_write_ms` / `AutoSyncWriteMs` has new data not yet written.  On a tag whose create failed, it returns the create's error.

Do not use the tag data until the read ends.  See [Controlling Multi-threaded Access to a Tag](#controlling-multi-threaded-access-to-a-tag).

#### Read Caching

With the `read_cache_ms` / `ReadCacheMs` attribute set, a read inside the cache period returns `PLCTAG_STATUS_OK` without going to the PLC.  It raises `PLCTAG_EVENT_READ_STARTED` and `PLCTAG_EVENT_READ_COMPLETED` like any other read.  The cache is best-effort:

- Changes made with the setters and not yet written are kept by a cache hit, so a "read" can return data the PLC never had.  Write before reading.
- A read in flight while `read_cache_ms` / `ReadCacheMs` is changed, or while the tag is aborted, can restart the cache period after that change.


***

## Retrieving Tag Status

The status of a tag can be retrieved with the `plc_tag_status()` function.  If there is an operation pending, this will return `PLCTAG_STATUS_PENDING`.  All API operations set the tag status.

Because getters and setters also set the status, a successful getter on another thread can replace the error from a failed read or write.  On a tag shared between threads, use the return value of `plc_tag_read()` or `plc_tag_write()`, or the status passed to the completion callback, to learn how an operation ended.

```c
int plc_tag_status(int32_t tag);
```

**Returns** the status code representing the current tag status.

***

## Writing a Tag

A tag can be written to the target PLC with the `plc_tag_write()` function.  The `plc_tag_set_X()` functions should be called first in order to set the data.

**Note:** If you are accessing a tag in a Logix-class PLC, the type encoding rules for AB are quite
arcane.  In order to work around this, if you write before reading, a read will be transparently done
first to get the type encoding data for the tag.

As for `plc_tag_read()`, a timeout value is passed.  A negative value is an error, `PLCTAG_ERR_BAD_PARAM`.  If it is zero, the function queues the write for later completion and returns immediately; use `plc_tag_status()` or the `PLCTAG_EVENT_WRITE_COMPLETED` event to find out when it completes.  If it is greater than zero, the function waits up to that many milliseconds for the write to complete; if it does not, the write is aborted and the function returns `PLCTAG_ERR_TIMEOUT`.  A write is complete when the PLC has acknowledged it.

```c
int plc_tag_write(int32_t tag, int timeout);
```

**Returns** the status of the operation.  Return values as for _plc_tag_read_.  A write is refused with `PLCTAG_ERR_BUSY`, and nothing is sent, before the tag's create has ended and while another read or write of the tag is in flight.

Do not change the tag data until the write ends.  See [Controlling Multi-threaded Access to a Tag](#controlling-multi-threaded-access-to-a-tag).

***

## Retrieving/Setting Tag Size

The `plc_tag_get_size()` function retrieves the size of the tag in bytes.  If there is an error (they are negative) that will be returned instead.

On CIP PLCs a read sets the size to the data the PLC returned, so it can change from one read to the next, for example on a packed string array.  Before 2.7.4 it could grow but not shrink.

```c
int plc_tag_get_size(int32_t tag);
```

**Returns** The size of the tag data in bytes or the error code (negative values).

***

The `plc_tag_set_size()` function sets the underlying buffer size (in bytes) of the tag. This is considered an advanced API function call and generally should not be used unless you are working with raw CIP tags.

```c
int plc_tag_set_size(int32_t tag, int new_size);
```

**Arguments** The function takes a tag ID/handle and an integer for the new size.  If the new size is larger than the old size, the added elements may contain garbage data.   If the new size is smaller than the old size, then the higher offsets will be cut off and that data will be permanently lost.

**Returns** the previous size, in bytes, of the tag's internal data buffer or a negative value for any error.  Returns `PLCTAG_ERR_BUSY` if a read or write is in flight; the size only changes when the tag is idle.

## Getting Tag Data Elements

The following functions support getting and setting integer and floating point values from or in a tag.

The getter functions return the value of the size in the function name from the tag at the **byte** offset in the tag's data.

The setter functions do the opposite and put the passed value (using the appropriate number of bytes) at the passed byte offset in the tag's data.

Unsigned getters return the appropriate `UINT_MAX` value for the type size on error.  I.e. `plc_tag_get_uint16()`
returns 65535 (`UINT16_MAX`) if there is an error.  You can check for this value and then call _plc_tag_status_ to determine what went wrong.  Signed getters return the appropriate `INT_MIN` value on error.

Setters return one of the status codes above.  If there is no error then `PLCTAG_STATUS_OK` will be returned.

**NOTE** the implementation of the floating point getter and setter may not be totally portable.  Please test before use on big-endian machines.

All getters and setters convert their data into the correct endian type.  A setter will convert the host endian data into the target endian data.  A getter will convert the target endian data it retrieves into the host endian format.

### Tag Data Accessors


#### 64-bit Integer Accessors.

```c
uint64_t plc_tag_get_uint64(int32_t tag, int offset);
int plc_tag_set_uint64(int32_t tag, int offset, uint64_t val);

int64_t plc_tag_get_int64(int32_t tag, int offset);
int plc_tag_set_int64(int32_t, int offset, int64_t val);
```

#### 32-bit Integer Accessors

```c
uint32_t plc_tag_get_uint32(int32_t tag, int offset);
int plc_tag_set_uint32(int32_t tag, int offset, uint32_t val);

int32_t plc_tag_get_int32(int32_t tag, int offset);
int plc_tag_set_int32(int32_t, int offset, int32_t val);
```

#### 16-bit Integer Accessors

```c
uint16_t plc_tag_get_uint16(int32_t tag, int offset);
int plc_tag_set_uint16(int32_t tag, int offset, uint16_t val);

int16_t plc_tag_get_int16(int32_t tag, int offset);
int plc_tag_set_int16(int32_t, int offset, int16_t val);
```

#### 8-bit Integer Accessors

```c
uint8_t plc_tag_get_uint8(int32_t tag, int offset);
int plc_tag_set_uint8(int32_t tag, int offset, uint8_t val);

int8_t plc_tag_get_int8(int32_t tag, int offset);
int plc_tag_set_int8(int32_t, int offset, int8_t val);
```

#### Bit Accessors

```c
int plc_tag_get_bit(int32_t tag, int offset_bit);
int plc_tag_set_bit(int32_t tag, int offset_bit, int val);
```

#### 64-bit Floating Point Accessors

```c
double plc_tag_get_float64(int32_t tag, int offset);
int plc_tag_set_float64(int32_t tag, int offset, double val);
```

#### 32-bit Floating Point Accessors

```c
float plc_tag_get_float32(int32_t tag, int offset);
int plc_tag_set_float32(int32_t tag, int offset, float val);
```

### Handling Single Bits

There are two main ways to handle individual bits in the library for tags that are not BOOL types.

1. Do it yourself.   Pull down the word containing the bits you want to read and mask them off yourself.  This is fast and you can check multiple bits at the same time in one read operation.   However, writing is dangerous!  If there is anything other than your program writing to that word, you can overwrite other changes.  Note that the `plc_tag_get_bit()` and `plc_tag_set_bit()` functions work on any integer tag.
2. (on ControlLogix, CompactLogix and Micro8xx) you can suffix your tag name with a period and a number indicating the bit.  E.g. `protocol=ab-eip&gateway=....&name=MyIntTag.23`.   This example will get the 24th bit (counting starts at zero!).   You will only be able to read an write that single bit with the tag.
You can use most of the accessor functions and will get either 1 or 0 depending on the bit's state.   Writes are safe (at least as far as the CIP protocol allows) by internally sending a mask for OR-ing to set a bit and AND-ing to clear a bit.

### Handling Strings

The following API functions ease the use of strings.

```c
int plc_tag_get_string(int32_t tag_id, int string_start_offset, char *buffer, int buffer_length);
int plc_tag_set_string(int32_t tag_id, int string_start_offset, const char *string_val);
int plc_tag_get_string_length(int32_t tag_id, int string_start_offset);
int plc_tag_get_string_capacity(int32_t tag_id, int string_start_offset);
int plc_tag_get_string_total_length(int32_t tag_id, int string_start_offset);
```

#### Reading A String

```c
plc_tag_get_string(int32_t tag_id, int string_start_offset, char *buffer, int buffer_length);
```

This function retrieves a string from the internal tag buffer.  The client application or wrapper is responsible for managing the passed buffer memory.  **NOTE** do not use memory that can be moved independently of the application.  I.e. never use a managed block of memory because GC may move it while the C library is writing to it.  Bad things will happen.

**Args**

- **tag_id** - the handle to the tag created by calling `plc_tag_create()`.
- **string_start_offset** - the byte offset of the beginning of the string in the tag buffer.
- **buffer** - a character buffer in which to copy the tag data.  **NOTE** this needs to be sized such that a zero termination character can be added!  The string is copied as a C-style string regardless of how it is stored in the PLC.
- **buffer_length** - the length, in characters, of the buffer.  **NOTE** if **_buffer_length_** is smaller than the size of the string, only the string characters that fit will be copied.

**Return Values**

- **PLCTAG_ERR_NOT_FOUND** - returned if the tag ID/handle does not map to a valid tag.
- **PLCTAG_ERR_UNSUPPORTED** - returned if the tag type/PLC type does not have any string definition or is a type that cannot be accessed as a string such as a bit tag.
- **PLCTAG_ERR_NO_DATA** - Returned if the tag data buffer is empty or missing.
- **PLCTAG_ERR_OUT_OF_BOUNDS** - Returned if the tag data will be off the end of the internal tag buffer.

#### Writing A String

```c
int plc_tag_set_string(int32_t tag_id, int string_start_offset, const char *string_val);
```

This function sets the string in the tag buffer to the value passed as a C-style string (zero-terminated).  **NOTE** The tag buffer will require sufficient space to store the new string value.   If the string is not zero-terminated in the PLC, then the termination character will not count toward that space.

**Args**

- **tag_id** - the handle to the tag created by calling `plc_tag_create()`.
- **string_start_offset** - the byte offset of the beginning of the string in the tag buffer.
- **string_val** - A C-style string to copy into the tag data buffer.   Must be zero terminated.

**Return Values**

- **PLCTAG_ERR_NOT_FOUND** - returned if the tag ID/handle does not map to a valid tag.
- **PLCTAG_ERR_UNSUPPORTED** - returned if the tag type/PLC type does not have any string definition or is a type that cannot be accessed as a string such as a bit tag.
- **PLCTAG_ERR_NO_DATA** - Returned if the tag data buffer is empty or missing.
- **PLCTAG_ERR_NULL_PTR** - Returned if the passed C-string is NULL.
- **PLCTAG_ERR_OUT_OF_BOUNDS** - Returned if writing the whole string would go out of bounds of the tag data buffer.
- **PLCTAG_ERR_TOO_LARGE** - Returned if the string will not fit within the capacity of the string in the tag data buffer.

**WARNING** As with reading tags, the string passed to the function must not be moved in memory during the call.

#### Getting A String Length

```c
int plc_tag_get_string_length(int32_t tag_id, int string_start_offset);
```

This function returns the number of bytes in the string.  This is PLC/tag-specific.  **NOTE** if the PLC string is zero-terminated, the length reported will not count the termination byte!

**Args**

- **tag_id** - the handle to the tag created by calling `plc_tag_create()`.
- **string_start_offset** - the byte offset of the beginning of the string in the tag buffer.

**Return Values**

The return value is negative if there is an error and the length of the string if there is no error.

- **PLCTAG_ERR_NOT_FOUND** - returned if the tag ID/handle does not map to a valid tag.
- **PLCTAG_ERR_UNSUPPORTED** - returned if the tag type/PLC type does not have any string definition or is a type that cannot be accessed as a string such as a bit tag.
- **PLCTAG_ERR_NO_DATA** - Returned if the tag data buffer is empty or missing.

#### Getting A String Capacity

```c
int plc_tag_get_string_capacity(int32_t tag_id, int string_start_offset);
```

This function returns a value of how large the string can be.   This is PLC/tag specific.   Note that some string types cannot be extended at this time.

**Args**

- **tag_id** - the handle to the tag created by calling `plc_tag_create()`.
- **string_start_offset** - the byte offset of the beginning of the string in the tag buffer.

**Return Values**

The return value is negative if there is an error and the capacity of the string if there is no error.

- **PLCTAG_ERR_NOT_FOUND** - returned if the tag ID/handle does not map to a valid tag.
- **PLCTAG_ERR_UNSUPPORTED** - returned if the tag type/PLC type does not have any string definition or is a type that cannot be accessed as a string such as a bit tag.
- **PLCTAG_ERR_NO_DATA** - Returned if the tag data buffer is empty or missing.

#### Getting the Space Occupied by a String

Strings can occupy more space than just their character contents would suggest.   For instance, AB strings have a leading count word and some have trailing padding.   This function returns the total number of bytes taken up by the string at the starting offset.  Use this function to skip past a string.

```c
int plc_tag_get_string_total_length(int32_t tag_id, int string_start_offset);
```
**Args**

- **tag_id** - the handle to the tag created by calling `plc_tag_create()`.
- **string_start_offset** - the byte offset of the beginning of the string in the tag buffer.

**Return Values**

The return value is negative if there is an error and the capacity of the string if there is no error.

- **PLCTAG_ERR_NOT_FOUND** - returned if the tag ID/handle does not map to a valid tag.
- **PLCTAG_ERR_UNSUPPORTED** - returned if the tag type/PLC type does not have any string definition or is a type that cannot be accessed as a string such as a bit tag.
- **PLCTAG_ERR_NO_DATA** - Returned if the tag data buffer is empty or missing.










### Handling Raw Bytes

The following API functions support getting and setting unprocessed bytes directly from the tag data buffer.   These
functions support bypassing the other data accessor functions either for direct client program use or for speed.

```c
int plc_tag_get_raw_bytes(int32_t id, int offset, uint8_t *buffer, int buffer_length);
int plc_tag_set_raw_bytes(int32_t id, int offset, uint8_t *buffer, int buffer_length);
```

#### Reading Raw Bytes

```c
int plc_tag_get_raw_bytes(int32_t id, int offset, uint8_t *buffer, int buffer_length);
```

This function retrieves a segment of raw, unprocessed bytes from the internal tag buffer.  The client application or wrapper is responsible for managing the passed buffer memory.  **NOTE** do not use memory that can be moved independently of the application.  I.e. never use a managed block of memory because GC may move it while the C library is writing to it.

The data in the tag buffer is copied, unchanged, into the passed buffer.

**Args**

- **id** - the handle to the tag created by calling `plc_tag_create()`.
- **offset** - the byte offset of the beginning of the data to copy in the tag buffer.
- **buffer** - a byte buffer in which to copy the tag data.  It must be at least as long as **buffer_length** bytes.
- **buffer_length** - the length, in bytes, of the buffer.  If buffer length would exceed the end of the data in the tag data buffer, an out of bounds error is returned.

**Return Values**

- **PLCTAG_ERR_NOT_FOUND** - returned if the tag ID/handle does not map to a valid tag.
- **PLCTAG_ERR_UNSUPPORTED** - returned if the tag type/PLC type that cannot be accessed as raw bytes such as a bit tag.
- **PLCTAG_ERR_NO_DATA** - Returned if the tag data buffer is empty or missing.
- **PLCTAG_ERR_NULL_PTR** - Returned if the passed buffer is NULL.
- **PLCTAG_ERR_OUT_OF_BOUNDS** - Returned if the tag data will be off the end of the internal tag buffer.

#### Writing Raw Bytes

```c
int plc_tag_set_raw_bytes(int32_t id, int offset, uint8_t *buffer, int buffer_length);
```

This function takes a segment of raw, unprocessed bytes from the client program and copies it into the internal tag buffer starting at the specified location.  The client application or wrapper is responsible for managing the passed buffer memory.  **NOTE** do not use memory that can be moved independently of the application.  I.e. never use a managed block of memory because GC may move it while the C library is writing to it.

**Args**

- **id** - the handle to the tag created by calling `plc_tag_create()`.
- **offset** - the byte offset of the location in the tag data buffer to start copying the data in the passed buffer.
- **buffer** - a byte buffer from which to copy the data.  It must be at least as long as **buffer_length** bytes.
- **buffer_length** - the length, in bytes, of the buffer.  If buffer length would exceed the end of the data in the tag data buffer, an out of bounds error is returned.

**Return Values**

- **PLCTAG_ERR_NOT_FOUND** - returned if the tag ID/handle does not map to a valid tag.
- **PLCTAG_ERR_UNSUPPORTED** - returned if the tag type/PLC type that cannot be accessed as raw bytes such as a bit tag.
- **PLCTAG_ERR_NO_DATA** - Returned if the tag data buffer is empty or missing.
- **PLCTAG_ERR_NULL_PTR** - Returned if the passed buffer is NULL.
- **PLCTAG_ERR_OUT_OF_BOUNDS** - Returned if the tag data will be off the end of the internal tag buffer.

### Tag Internal Attribute Functions

Some tag internal attributes are exposed via the following functions:

```c
int plc_tag_get_int_attribute(int32_t tag, const char *attrib_name, int default_value);
int plc_tag_set_int_attribute(int32_t tag, const char *attrib_name, int new_value);
int64_t plc_tag_get_int64_attribute(int32_t tag, const char *attrib_name, int64_t default_value);
int plc_tag_get_byte_array_attribute(int32_t tag, const char *attrib_name, uint8_t *buffer, int buffer_length);
int plc_tag_get_attribute_size(int32_t tag, const char *attrib_name);
```

When getting an attribute you must provide the tag ID (or zero for library-level attributes), the attribute name, and a default value to return in case the attribute was not found.

When setting an attribute, the function `plc_tag_set_int_attribute()` will return `PLCTAG_STATUS_OK` if all went well.  It will return `PLCTAG_ERR_UNSUPPORTED` if that attribute is not supported for the tag or cannot be set, and `PLCTAG_ERR_NOT_FOUND` if the tag does not exist.  In a tag string, from 2.7.4, an attribute that the tag does not support is ignored with a warning in the log and does not fail the create.   Generally `PLCTAG_ERR_OUT_OF_BOUNDS` will be returned if you attempt to set an attribute to an illegal value.

`plc_tag_get_int64_attribute()` reads a 64-bit integer attribute.  It returns `default_value` if the attribute is not supported, or is a 32-bit integer or byte array attribute; read 32-bit attributes with `plc_tag_get_int_attribute()`.  `plc_tag_get_int_attribute()` likewise returns its default for a 64-bit attribute rather than truncate it.

`plc_tag_get_byte_array_attribute()` reads a string or byte array attribute.  It copies the value into `buffer` and returns the number of bytes copied, or a negative error code: `PLCTAG_ERR_TOO_SMALL` if the buffer is too small, `PLCTAG_ERR_UNSUPPORTED` if the attribute is not supported for the tag.  A string value includes its terminating zero byte.

`plc_tag_get_attribute_size()` returns the size in bytes of an attribute's value, or a negative error code.  For a string or byte array attribute it is the buffer size to pass to `plc_tag_get_byte_array_attribute()`; for an integer attribute it is the size of the integer: 4, or 8 for a 64-bit attribute.  It returns `PLCTAG_ERR_UNSUPPORTED` if the attribute is not supported for the tag.

Most attributes set in the tag string can be read back after the tag is created; see [All Attributes](All-Attributes) for which.

Attribute names ignore case and `_`: `elem_count`, `ElemCount` and `ELEM_COUNT` are the same attribute.  The tables below show each name in snake case and in camel case; either works.

The following attributes are currently supported.

|   Attribute   | R/W | Tag/Library | Type | Meaning |
|   --:         | :-: |    :-:      | :-   |  :-     |
| allow_field_resize / AllowFieldResize |R/W| Tag | integer | Allow the tag data buffer to be resized when a field within it changes size.  See [Tag String Attributes](Tag-String-Attributes). |
| allow_packing / AllowPacking | R/W | Tag | integer | AB EIP and Omron.  0 sends this tag's requests alone, never packed with others; applies from its next request.  Defaults to 0 for `@raw` tags from 2.7.4.  1 on a PLC type that does not pack returns `PLCTAG_ERR_NOT_ALLOWED`. |
| auto_sync_read_ms / AutoSyncReadMs |R/W| Tag | integer | Read or set the auto sync interval for reading the tag value.  If this is set, the tag will automatically read the value from the PLC at approximately the interval specified.  This is a best effort.  Set it to 0 to stop: no automatic read starts after that.  From 2.7.4 a set returns `PLCTAG_ERR_UNSUPPORTED` on a tag that cannot be read automatically: system, `@connection` and `@raw` tags. |
| auto_sync_write_ms / AutoSyncWriteMs |R/W| Tag | integer | Read or set the auto sync delay for writing the tag value.  If this is set, the tag will automatically write the value to the PLC after the specified delay when the tag's value has been changed in the PC.  This is a best effort delay. The delay is to consolidate multiple writes if possible.  Set it to 0 to stop: no automatic write starts after that, and data still waiting is sent only by `plc_tag_write()`.  From 2.7.4 a set returns `PLCTAG_ERR_UNSUPPORTED` on a tag that cannot be written automatically: system, `@connection`, `@tags`, `@udt/nnn` and `@identity` tags. |
| bit_num / BitNum | R | Tag | integer | The bit number of a bit tag, from the tag name: `myDINTag.4` or `B3:0/4` gives 4.  Only meaningful on a bit tag.  AB EIP and Omron only. |
| conn_only_use_old_forward_open / ConnOnlyUseOldForwardOpen | R/W | Tag | integer | AB EIP and Omron.  1 uses only the original Forward Open.  Shared by every tag on the connection and used from the next reconnect from scratch; see [Tag String Attributes](Tag-String-Attributes#shared-connections). |
| connection_group_id / ConnectionGroupId | R | Tag | integer | The connection group the tag was created with. |
| connection_inactivity_timeout_ms / ConnectionInactivityTimeoutMs | R/W | Tag | integer | The idle time after which the tag's connection disconnects.  Shared by every tag on the connection; see [Tag String Attributes](Tag-String-Attributes#shared-connections). |
| connection_retry_max_delay_ms / ConnectionRetryMaxDelayMs | R/W | Tag | integer | The longest wait between reconnect attempts.  Shared by every tag on the connection; see [Tag String Attributes](Tag-String-Attributes#shared-connections). |
| connection_status / ConnectionStatus | R | Tag | integer | The state of the tag's connection.  See [Connection Status](#connection-status). |
| debug / Debug |R/W| Library | integer | **Preferred** Get or set the tag debug level.   This duplicates the existing `plc_tag_set_debug_level()` function. |
| debug_level / DebugLevel |R/W| Library | integer | **Deprecated** Get or set the tag debug level.   This duplicates the existing `plc_tag_set_debug_level()` function. |
| destroy_tag_after_idle_sec / DestroyTagAfterIdleSec |R/W| Tag | integer | Destroy the tag after this many seconds with no read or write.  0 (the default) is off, 1 to 9 are refused (`PLCTAG_ERR_OUT_OF_BOUNDS`), 10 is the minimum.  The end of each read or write restarts the count; a runtime write restarts it from now.  When it runs out, the tag is destroyed as by `plc_tag_destroy()`: a callback gets `PLCTAG_EVENT_DESTROYED` with `PLCTAG_STATUS_OK`, and later calls with the handle return `PLCTAG_ERR_NOT_FOUND`.  Cannot be used with `auto_sync_read_ms` / `AutoSyncReadMs` or `auto_sync_write_ms` / `AutoSyncWriteMs`: `PLCTAG_ERR_BAD_PARAM` at create, `PLCTAG_ERR_NOT_ALLOWED` at runtime.  `plc_tag_lock()` and this attribute refuse each other: `plc_tag_lock()` on a tag with it set, and setting it above 0 on a tag held by `plc_tag_lock()`, return `PLCTAG_ERR_NOT_ALLOWED`.  A destroy does not reconnect an idle connection.  Not supported on system and `@connection` tags: from 2.7.4 it is ignored in the tag string, and setting it at runtime returns `PLCTAG_ERR_UNSUPPORTED`. |
| elem_count / ElemCount | R | Tag | integer | Returns the size of the tag in number of elements if the tag is an array, one (1) otherwise. |
| elem_size / ElemSize | R | Tag | integer | Returns the size in bytes of a single element of the tag (treating the tag as an array, perhaps of size 1). |
| find_or_create_tag / FindOrCreateTag | R | Tag | integer | Return the same tag for the same tag string.  `1` turns it on; `0` or no attribute is off; any other value is refused (`PLCTAG_ERR_BAD_PARAM`).  With `1`, a create whose attribute string matches a live tag also created with `find_or_create_tag=1` returns that tag's handle instead of making a new tag.  The strings match when they have the same attributes in the same order with the same values, byte for byte.  Attribute names are compared ignoring case, `_` and the spaces around them, so `elem_count=1` and `ElemCount=1` match; values, and the order of the attributes, must be exactly the same, and `find_or_create_tag=1` must be in both strings.  A create that finds a tag still being created waits for it with its own timeout.  A tag whose create failed is not returned; the next create makes a new one.  All holders share one tag: its data, its runtime attributes and its destroy.  `plc_tag_destroy()` by any holder destroys it for all; their later calls return `PLCTAG_ERR_NOT_FOUND`.  Once it is destroyed, by a holder, by `destroy_tag_after_idle_sec` / `DestroyTagAfterIdleSec` or by `plc_tag_shutdown()`, the old handle never works again: the next create with the same string makes a new tag with a new handle, and each holder must create again to get it.  See [Sharing a Tag Handle](#sharing-a-tag-handle) for an example.  A create with a callback (`plc_tag_create_ex()`) that finds a tag registers the callback on it as `plc_tag_register_callback_ex()` does: if the tag already has a callback, the create fails with `PLCTAG_ERR_DUPLICATE`.  To change the callback, call `plc_tag_unregister_callback()` first.  Cannot be used with `plc_tag_create_from_tag()`: `PLCTAG_ERR_NOT_ALLOWED`.  Read only after create. |
| gateway_port / GatewayPort | R | Tag | integer | The TCP port the tag's session connects to.  AB EIP and Omron only. |
| io_events / IoEvents | R/W | Tag | integer | `@connection` tags only.  1 (the default) raises read and write events for the connection's IO on this tag, 0 does not. |
| max_requests_in_flight / MaxRequestsInFlight | R/W | Tag | integer | How many requests the connection will have outstanding at once.  Modbus TCP only.  Shared by every tag on the connection; see [Tag String Attributes](Tag-String-Attributes#shared-connections). |
| raw_tag_type_bytes / RawTagTypeBytes | R | Tag | byte buffer | Copies the raw tag type information into the passed byte buffer.  Only for use with the new function `plc_tag_get_byte_array_attribute()` |
| raw_tag_type_bytes.length / RawTagTypeBytes.Length | R | Tag | integer | **Deprecated**, use `plc_tag_get_attribute_size(tag, "raw_tag_type_bytes")`.  Returns the size of the tag raw type information in bytes. |
| read_cache_ms / ReadCacheMs | R/W | Tag | integer | Get or set the amount of time to cache read results, in milliseconds.  See [Read Caching](#read-caching). |
| size / Size | R/W | Tag | integer | The size in bytes of the tag's data buffer.  Reading it is the same as `plc_tag_get_size()`; setting it resizes the buffer, the same as `plc_tag_set_size()`.  A set returns `PLCTAG_ERR_BUSY` while a read or write is in flight, `PLCTAG_ERR_BAD_PARAM` for a negative size, and `PLCTAG_ERR_UNSUPPORTED` on tags whose buffer cannot be resized (Modbus, system). |
| version_major / VersionMajor | R | Library | integer | Get the major version of the library version.  E.g. if the library is version 2.1.5, the attribute will return 2. |
| version_minor / VersionMinor | R | Library | integer | Get the minor version of the library.   If the library is version 2.1.5, this will return 1. |
| version_patch / VersionPatch | R | Library | integer | Get the patch version of the library.   If the library is version 2.1.5, this will return 5. |
| write_pad_alignment_bytes / WritePadAlignmentBytes | R | Tag | integer | The write padding alignment the tag was created with: 1, 2 or 4.  See [Tag String Attributes](Tag-String-Attributes). |

### Connection Status

You can query the connection status of a tag using the `connection_status` / `ConnectionStatus` attribute with `plc_tag_get_int_attribute()`:

```c
int status = plc_tag_get_int_attribute(tag, "connection_status", PLCTAG_CONN_STATUS_DOWN);
```

The returned value will be one of the `plc_tag_conn_status_t` enum values:

- `PLCTAG_CONN_STATUS_UP` (0) - Connected and ready for communication
- `PLCTAG_CONN_STATUS_DOWN` (1) - Not connected
- `PLCTAG_CONN_STATUS_DISCONNECTING` (2) - Disconnection in progress
- `PLCTAG_CONN_STATUS_CONNECTING` (3) - Connection in progress
- `PLCTAG_CONN_STATUS_IDLE_WAIT` (4) - Waiting to reconnect after disconnect
- `PLCTAG_CONN_STATUS_ERR_WAIT` (5) - Waiting to retry after error

This attribute is read-only and can be queried at any time after tag creation. It is useful for determining the current state of the connection to the PLC and can be used in conjunction with callbacks to monitor connection lifecycle events.

The attribute is supported for AB EIP, Omron and Modbus TCP tags.  System tags (`make=system`) do not implement it and return the default value passed by the caller.

If the tag does not yet have a session or connection, the attribute returns `PLCTAG_CONN_STATUS_DOWN` rather than an error.  A session that has not been created yet is therefore indistinguishable from one that is genuinely down.

### Connection Statistics

**These statistics are for information only.**  Any of them can change meaning or be removed in a later release, with no deprecation period.  Show or log them; do not make an application's behavior depend on them.

An `@connection` tag reports statistics about its connection (AB EIP, Omron and Modbus TCP).  They belong to the connection, not the tag: every `@connection` tag on a connection sees the same values, and "since the connection was created" counts from before the `@connection` tag existed.  A data tag returns the default for all of them.  All are read only.

Read the 32-bit ones with `plc_tag_get_int_attribute()` and the 64-bit ones with `plc_tag_get_int64_attribute()`.  Each getter returns its default for the other width.

```c
int32_t conn = plc_tag_create_from_tag(data_tag, "name=@connection", NULL, NULL, 5000);
int64_t sent = plc_tag_get_int64_attribute(conn, "requests_sent", -1);
int32_t reconnects = plc_tag_get_int_attribute(conn, "connect_count", 0) - 1;
```

Reading a statistic never waits on the connection's IO thread.  Each value is read on its own, so two values read one after the other can come from slightly different moments.  "Since connect" values restart at each connect; a read made during a connect can include a few requests from the old connection.  If every tag on a connection is destroyed, the connection is freed and its statistics start again with the next one.

| Attribute | Type | Meaning |
|---|---|---|
| connection_age_ms / ConnectionAgeMs | int64 | Milliseconds since the connection was created. |
| connected_time_ms / ConnectedTimeMs | int64 | Milliseconds since the latest connect; 0 while not connected. |
| connect_count / ConnectCount | int32 | Successful connects, the first included.  Reconnects are this minus 1. |
| connect_failure_count / ConnectFailureCount | int32 | Connect attempts that failed before the connection came up. |
| idle_disconnect_count / IdleDisconnectCount | int32 | Disconnects after `connection_inactivity_timeout_ms` / `ConnectionInactivityTimeoutMs` with nothing to do. |
| retry_delay_ms / RetryDelayMs | int32 | The latest wait before reconnecting after an error. |
| retry_wait_left_ms / RetryWaitLeftMs | int32 | Milliseconds left of that wait while it runs; 0 otherwise. |
| tag_count / TagCount | int32 | Tags using the connection, `@connection` tags included.  Drops shortly after a destroy, as the library frees tags on its own thread. |
| requests_sent / RequestsSent | int64 | Packets sent since the connection was created, connection setup included.  A packed request counts once. |
| requests_sent_since_connect / RequestsSentSinceConnect | int64 | Packets sent since the latest connect. |
| responses_received / ResponsesReceived | int64 | Replies received since the connection was created. |
| responses_received_since_connect / ResponsesReceivedSinceConnect | int64 | Replies received since the latest connect. |
| bytes_sent / BytesSent | int64 | Bytes written to the socket since the connection was created. |
| bytes_sent_since_connect / BytesSentSinceConnect | int64 | Bytes written since the latest connect. |
| bytes_received / BytesReceived | int64 | Bytes read from the socket since the connection was created. |
| bytes_received_since_connect / BytesReceivedSinceConnect | int64 | Bytes read since the latest connect. |
| tag_ops_completed / TagOpsCompleted | int64 | Tag reads and writes completed; each tag in a packed request counts. |
| tag_ops_completed_since_connect / TagOpsCompletedSinceConnect | int64 | Tag reads and writes completed since the latest connect. |
| request_timeouts / RequestTimeouts | int64 | Requests that got no reply in time.  AB EIP and Omron only; always 0 on Modbus. |
| error_responses / ErrorResponses | int64 | Replies with a CIP or Modbus error status.  CIP status 0x06, a partial transfer, is not an error. |
| requests_in_flight / RequestsInFlight | int32 | Requests sent and not yet answered.  On Modbus it is updated once per pass of the connection's thread. |
| response_time_us / ResponseTimeUs | int32 | The latest request's round trip, in microseconds. |
| response_time_avg_us / ResponseTimeAvgUs | int32 | Average round trip since the latest connect, each new request weighted 1/8. |
| response_time_min_us / ResponseTimeMinUs | int32 | Shortest round trip since the latest connect. |
| response_time_max_us / ResponseTimeMaxUs | int32 | Longest round trip since the latest connect. |

AB EIP and Omron `@connection` tags also report the open Forward Open, for information only like the statistics above.  All three are 0 while the connection is down, and on a connection that does not use connected messaging (it never sends a Forward Open).

| Attribute | Type | Meaning |
|---|---|---|
| forward_open_size / ForwardOpenSize | int32 | The connection size the PLC accepted. |
| connection_id_ot / ConnectionIdOt | int64 | The O->T connection ID the PLC assigned; requests carry it. |
| connection_id_to / ConnectionIdTo | int64 | The T->O connection ID; replies carry it.  It changes on every reconnect. |

## Debugging

The library provides debugging output when enabled.   There are three ways to set the debug level (for historical reasons):

1. Added a debug attribute to the attribute string when creating a tag: "protocol=XXX&...&debug=4".
2. Using the `plc_tag_set_int_attribute()` function to set the `debug` / `Debug` attribute.
3. Using the `plc_tag_set_debug_level()` function.

The preferred method in code is the last one.

There are several levels of debugging possible.  The type for these constants is `plctag_debug_level_t`.

- **PLCTAG_DEBUG_NONE** (0) - disables debugging output
- **PLCTAG_DEBUG_ERROR** (1) - only output errors.  Generally these are fatal to the functioning of the library.
- **PLCTAG_DEBUG_WARN** (2) - outputs warnings such as error found when checking a malformed tag attribute string or when unexpected problems are reported from the PLC.
- **PLCTAG_DEBUG_INFO** (3) - outputs diagnostic information about the internal calls within the library.   Includes some packet dumps.
- **PLCTAG_DEBUG_DETAIL** (4) - outputs detailed diagnostic information about the code executing within the library including packet dumps.
- **PLCTAG_DEBUG_SPEW** (5) - outputs extremely detailed information.   Do not use this unless you are trying to debug detailed information about every mutex lock and release.   Will output many lines of output per millisecond.  You have been warned!

### Setting Global Debug Level

```c
void plc_tag_set_debug_level(int debug_level);
```

Sets the global debug level for the entire library. This affects all tags and internal library operations.

**Args:**

- `debug_level` - One of the debug level constants above (0-5).

### Getting Global Debug Level

```c
int plc_tag_get_debug_level(void);
```

Returns the current global debug level.

**Returns:** Current global debug level (0-5).

### Module-Specific Debug Control

The library also supports setting debug levels for individual modules. This allows for fine-grained control over which subsystems produce debug output.

#### Available Debug Modules

The following module IDs are values of the `plctag_debug_module_t` enum and are available for use with the module-specific debug functions:

- `PLCTAG_MODULE_LIB` - Main library initialization and control
- `PLCTAG_MODULE_INIT` - Library initialization
- `PLCTAG_MODULE_VERSION` - Version checking
- `PLCTAG_MODULE_UTILS` - Utility functions
- `PLCTAG_MODULE_AB_SESSION` - Allen-Bradley session management
- `PLCTAG_MODULE_AB_PCCC` - Allen-Bradley PCCC protocol
- `PLCTAG_MODULE_AB_CIP` - Allen-Bradley CIP protocol
- `PLCTAG_MODULE_AB_COMMON` - Allen-Bradley common functions
- `PLCTAG_MODULE_AB_EIP_CIP` - Allen-Bradley EIP/CIP protocol
- `PLCTAG_MODULE_AB_EIP_CIP_SPECIAL` - Allen-Bradley special CIP handling
- `PLCTAG_MODULE_AB_EIP_LGX_PCCC` - Allen-Bradley Logix PCCC over EIP
- `PLCTAG_MODULE_AB_EIP_PLC5_PCCC` - Allen-Bradley PLC/5 PCCC over EIP
- `PLCTAG_MODULE_AB_EIP_PLC5_DHP` - Allen-Bradley PLC/5 DHP bridging
- `PLCTAG_MODULE_AB_EIP_SLC_PCCC` - Allen-Bradley SLC PCCC over EIP
- `PLCTAG_MODULE_AB_EIP_SLC_DHP` - Allen-Bradley SLC DHP bridging
- `PLCTAG_MODULE_AB_ERROR` - Allen-Bradley error handling
- `PLCTAG_MODULE_OMRON_CONN` - Omron connection management
- `PLCTAG_MODULE_OMRON_CIP` - Omron CIP protocol
- `PLCTAG_MODULE_OMRON_COMMON` - Omron common functions
- `PLCTAG_MODULE_OMRON_STANDARD_TAG` - Omron standard tag handling
- `PLCTAG_MODULE_OMRON_RAW_TAG` - Omron raw tag handling
- `PLCTAG_MODULE_MODBUS` - Modbus protocol
- `PLCTAG_MODULE_SYSTEM` - System-level operations
- `PLCTAG_MODULE_PLATFORM` - Platform-specific operations
- `PLCTAG_MODULE_AB_CONNECTION` - Allen-Bradley @connection tag
- `PLCTAG_MODULE_MB_CONNECTION` - Modbus @connection tag
- `PLCTAG_MODULE_OMRON_CONNECTION` - Omron @connection tag

#### Setting Module Debug Level

```c
int plc_tag_set_debug_module_level(plctag_debug_module_t module_id, int debug_level);
```

Sets the debug level for a specific module. This allows fine-grained control over which parts of the library produce debug output.

**Args:**

- `module_id` - Module ID, `PLCTAG_MODULE_MODBUS` etc.
- `debug_level` - Debug level (0-5 or named constants).

**Returns:** `PLCTAG_STATUS_OK` on success, `PLCTAG_ERR_BAD_PARAM` if arguments are out of range.

#### Getting Module Debug Level

```c
int plc_tag_get_debug_module_level(plctag_debug_module_t module_id);
```

Gets the current debug level for a specific module.

**Args:**

- `module_id` - Module ID.

**Returns:** Current debug level for the module (0-5), or `PLCTAG_ERR_BAD_PARAM` if the module ID is out of range.
