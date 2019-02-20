[Coursera webgl-001](https://class.coursera.org/webgl-001)

#### Week1
* html script tag type 에 `x-shader/x-vertex`, `x-shader/x-fragment` 가 있음.
  * shader 의 정의 : "[화면에 출력할 픽셀의 위치와 색상을 계산하는 함수](http://kblog.popekim.com/2011/11/01-part-1.html)", [Shaders](http://duriansoftware.com/joe/An-intro-to-modern-OpenGL.-Chapter-2.2:-Shaders.html)
```javascript
<script id="vertex-shader" type="x-shader/x-vertex">
attribute vec4 vPosition;

void
main()
{
    gl_Position = vPosition;
}
</script>

<script id="fragment-shader" type="x-shader/x-fragment">
precision mediump float;

void
main()
{
    gl_FragColor = vec4( 1.0, 1.0, 0.0, 1.0 );
}
</script>
```

#### 픽셀과 프레임 버퍼
* 대부분 그래픽 시스템은 레스터 방식 -> 그래픽 시스템 안에서 그림은 픽셀의 배열(래스터)로 생성.
* 픽셀은 프레임 버퍼(메모리)에 저장
  * 해상도 = 프레임 버퍼의 픽셀 수
* 픽셀은 depth 를 갖는데, 1 픽셀이 몇 비트 인가를 의미.
* 프레임 버퍼
  * 별도의 메모리 칩으로 구현 or 고해상도 렌더링 시스템은 시스템 메모리의 일부가 되기도함.
  * 단순히 색상 정보를 포함하기도 하지만, 깊이 정보도 포함한다.
  * 여러 개의 버퍼 (컬러버퍼)

#### 출력장치
* crt 방식 -> 래스터 시스템
* 프레임 버퍼에서 픽셀을 읽어,
  * 비비월주사(noninterlaced) 디스플레이 - refresh rate 에 맞춰 모든 행 or 모든 열 표시 (처리량이 많지만 일반화되고 있음)
  * 비월주사(interlaced) 디스플레이 - 홀수 행, 짝수 행 교대로 표시 (60Hz 로 동작하더라도 실제로는 30Hz)

#### Homogeneous Coordinates

[동차 좌표](http://blog.daum.net/shksjy/229), 자세한 설명.

#### Affine space, sum 이해

[어파인 공간](http://web4.c2.cyworld.com/myhompy/board/retrieveBoard.php?home_id=a1746487&lmenuSeq=237484&smenuSeq=241967&postSeq=3131658#)

[좌표계](http://aesire.tistory.com/37)

#### 참고
[WebGL Fundamentals](http://webglfundamentals.org/)

[비주얼 프로그래밍](http://203.246.10.77/zbxe/?mid=ivis_pds&category=&search_target=title&search_keyword=%EB%B9%84%EC%A3%BC%EC%96%BC)

[kocw 컴퓨터 그래픽스](http://www.kocw.net/home/search/kemView.do?kemId=335239)

[수학: 형식과 기능](http://matrix.skku.ac.kr/sglee/macbook/Chapter7.pdf), 성대 선형대수학 연구실, 선형대수학 강의