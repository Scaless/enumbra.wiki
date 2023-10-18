# Templates

enumbra provides a set of base templates to help with various operations.  
These templates reside in the enumbra:: namespace.

**bool is_enumbra_enum\<T\>()**

Returns true if T is an enum class that has generated enumbra functions. Non-enumbra enums will return false.   

**bool is_enumbra_value_enum\<T\>()**

Returns true if enum class T is an enumbra Value Enum.  

**bool is_enumbra_flags_enum\<T\>()**

Returns true if enum class T is an enumbra Flags Enum.  

# Examples

```cpp
template<typename T>
void test_is_enumbra_type(const T& value)
{
   if constexpr (is_enumbra_enum<T>()) {
        // T is an 'enum class' with enumbra generated functions.
        constexpr auto min = enumbra::min<T>();
    }
    else if constexpr (std::is_enum_v<T>) {
        // T is just a regular c++ enum type.
    }
    else {
        static_assert(false, "T is not an enum class or enumbra type.");
    }
}
```