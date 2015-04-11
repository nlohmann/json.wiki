Defined in header `json.hpp`

```cpp
template <
    class ObjectType = std::map,
    class ArrayType = std::vector,
    class StringType = std::string,
    class BooleanType = bool,
    class NumberIntegerType = int64_t,
    class NumberFloatType = double,
    class Allocator = std::allocator
> class basic_json;
```

## Template parameters

## Member types

| Member type | Definition |
| --- | --- |
| `value_type` | `basic_json` |
| `reference` | `value_type&` |
| `const_reference` | `const value_type&` |
| `difference_type` | `std::ptrdiff_t` |
| `size_type` | `std::size_t` |
| `allocator_type` | `Allocator<basic_json>` |

## Member functions

### Element access

### Iterators

### Capacity

- [**empty**](https://github.com/nlohmann/json/wiki/nlohmann::basicjson::empty)<br>
checks whether the container is empty<br>
_public member function_
- [**size**](https://github.com/nlohmann/json/wiki/nlohmann::basicjson::size)<br>
returns the number of elements<br>
_public member function_
- [**max_size**](https://github.com/nlohmann/json/wiki/nlohmann::basicjson::max_size)<br>
returns the maximum possible number of elements<br>
_public member function_

### Modifiers

- [**erase**](https://github.com/nlohmann/json/wiki/nlohmann::basicjson::erase)<br>
erases elements<br>
_public member function_

### Lookup
