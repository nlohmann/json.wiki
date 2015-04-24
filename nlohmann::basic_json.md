Defined in header [`json.hpp`](https://github.com/nlohmann/json/blob/master/src/json.hpp)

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

- `ObjectType` - container type used for JSON objects 
- `ArrayType` - container type used for JSON arrays 
- `StringType` - container type used for JSON strings
- `BooleanType` - type used for JSON boolean 
- `NumberIntegerType` - type used for JSON numbers (integers) 
- `NumberFloatType` - type used for JSON numbers (floating point) 
- `AllocatorType` - [Allocator](http://en.cppreference.com/w/cpp/concept/Allocator) type used to allocate internal storage

## Typedefs

| Type | Definition |
| --- | --- |
| `object_t` | `ObjectType<StringType, basic_json>` |
| `array_t` | `ArrayType<basic_json>` |
| `string_t` | `StringType` |
| `boolean_t` | `BooleanType` |
| `number_integer_t` | `NumberIntegerType` |
| `number_float_t` | `NumberFloatType` |
| `list_init_t` | `std::initializer_list<basic_json>` |
| `json` | `basic_json<>` |

Note the type `json` is a typedef for the class `basic_json` with its default types, resulting in the following typedefs:

| Type | Definition |
| --- | --- |
| `json::object_t` | `std::map<std::string, json>` |
| `json::array_t` | `std::vector<json>` |
| `json::string_t` | `std::string` |
| `json::boolean_t` | `bool` |
| `json::number_integer_t` | `int64_t` |
| `json::number_float_t` | `double` |
| `json::list_init_t` | `std::initializer_list<json>` |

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

- [**(constructor)**]((https://github.com/nlohmann/json/wiki/nlohmann::basic_json::basic_json)<br>
  constructs the container
- [**(destructor)**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::~basic_json)<br>
  destructs the container
- [**operator=**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::operator=)<br>
  assigns values to the container
- [**get_allocator**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::get_allocator)<br>
  returns the associated allocator 

### Type support

- [**(implicit value conversion)**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::operator-T())
- [**get**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::get)<br>
  explicit value conversion
- `type`
- [**is_null**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::is_null)<br>
  whether value is null
- [**is_boolean**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::is_boolean)<br>
  whether value is boolean
- [**is_number**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::is_number)<br>
  whether value is number
- [**is_object**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::is_object)<br>
  whether value is object
- [**is_array**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::is_array)<br>
  whether value is array
- [**is_string**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::is_string)<br>
  whether value is string

### Element access

- [**operator[]**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::operator[])<br>
  access specific element
- [**at**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::at)<br>
  access specific element with bound checking
- [**front**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::front)<br>
  access the first element
- [**back**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::back)<br>
  access the last element

### Iterators

- [**begin**, **cbegin**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::begin)<br>
  returns an iterator to the beginning
- [**end**, **cend**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::end)<br>
  returns an iterator to the end
- [**rbegin**, **crbegin**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::rbegin)<br>
  returns a reverse iterator to the beginning
- [**rend**, **crend**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::rend)<br>
  returns a reverse iterator to the end

### Capacity

- [**empty**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::empty)<br>
checks whether the container is empty
- [**size**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::size)<br>
returns the number of elements
- [**max_size**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::max_size)<br>
returns the maximum possible number of elements

### Modifiers

- [**erase**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::erase)<br>
erases elements
- [**clear**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::clear)<br>
clears the contents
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