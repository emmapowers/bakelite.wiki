# Protocol Defenition

## Primitive Types
### Numeric Types
|Name                          |Size (Bytes)  |Description            |
|------------------------------|--------------|-----------------------|
|int8, int16, 1nt32, int64     |8, 16, 32, 64 | Signed integer        |
|uint8, uint16, uint32, uint64 |8, 16, 32, 64 | Unsigned integer      |
|float32, float64              |32, 64        | Floating point number |
|boolean                       |1             | true/false value      |


### Variable Length
|Name     |Size (Bytes)|Description|
|---------|------------|-----------|
|bytes    |Fixes, N+1  | A list of uint8s |
|string   |Fixed, N+1  | A null-terminated list of uint8s, with optional encoding (ascii or utf8) |

### Bitfield Types
|Name     |Size (Bits)|Description        |
|---------|-----------|-------------------|
|uint{N}  |N bits     | Unsigned integer  |
|int{N}   |N bits     | Signed integer    |
|flag{N}  |1 bit      | True/False value  |



## Complex Types
* enum
* struct
* array
* bitfield

### Enums
Enums are numerical

### Struct

### Bitfield

### Fixed Length Arrays

### Variable Length Arrays

## Framing

## Protocol
