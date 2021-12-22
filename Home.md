# Protocol Defenition

## Primitive Types
### Numeric Types
|Name     |Size    |Description|
|---------|--------|-----------|
|int8     |8       |           |
|int16    |16      |           |
|int32    |32      |           |
|int64    |64      |           |
|uint8    |8       |           |
|uint16   |16      |           |
|uint32   |32      |           |
|uint64   |64      |           |
|float32  |32      |           |
|float64  |64      |           |
|boolean  |1       |           |


### Variable Length
|Name     |Size       |Description|
|---------|-----------|-----------|
|bytes    |Fixes, N+1 | A list of uint8s |
|string   |Fixed, N+1 | A null-terminated list of uint8s, with optional encoding (ascii or utf8) |

### Bitfield Types
|Name     |Size       |Description|
|---------|-----------|-----------|
|uint     |N bits     |           |
|int      |N bits     |           |
|flag     |1 bit      |           |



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
