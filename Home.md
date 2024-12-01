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
