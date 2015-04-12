```cpp
bool is_object() const;
```

## Description

Returns whether JSON container has type object.

## Parameters

None.

## Return value

`true` of value type is object, `false` otherwise.

## Complexity

Constant.

## Exceptions

None. The function's noexcept-specification is `noexcept`.

## Example

```cpp
#include <iostream>
#include <json.hpp>

int main()
{
    nlohmann::json j_null;
    nlohmann::json j_boolean = true;
    nlohmann::json j_number = 17;
    nlohmann::json j_object = {{"one", 1}, {"two", 2}};
    nlohmann::json j_array = {1, 2, 4, 8, 16};
    nlohmann::json j_string = "Hello, world";

    std::cout << std::boolalpha << j_null.is_object() << '\n';
    std::cout << std::boolalpha << j_boolean.is_object() << '\n';
    std::cout << std::boolalpha << j_number.is_object() << '\n';
    std::cout << std::boolalpha << j_object.is_object() << '\n';
    std::cout << std::boolalpha << j_array.is_object() << '\n';
    std::cout << std::boolalpha << j_string.is_object() << '\n';
}
```

### Output

```
false
false
false
true
false
false
```

## See also

- [**is_null**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::is_null)<br>
  whether value is null
- [**is_boolean**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::is_boolean)<br>
  whether value is boolean
- [**is_number**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::is_number)<br>
  whether value is number
- [**is_array**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::is_array)<br>
  whether value is array
- [**is_string**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::is_string)<br>
  whether value is string
