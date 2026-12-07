# Tools

Command line tools built with the library.  Quote tag strings: single quotes on Unix-like systems, double quotes on Windows.

## tag_rw2

Reads a tag and prints its values, and optionally writes new values and reads them back.

```
tag_rw2 --type=<type> --tag=<tag string> [--write=<vals>] [--check[=<bit>]] [--timeout=<ms>] [--debug=<level>]
```

| Option | Meaning |
| --- | --- |
| `--type=<type>` | **Required.** `bit`, `uint8`, `sint8`, `uint16`, `sint16`, `uint32`, `sint32`, `real32`, `real64`, `string`, `metadata`, `raw`, `identity` or `text`.  `metadata` shows the raw type, element size and element count; `identity` reads an `@identity` tag; `text` prints the data as plain text, read only: the JSON of a tag with `data_format=json`, such as `@tags`, or a string tag's strings, one per line. |
| `--tag=<tag string>` | **Required.** The tag string. |
| `--write=<vals>` | Values to write, comma separated. |
| `--check` | With `--write`: exit non-zero if a value read back does not match what was written.  Not for `raw` or `identity`. |
| `--check=<bit>` | With `--type=bit`: exit non-zero unless the bit reads back as `<bit>` (0 or 1). |
| `--timeout=<ms>` | Timeout in milliseconds.  Default 5000. |
| `--debug=<level>` | Library debug level, 1 (errors) to 5 (everything). |

Example: `tag_rw2 --type=sint32 '--tag=protocol=ab_eip&gateway=10.1.2.3&path=1,0&plc=ControlLogix&elem_count=2&name=MyDINTs' --write=12,34`

## ab_server

A simulated Allen-Bradley or Omron PLC for testing.  Serves CIP or PCCC tags defined on the command line, answers ListIdentity over TCP and UDP, and can inject faults.

```
ab_server --plc=<plc type> [--path=<path>] [--port=<port>] --tag=<tag> [--tag=<tag> ...] [options]
```

| Option | Meaning |
| --- | --- |
| `--plc=<type>` | **Required.** `ControlLogix`, `Micro800`, `Omron`, `PLC/5`, `SLC500`, `Micrologix` or `LgxPccc` (ControlLogix through its PCCC mapping). |
| `--path=<path>` | Path to the CPU, e.g. `1,0`.  Required for `ControlLogix` and `LgxPccc`. |
| `--port=<port>` | TCP port.  Default 44818. |
| `--tag=<tag>` | **Required, repeatable.** CIP: `<name>:<type>[<sizes>]`, type `SINT`, `INT`, `DINT`, `LINT`, `REAL`, `LREAL`, `STRING`, `BOOL` or a `--udt` name, up to 3 sizes.  PCCC: `<file>[<size>]`, file `B3`, `N7`, `F8`, `ST18` or `L19`. |
| `--udt=<name>:<member>:<type>,<member>:<type>...` | Define a UDT of atomic members (Omron, ControlLogix, Micro800).  These three also answer tag and UDT listing (`@tags`, `@udt/N`); a Micro800 does not list its BOOL arrays. |
| `--debug` | Debug logging. |
| `--random-fill=<seed>` | Start numeric tags with pseudo-random bytes instead of zeros.  0 (default) is off. |
| `--delay-ms=<ms>` | Delay every response; fractions allowed. |
| `--dup-conn-id-tries=<n>` | Fail the next `<n>` Forward Opens with a duplicate connection ID error. |
| `--reject_size=<n>` | Fail the next `<n>` Forward Opens with "connection size not supported", offering `--supported_size`. |
| `--supported_size=<n>` | The size `--reject_size` offers.  Default 508. |
| `--no_large_fo` | Refuse every Large Forward Open. |
| `--link_offline=<n>` | Fail the next `<n>` Forward Opens with "network link offline". |
| `--out_of_connections=<n>` | Fail the next `<n>` Forward Opens with "out of connections". |
| `--close-every=<n>` | Close the connection without answering on every `<n>`th CIP data request. |
| `--startup-close-ms=<ms>` | For `<ms>` after startup, accept and immediately close every connection. |
| `--no_reply=<n>` | Never answer the next `<n>` connected requests. |
| `--empty_frag=<n>` | Answer the next `<n>` reads with a partial transfer status and no data. |
| `--corrupt=<kind>[:<n>]` | Send the next `<n>` responses malformed, repeatable.  `<kind>`: `cpf_count`, `cpf_type`, `conn_id`, `item_len`, `short_cpf`, `short_cip`, `eip_cmd`, `session`, `context`, `pccc_reply`, `pccc_tns`, `endless_frag`. |

Example: `ab_server --plc=ControlLogix --path=1,0 --tag=MyTag:DINT[10,10]`

## modbus_server

A simulated Modbus TCP server for testing, with coils, discrete inputs, holding registers and input registers, and fault injection.

```
modbus_server [--listen=<address:port>] [options]
```

| Option | Meaning |
| --- | --- |
| `--listen=<address:port>` | Address and port to listen on, repeatable.  Default `127.0.0.1:502`. |
| `--debug=<level>` | `ERROR`, `WARN`, `INFO` (default), `DETAIL` or `SPEW`. |
| `--coils=<n>` | Number of coils.  Default 1000. |
| `--discrete-inputs=<n>` | Number of discrete inputs.  Default 1000. |
| `--holding-registers=<n>` | Number of holding registers.  Default 1000. |
| `--input-registers=<n>` | Number of input registers.  Default 1000. |
| `--random-fill=<seed>` | Start every coil and register with pseudo-random values.  0 (default) is off. |
| `--delay-ms=<ms>` | Delay every response; fractions allowed. |
| `--reorder=true` | Answer a pipelined request before the one ahead of it. |
| `--close-every=<n>` | Close the connection without answering on every `<n>`th request. |
| `--startup-close-ms=<ms>` | For `<ms>` after startup, accept and immediately close every connection. |
| `--close-after-bytes=<n>` | Send `<n>` bytes on each connection, cutting a response short if needed, then close it. |
| `--max-in-flight=<n>` | Log a warning when more than `<n>` requests are unanswered at once. |
| `--help=true` | Show help. |

Example: `modbus_server --listen=0.0.0.0:5020 --holding-registers=5000`

## scan_eip_network

Finds EtherNet/IP devices on a network by broadcasting ListIdentity, and prints one tab-separated line per device: address, port, vendor, device type, product code, revision, status, serial number, product name and state.

```
scan_eip_network --delay-max-ms=<100-2000> --network=<w.x.y.z/p> [--port=<port>]
```

| Option | Meaning |
| --- | --- |
| `--delay-max-ms=<ms>` | **Required.** How long to wait for replies, 100 to 2000 ms. |
| `--network=<w.x.y.z/p>` | **Required.** Network to scan in CIDR notation, e.g. `192.168.1.0/24`. |
| `--port=<port>` | UDP port.  Default 44818. |

## get_identity

Reads a CIP device's Identity object through an `@identity` tag and prints it.

```
get_identity --tag=<tag string>
```

| Option | Meaning |
| --- | --- |
| `--tag=<tag string>` | **Required.** An `@identity` tag string.  Add `path` / `Path` to reach a module in a chassis. |

Example: `get_identity '--tag=protocol=ab_eip&gateway=192.168.1.42&plc=generic&path=1,2&name=@identity'`
