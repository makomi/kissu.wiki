### General
* SDK code shall be [C99](http://www.open-std.org/jtc1/sc22/WG14/www/docs/n1256.pdf) compliant

### Return values
All functions must return one of the following values:
* logic value: `0` or `!=0`
* error code (`<0`, `0`, `NULL`) or status value (`>0`)
* a pointer
* for I/O functions: count of read or written bytes/values
* for search functions: position or address

Whenever possible signed types are prefered over unsigned ones to be able to add error codes later on.

Structs or other larger types are not returned, since they would get copied to the stack, resulting in expensive operations. Moreover, some compilers have trouble with larger return types. Use pointers to structs instead and take care of the structs' lifetime.

