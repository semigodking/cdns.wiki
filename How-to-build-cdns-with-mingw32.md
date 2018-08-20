# Steps
* Download source from branch 'mingw32'.
* Install mingw32 and required dependencies.
* Compile argp-standalone and libevent2 with mingw32
* Compile cdns
```
mingw32-cmake -DCMAKE_LIBRARY_PATH="~/argp-standalone;~/libevent/winbuild/lib/" -DCMAKE_INCLUDE_PATH="~/argp-standalone;~/libevent/include/;~/libevent/winbuild/include" ../
```