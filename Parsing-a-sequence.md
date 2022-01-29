# Theory
To start parsing, you need to initialize a parser and pass in a string and an info struct to it, containing multiple callback functions, colour values and more. When we start parsing and we hit a sequence, we check for its type and we process it accordingly, and at the end we call the callbacks defined in the info struct.
# Info
The info struct is called `ParserInfo` it contains the callbacks and colour definitions needed for parser
## Functions
The following functions are defined
```cpp
std::function<void(const uepstring&)> newline = [](const uepstring&){}; // \n
std::function<void(const uepstring&)> bell = [](const uepstring&){}; // \a
std::function<void(const uepstring&)> backspace = [](const uepstring&){}; // \b
std::function<void(const uepstring&)> tab = [](const uepstring&){}; // \t
std::function<void(const uepstring&)> formFeed = [](const uepstring&){}; // \f
std::function<void(const uepstring&)> carriageReturn = [](const uepstring&){}; // \r
std::function<void(const uepstring&)> verticalTab = [](const uepstring&){}; // \v
std::function<void(const uepstring&, const UEPColourSequence&)> colour = [](const uepstring&, const UEPColourSequence&){};
```
most of them are pretty self explanatory. They are called on their specific sequences and take a string. The string is the characters accumulated before the sequence is hit.

### The colour function
The colour function takes the regular string but also takes a struct of type `UEPColourSequence` which is defined like this:
```cpp
struct UEPColourSequence
{
    UEPColourSequence()
    {
        for (auto& a : attributes)
            a = false;
    }
    UEPTrueColour foregroundColour = { 255, 255, 255, 255 };
    UEPTrueColour backgroundColour = { 0, 0, 0, 0 };
    UEPTrueColour underlinedColour = { 255, 255, 255, 255 };
    bool attributes[66]{};
    uint8_t currentFont = 0;
};
```
where the colour variables represent the new colour states, while the `attributes` array stores booleans that represent an enabled or disabled attribute, while the `currentFont` integer is used to check which of the 10 fonts is in use.

To use the attributes array you can access any element using the index operator and the constants under the `Sequences::Attributes` namespace. Example:
```cpp
setBold(currentColour.attributes[Sequences::Attributes::Bold]);
```
## Colours
The following colours are the standart 16 terminal colours
```cpp
UEPTrueColour black = { 0, 0, 0, 255 };
UEPTrueColour white = { 255, 255, 255, 255 };
UEPTrueColour lightred = { 255, 0, 0, 255 };
UEPTrueColour lightgreen = { 0, 255, 0, 255 };
UEPTrueColour lightyellow = { 255, 255, 0, 255 };
UEPTrueColour lightblue = { 0, 0, 255, 255 };
UEPTrueColour lightmagenta = { 255, 0, 255, 255 };
UEPTrueColour lightcyan = { 0, 255, 255, 255 };
UEPTrueColour lightgrey = { 194, 194, 194, 255 };
UEPTrueColour red = { 128, 0, 0, 255 };
UEPTrueColour green = { 0, 128, 0, 255 };
UEPTrueColour yellow = { 255, 128, 0, 255 };
UEPTrueColour blue = { 0, 0, 128, 255 };
UEPTrueColour magenta = { 128, 0, 128, 255 };
UEPTrueColour cyan = { 0, 128, 128, 255 };
UEPTrueColour grey = { 64, 64, 64, 255 };
```
and they can be modified at any time, while the 256 colour array `colours256` contains default definitions for the 256 XTerm colours. 

While some users of the library might want to use the default 256 XTerm colours, others might want to define their own custom ones. This is why you have the option of making the 256 colour array mutable by defining the `UEP_CUSTOM_256` macro. This is what the macro does:
```cpp
#ifndef UEP_CUSTOM_256
        static constexpr const
#endif
        UEPTrueColour colours256[256] =
```
# Parsing
Coming soon!
# Utilites
Coming soon!
# Config
There are some configuration macros. Here is a list:
1. `UEP_CUSTOM_256` - opens up 256 colour values to modification
2. *`UEP_CUSTOM_STRING <type>` - will change the default string type from `std::string` to whatever you provide

\* The type should have the same methods as `std::string` and should also behave similarly or the same as `std::string` for compatibility purposes!

In order to utilize the macro definitions you need to define the macro and then include the `Parser/Config.hpp` header like so:
```cpp
#define UEP_CUSTOM_256
#define UEP_CUSTOM_STRING std::string

#include "Parser/Config.hpp"
#include "Parser/Parser.hpp"
```