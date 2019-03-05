설치 : https://conan.io/
시작하기 문서 : https://docs.conan.io/en/latest/getting_started.html

1. 사용할 라이브러리를 찾는다.
```
$ conan search Poco* --remote=conan-center
Existing package recipes:

Poco/1.8.1@pocoproject/stable
Poco/1.9.0@pocoproject/stable
```

2. 메타 정보 확인하기 (optional)
```
$ conan inspect Poco/1.9.0@pocoproject/stable
```

3. 소스파일과 동일한 레벨의 디렉토리에 conanfile.txt 파일 생성.
* generators 는 사용할 빌드 시스템.
* cmake 를 사용하기 때문에, 아래 5 단계에서 build 디렉토리에 conanbuildinfo.cmake 이 생성된다.
  * 사용할 라이브러리 이름과 경로를 저장하는 cmake 변수들이 저장되어 있음.
```
[requires]
Poco/1.9.0@pocoproject/stable

[generators]
cmake
```

4. abi 변경 가능 (optional)
```
$ conan profile new default --detect  # Generates default profile detecting GCC and sets old ABI
$ conan profile update settings.compiler.libcxx=libstdc++11 default  # Sets libcxx to C++11 ABI
```

5. 모듈 받기
```
$ mkdir build && cd build
$ conan install ..
```

6. CMakeLists.txt 파일을 소스가 있는 위치에 만든다.
```
cmake_minimum_required(VERSION 2.8.12)
project(MD5Encrypter)

add_definitions("-std=c++11")

include(${CMAKE_BINARY_DIR}/conanbuildinfo.cmake)
conan_basic_setup()

add_executable(md5 md5.cpp)
target_link_libraries(md5 ${CONAN_LIBS})
```

7. 빌드 하면 됨.
```
(win)
$ cmake .. -G "Visual Studio 15 Win64"
$ cmake --build . --config Release

(linux, mac)
$ cmake .. -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release
$ cmake --build .
```