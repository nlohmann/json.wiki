```cpp
bool is_number() const;
```

## Description

Returns whether JSON container has type number.

## Parameters

None.

## Return value

`true` of value type is number, `false` otherwise.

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

    std::cout << std::boolalpha << j_null.is_number() << '\n';
    std::cout << std::boolalpha << j_boolean.is_number() << '\n';
    std::cout << std::boolalpha << j_number.is_number() << '\n';
    std::cout << std::boolalpha << j_object.is_number() << '\n';
    std::cout << std::boolalpha << j_array.is_number() << '\n';
    std::cout << std::boolalpha << j_string.is_number() << '\n';
}
```

### Output

```
false
false
true
false
false
false
```

## See also

- [**is_null**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::is_null)<br>
  whether value is null
- [**is_boolean**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::is_boolean)<br>
  whether value is boolean
- [**is_object**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::is_object)<br>
  whether value is object
- [**is_array**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::is_array)<br>
  whether value is array
- [**is_string**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::is_string)<br>
  whether value is string
