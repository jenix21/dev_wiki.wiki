참고 : https://hurderella.tistory.com/138

* glfw 빌드 - https://www.glfw.org/
  * `cmake .` 로 빌드.
  * `cmake install`
  * src/ 디렉토리 아래 libglfw3.a 파일을 sb7code/lib 으로 복사.
* mac 에서 빌드 되도록 수정된 프로젝트 clone
  * https://github.com/Hurderella/sb7code
* xquartz 설치 - https://www.xquartz.org 
* cmake gui 툴로 빌드 파일 생성
  * 소스 경로는 sb7code 위치, 바이너리 위치는 sb7code/build
  * configure 에서 generator 를 xcode 로 설정.
  * generate 하면 xcode project 파일이 생성됨.