```cpp
template<typename T>
T get() const;
```

## Description

Returns the value of a JSON container in a variety of types.

## Parameters

None.

## Return value

The return value is the JSON container's value casted to the return value type `T`. The following type lists compatible types for the different JSON value types.

| value type | compatible types      |
| ---------- | --------------------- |
| null       | none                  |
| boolean    | `boolean_t`, `bool`   |
| string     | any type convertible from `string_t` |
| number     | any [arithmetic type](http://en.cppreference.com/w/cpp/types/is_arithmetic) (that is, an integral type or a floating-point type) |
| object     | `object_t`, any associative container whose `key_type` convertible from `string_t` and whose `mapped_type ` is convertible from `basic_json` |
| array      | `array_t`, any sequence container whose `value_type` is convertible from `basic_json`; furthermore, `std::set` and `std::unordered_set` with the same constraints are allowed |

Note that in case of objects and arrays, all values must be compatible.

## Complexity

Amortized linear in the size of the JSON type.

## Exceptions

`std::std::logic_error` if types are not compatible.

## See also

- [**(implicit value conversion)**](https://github.com/nlohmann/json/wiki/nlohmann::basicjson::operator-T())
