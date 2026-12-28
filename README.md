# clsString — C++ String Utility Library

A lightweight, header-only C++ string manipulation library built using Object-Oriented Programming (OOP) principles. Every operation is provided as both a **static method** and an **instance method**.

## Project Structure

- `clsString.h` — Core header-only string utility class.
- `String Library Project (Solution) Dr.cpp` — Entry point (`main`) demonstrating usage.
- `String Library Project (Solution) Dr.sln` — Visual Studio solution file.

## Features

- **Case Conversion:** Uppercase/lowercase strings, capitalize/lowercase the first letter of each word, and invert letter cases.
- **Counting & Analysis:** Count words, letters, uppercase/lowercase letters, specific characters (with case-sensitivity toggle), and vowels.
- **Splitting & Joining:** Split strings by custom delimiters (with empty-delimiter protection) and join vectors or arrays into strings.
- **Formatting & Editing:** Trim leading/trailing spaces, reverse word order, replace words (case-sensitive or insensitive), and remove punctuation.

## Quick Usage

```cpp
#include <iostream>
#include "clsString.h"

int main() {
    clsString S1("hello world from c++");
    S1.UpperFirstLetterOfEachWord();
    std::cout << S1.GetValue() << std::endl; // Output: Hello World From C++

    S1.ReplaceWord("world", "GitHub", false);
    std::cout << S1.GetValue() << std::endl; // Output: Hello GitHub From C++

    std::cout << "Word Count: " << clsString::CountWords("Clean Code Matters") << std::endl; // Output: 3
    return 0;
}
```

## Requirements

- **Compiler / IDE:** Built and tested with **Microsoft Visual Studio (MSVC)** (uses `__declspec(property)` for the `Value` property).

## Roadmap (Planned Improvements)

- [x] Fix infinite loop edge case in `Split` when given an empty delimiter.
- [x] Unify `ReplaceWord` instance method to update `_Value` directly and support `MatchCase`.
- [ ] Handle empty strings/vectors safely in `JoinString` and `ReverseWordsInString`.
- [ ] Add `unsigned char` casting for `<cctype>` safety with non-ASCII characters.
- [ ] Optimize `Split`, `CountWords`, and `JoinString` to O(n) time complexity.
- [ ] Enforce `const`-correctness, `size_t` indexing, and cross-compiler compatibility (GCC/Clang).
- [ ] Add unit tests for standard and edge cases.
