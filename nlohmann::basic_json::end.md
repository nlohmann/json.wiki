```cpp
iterator end();
const_iterator end() const;
const_iterator cend() const;
```

## Description

Returns an iterator to the element following the last element of the container. This element acts as a placeholder; attempting to access it results in undefined behavior.

![illustration of iterators](http://upload.cppreference.com/mwiki/images/1/1b/range-begin-end.svg)

## Parameters

None.

## Return value

Iterator to the element following the last element.

## Complexity

Constant, as long as `ArrayType` and `ObjectType` satisfy the [Container concept](http://en.cppreference.com/w/cpp/concept/Container).

## Exceptions

None. The function's noexcept-specification is `noexcept`.

## See also

- [**begin**, **cbegin**](https://github.com/nlohmann/json/wiki/nlohmann::basic_json::begin)<br>
  returns an iterator to the beginning
