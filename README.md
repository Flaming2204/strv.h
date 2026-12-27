# strv.h
A custom single-header library for C providing string views.


## Usage
To be able to use these string views, include it in your .c or .h file like always.
```c
#include "path/to/strv.h" 
```
As this is a single-header library, you need to define the implementation macro exactly once in your project files in front of the include statement. 
```c
#define STRV_IMPLEMENTATION
#include "path/to/strv.h"
```
All other includes must not feature the macro definition.