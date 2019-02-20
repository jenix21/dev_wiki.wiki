
### JSC

[webkig.org](http://trac.webkit.org/wiki/JavaScriptCore)

[DFG JIT](http://www.slideshare.net/igalia/jsconf-eu2012slides)

[JavaScriptCore, the WebKit JS implementation](https://wingolog.org/archives/2011/10/28/javascriptcore-the-webkit-js-implementation), [(한글반역)](https://whiteshock.wordpress.com/2012/11/16/inside-javascriptcores-low-level-interpreter-by-wingo/)

[자바스크립트코어: 스쿼럴피시](http://qyleekr.blogspot.kr/2012/08/TractatusLogicoPhilosophicus.html)
* AST 인터프리터가 -> 바이트코드(bytecode) 인터프리터
* 다이렉트-쓰레드 : 서브루틴에서 메인 루프로 점프할때 인다이렉트 브랜치가 아니라, 다음 바이트 코드로 바로 넘어감.
* 쓰레디드 코드(threaded code) : 바이트 코드를 실행하는 서브루틴이 여러개 존재하고, 서로 엮여서 실행된다. 바이트 코드 실행 관련 코드가 상대적으로 작아지면서 cpu 캐쉬에 계속 남아 있을 수 있다.

### JSC. dev

[horkychen](http://blog.csdn.net/horkychen)

[wingolog](https://wingolog.org/tags/javascriptcore)

### JSC. etc

[jsconf 2012](http://docslide.us/technology/stranger-in-these-parts-a-hired-gun-in-the-js-corral-jsconf-us-2012.html)

[Profile](https://docs.google.com/document/d/18MQU5Dm31g4cVweuQuGofQAxfbenAAsE_njeTUuKOVA/edit)

### General

[Virtual Machine ans JS Engine](http://www.slideshare.net/nwind/virtual-machine-and-javascript-engine)

[Dispatch Techniques](http://www.cs.toronto.edu/~matz/dissertation/matzDissertation-latex2html/node6.html)

### Assembly

[Hello world! assembly](http://www.iamroot.org/xe/Kernel_7_x86/21219)

[Eli Bendersky, assembly](http://eli.thegreenplace.net/tag/assembly)