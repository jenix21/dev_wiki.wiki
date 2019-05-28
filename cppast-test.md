llvm prebuilt 를 받아서, path 에 걸어주고 빌드.
```
$ cmake .
$ make
$ cd /cppast/tool
$ ./cppast -I $HOME/_dev/cppast/external/cxxopts/include -I $HOME/_dev/cppast/include -I $HOME/_dev/cppast/external/type_safe/include -I $HOME/_dev/cppast/external/type_safe/external/debug_assert  main.cpp
```