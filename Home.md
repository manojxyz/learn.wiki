Welcome to the learn wiki!

File Name : Example.h

#ifndef EXAMPLE_H
#define EXAMPLE_H

int foo()
{
    return 0;
}

#endif

#pragma once


C++ 20 Feature
#include <string>
#include <format>
#include <source_location>

std::string make_log(int id, std::string_view des)
{
  return std::format("Event {}  : {}", id, des);
}

int main()
{
  std:: cout << make_log(34, std::source_location::current().function_name());


C++ 23 features
stacktrace
std::print("{}", std::stacktrace::current());


Rule of 5: for template
Destructor  - Should have delete
Copy Constructor - new 
Copy Assignment Operator - new
Move Constructor - only data pass , no delete
Move Assignment Operator = delete old, assign value, deref parameter, no delete

Parameterized constuctor - new 

For Template
template <typename T>
class MyClass {
private:
  T* data;

public:
  // Default constructor
  MyClass() : data(nullptr) {}

  // Parameterized constructor
  explicit MyClass(const T& value) : data(new T(value)) {}

  // Destructor
  ~MyClass() {
    delete data;
  }

  // Copy constructor
  MyClass(const MyClass& other) : data(other.data ? new T(*other.data) : nullptr) {}

  // Copy assignment operator
  MyClass& operator=(const MyClass& other) {
    if (this == &other) {
      return *this;
    }
    delete data;
    data = other.data ? new T(*other.data) : nullptr;
    return *this;
  }

  // Move constructor
  MyClass(MyClass&& other) noexcept : data(other.data) {
    other.data = nullptr;
  }

  // Move assignment operator
  MyClass& operator=(MyClass&& other) noexcept {
    if (this == &other) {
      return *this;
    }
    delete data;
    data = other.data;
    other.data = nullptr;
    return *this;
  }

  // Accessor
  T getValue() const {
    return data ? *data : T();
  }
};
