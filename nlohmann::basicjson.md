Defined in header `json.hpp`

```cpp
template <
    class ObjectType = std::map,
    class ArrayType = std::vector,
    class StringType = std::string,
    class BooleanType = bool,
    class NumberIntegerType = int64_t,
    class NumberFloatType = double,
    class AllocatorType = std::allocator
> class basic_json;
```

## Template parameters

- `ObjectType`
- `ArrayType`
- `StringType`
- `BooleanType`
- `NumberIntegerType`
- `NumberFloatType`
- `AllocatorType`

## Iterator invalidation

## Member types

| Member type | Definition |
| --- | --- |
| `value_type` | `basic_json` |
| `reference` | `value_type&` |
| `const_reference` | `const value_type&` |
| `difference_type` | `std::ptrdiff_t` |
| `size_type` | `std::size_t` |
| `allocator_type` | `AllocatorType<basic_json>` |
| `pointer` | `std::allocator_traits<allocator_type>::pointer` |
| `const_pointer` | `std::allocator_traits<allocator_type>::const_pointer` |
| `iterator` | random access iterator |
| `const_iterator` | constant random access iterator |
| `reverse_iterator` | `std::reverse_iterator<iterator>` |
| `const_reverse_iterator` | `std::reverse_iterator<const_iterator>` |

## Member functions

- (constructor)
- (destructor)
- `operator=`
- `get_allocator`

### Type support

- `type`
- `is_null`, `is_boolean`, `is_number`, `is_object`, `is_array`, `is_string`
- `get`
- (implicit value conversion)

### Element access

- `at`
- `operator[]`

### Iterators

- `begin`, `cbegin`
- `end`, `cend`
- `rbegin`, `crbegin`
- `rend`, `crend`

### Capacity

- [**empty**](https://github.com/nlohmann/json/wiki/nlohmann::basicjson::empty)<br>
checks whether the container is empty
- [**size**](https://github.com/nlohmann/json/wiki/nlohmann::basicjson::size)<br>
returns the number of elements
- [**max_size**](https://github.com/nlohmann/json/wiki/nlohmann::basicjson::max_size)<br>
returns the maximum possible number of elements

### Modifiers

- [**erase**](https://github.com/nlohmann/json/wiki/nlohmann::basicjson::erase)<br>
erases elements
- `clear`
- `push_back`
- `operator+=`
- `swap`

### Lookup

- `find`
- `count`

### Serialization and deserialization

- `dump`
- `parse`

## Non-member functions

- `operator==`, `operator!=`, `operator<`, `operator<=`, `operator>`, `operator>=`
- `std::swap`
- `std::hash`

### Input/output

- `operator<<`, `operator>>`
- `operator"" _json`