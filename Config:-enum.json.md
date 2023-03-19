Enumbra uses JSON configuration files with the nlohmann parser: https://github.com/nlohmann/json

An example configuration is available in the project's [examples](https://github.com/Scaless/enumbra/tree/main/examples/enum.json) directory.

## block_name = "blockname"
```
Unique name for this block of enums.
This is used in:
  c_style header guards (automatically uppercased): ENUMBRA_BLOCKNAME_H
```
## value_enum_default_value_style = "min"
```
Value to use when determining the default value for Value Enum functions. 
Valid Options:
  "min": The smallest entry in the values[] table. If an enum contains duplicate minimum values, the name of the first occurrence will be used.
  "max": The largest entry in the values[] table. If an enum contains duplicate maximum values, the name of the first occurrence will be used.
  "first": The first entry in the values[] table following the user-defined order.
  "last": The last entry in the values[] table following the user-defined order.
```
## flags_enum_default_value_style = "zero"
```
Value to use when determining the default value for Flags Enum functions. 
Valid Options:
  "zero": Default value is 0.
  "used_bits_set": Default value equal to all valid values OR'd together. 
  "min": The smallest entry in the values[] table. If an enum contains duplicate minimum values, the name of the first occurrence will be used.
  "max": The largest entry in the values[] table. If an enum contains duplicate maximum values, the name of the first occurrence will be used.
  "first": The first entry in the values[] table following the user-defined order.
  "last": The last entry in the values[] table following the user-defined order.
```

# Enum Definitions
Contained in the ```value_enums``` and ```flags_enums``` arrays.  
The fields available to both enum types are the same.

## A simple enum
```
{
  "name": "Simple",
  "entries": [
    { "name": "A" },
    { "name": "B" },
    { "name": "C" }
  ]
}

== Roughly equivalent to:

enum class Simple : uint32_t {
  A = 0,
  B = 1, 
  C = 2,
}
```

## A bit more involved
```
{
  "name": "test_value",
  "default_value": "B",
  "size_type": "signed32",
  "entries": [
    {
      "name": "A",
      "value": 0
    },
    {
      "name": "B",
      "value": 2
    },
    {
      "name": "C",
      "value": -1
    }
  ]
}
```
