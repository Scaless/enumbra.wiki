# Templates

enumbra provides a set of templates to help with various operations.  
Templates reside in the enumbra:: namespace.

**enumbra_base_t\<T\>**

Convert an enum class or enumbra class to its base enumbra type.  
Useful when using ENUMBRA_PACK elements as template parameters to convert the storage to its parent class.  

**bool is_enumbra_type\<T\>()**

Returns true if T is an enumbra struct OR an enum class contained within an enumbra struct. Non-enumbra classes will return false.  

**bool is_enumbra_struct\<T\>()**

Returns true if T is an enumbra struct. Non-enumbra classes and enumbra scoped enums will return false.  

**bool is_enumbra_scoped_enum\<T\>()**

Returns true if T is an enum class contained within an enumbra struct. Non-enumbra classes and enumbra will return false.  

**bool is_enumbra_value_enum\<T\>()**

Returns true if enumbra_base_t\<T\> is an enumbra Value Enum.  

**bool is_enumbra_flags_enum\<T\>()**

Returns true if enumbra_base_t\<T\> is an enumbra Flags Enum.  

# Examples

```cpp
template<typename T>
void test_is_enumbra_type(const T& value)
{
    if constexpr (is_enumbra_struct<T>()) {
        // T is an enumbra struct type.
        T x = value;
        x.reset_zero();
    }
    else if constexpr (is_enumbra_scoped_enum<T>()) {
        // T is an 'enum class' contained within an enumbra struct type.
        // We can convert T from its enum class type to its parent struct type with enumbra_base_t
        using base_type = enumbra_base_t<T>;
        constexpr auto min = base_type::min();
        base_type x = value;
        x.reset_zero();
    }
    else if constexpr (std::is_enum_v<T>) {
        // T is just a regular c++ enum type.
    }
    else {
        static_assert(false, "T is not an enum class or enumbra type.");
    }
}
```