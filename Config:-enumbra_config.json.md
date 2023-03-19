# enumbra_config.json
Enumbra uses JSON configuration files with the nlohmann parser: https://github.com/nlohmann/json

An example configuration is available in the project's [examples](https://github.com/Scaless/enumbra/tree/main/examples/enumbra_config.json) directory.

## output_namespace = ["enums"]
```
All generated enums using this config will reside in this namespace.  
ex: output_namespace = ["a", "b"] 
generates:  
  namespace a { namespace b { ... } }  
Enums can additionally define their own namespaces which will be nested appropriately.  
```

## output_line_ending_style = "LF"
```
Line endings to use in output. Valid options are:
  "LF": Uses "\n" for line endings
  "CRLF": Uses "\r\n" for line endings
```

## output_tab_characters = "    "
```
Characters to use for tabs. Default is 4 spaces. 
Any valid string can be used here, including "\t" for real tabs. See JSON docs for string formatting.
```

## time_generated_in_header = false
```
Add the current date/time in generated header.
Off by default to allow for regenerating a file idempotently (the same every time)
```

## preamble_text = []
```
Freeform text that appears at the top of the generated file. 
Put your license and such here.
  preamble_text = [
    "// MIT License",
    "// Copyright (c) 20XX Really Cool Software Inc.",
    "// Permission is hereby granted to do whatever and stuff."
  ]
```

## include_guard = "pragma_once"
```
Generated include guard. Valid options are:
  "pragma_once": A '#pragma once' line will be generated at the top of the file
  "c_style": Content will be surrounded by a C-style include guard. Macro name is determined by the block_name in enum_config.
  "none": No guards will be generated. I don't know why you'd want this but it's an option.
```

## additional_includes = [```<cstdint>```]
```
Include your own headers here if required, e.g. if you are using your own custom underlying types
REMEMBER: In JSON syntax the " character must be escaped when declaring relative paths.
ex: 
  additional_includes = ["<iostream>", "<string>", "\"my_library.h\""]
generates:
  #include <iostream>
  #include <string>
  #include "my_library.h"
cstdint is included by default to satisy the default size_types. You can modify the size_types array if you want to remove this dependency.
```

## [value/flags]\_enum\_[name/value]\_[pre/post]fix = ""
```
Prepend or append additional text to enum names or values. All options are: 
  value_enum_name_postfix: "",
  value_enum_value_postfix: "",
  value_enum_name_prefix: "",
  value_enum_value_prefix: "",
  flags_enum_name_postfix: "",
  flags_enum_value_postfix: "",
  flags_enum_name_prefix: "",
  flags_enum_value_prefix: "",
```

## default_value_enum_size_type = "unsigned32"
```
Default type to use for value_enums where size is not specified
Value must be a string containing the name of a type contained in size_types, OR one of the special values:
  smallest_unsigned : Generated enum will use the smallest unsigned size type that may contain an enum's values.
  smallest_signed : Generated enum will use the smallest signed size type that may contain an enum's values.
```

## default_flags_enum_size_type = "unsigned32"
```
Default type to use for flags_enums where size is not specified
Value must be a string containing the name of an unsigned type contained in size_types, OR one of the special values:
  smallest_unsigned : Generated enum will use the smallest unsigned size type that may contain an enum's values.
```

## flags_enum_smallest_unsigned_evaluation_order 
## value_enum_smallest_unsigned_evaluation_order 
## value_enum_smallest_signed_evaluation_order 
```
Denotes the order of evaluation when determining special size types
Values must exist in the size_types array.

flags_enum_smallest_unsigned_evaluation_order = [ 
	"unsigned8",
	"unsigned16",
	"unsigned32",
	"unsigned64",
]
value_enum_smallest_unsigned_evaluation_order = [ 
	"unsigned8",
	"unsigned16",
	"unsigned32",
	"unsigned64",
]
value_enum_smallest_signed_evaluation_order = [
	"signed8",
	"signed16",
	"signed32",
	"signed64",
]
```
## string_table_layout = "name_and_description"
```
String tables to generate. Valid options are: 
  "none": Do not generate string tables
  "name_only": Generate only name table
  "name_and_description": Generate tables with name and description
```
## string_table_type = "const_char_ptr"
```
Type to use when generating code for string tables. 
Value is ignored when string_table_layout is "none". 
  "const_char_ptr": const char* ... = ""; to_string(); from_string();
  "const_wchar_ptr": const wchar_t* ... = L""; to_wstring(); from_wstring();
```

## min_max_functions = true
```
Generate functions for retrieving the minimum and maximum possible values of an enum. Return value type is the underlying storage type.
For Value Enums, this is a simple min/max of the smallest and largest enum values
For Flags Enums:
  min() is always 0 (no bits set).
  max() is the bitwise OR combination of all possible values.
  
  Given the following Flags Enum:
  enum class X {
    A = 0b0010,
    B = 0b1000  
  }
  X.min() == 0;
  X.max() == 0b1010;
```

## bit_info_functions = true
```
Generate functions for returning information on low level bit requirements
value_enum::bits_required_storage(): Number of bits required to represent any possible valid value contained in the enum.
  Useful for storing bits where the least number of bits is desierable, i.e. bitfields
  Always > 0.
value_enum::bits_required_transmission(): Number of bits required to represent the range of (maximum - minimum).
  Useful for sending bits over the wire where the least number of bits is desireable, i.e. serialization
  May be different from value_enum::bits_required_storage if the enum minimum starts at a non-zero value.
  Can be 0 if the enum contains only 1 value since no bits need to be transferred to represent a singular state.

flags_enum::bits_required_storage(): Number of bits required to represent all possible valid values contained in the enum. Always > 0.
flags_enum::bits_required_transmission(): Due to flags_enum minimum always being 0, this value should always be equal to flags_enum::bits_required_storage.
```

## enumbra_bitfield_macros = true
See the [[CPP-Packed-Enums|CPP Packed Enums]] page for more details.
```
Generate global convenience macros
  ENUMBRA_PACK_UNINITIALIZED(MyEnum, NameOfVariable)
  ENUMBRA_INIT(Name, InitValue)
  ENUMBRA_INIT_DEFAULT(Name)
  ENUMBRA_PACK_INIT(Enum, Name, InitValue)
  ENUMBRA_PACK_INIT_DEFAULT(Enum, Name)
```

## size_types = [...]
```
List of types used by enums. All values are required.
  name: Name of the type when referenced elsewhere in configuration files.
  bits: Number of bits that the storage type represents. MUST be accurate for warnings/errors about type size to be correct.
  type_name: Name of the type that is used in the generated C++ output.
  is_signed: Is the type signed or unsigned.

{
  "name": "unsigned8",
  "bits": 8,
  "type_name": "uint8_t",
  "is_signed": false
}
```
