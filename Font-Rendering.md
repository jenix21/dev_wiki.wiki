### Browser
#### chromium
Measuring Text during Layout: Blink's Simple and Complex Code Path
* page renering 에서 text layout 이 중요한 stage 임.
* 페이지를 로드할 때 마다 한줄에 얼마나 많은 텍스트가 들어갈지 계산 필요 (텍스트 길이 = `run`)
* text layout 동안에 text witdh 측정을 위해 `Font::width` 를 많이 사용함.
* text width 를 얼마나 빨리 계산하느냐가 처음 페이지에 텍스트를 보여주기까지 걸리는 시간과 성능에 영향을 준다.
* 입력시스템을 라틴 스크립트를 사용하는 시스템은 이 과정이 다소 직관적임. width of each glyph 을 가져와서 더함.
=> `simple path`

Complex Code Path For Shaping
* 라틴어외의 경우, 레이아웃 엔진에서는 byte stream of characters 을 보고 display 하기 위해 분석한다.
* 텍스트의 문자가 화면에 어떻게 보일지 정하는 것은 contextual 함.
* 텍스트에서 문자의 위치(처음, 중간, 끝)에 따라 different shape 일 것이라고 추즉할 수 있음
* 이런 분석과정을 `text shaping` 이라고 함.

![](https://01.org/sites/default/files/users/u25059/marhaba_arabic_c.svg)

"marħaba" (which means "hello") 에 해당하는 Arabic characters MEEM, REH, HAH, BEH, ALEF 가 네트워크를 통해 오면, shaped and joined 되서 아래 글자처럼 보여지게 된다.
=> 이런 분석을 하는 프로그램 라이브러리를 `shaper`라고 한다.

[Performance Improvements in Chrome's Non-Latin Text Rendering](https://01.org/chromium/blogs/drott/2014/performance-improvements-chromes-non-latin-text-rendering)

[render_text_win.cc](https://github.com/adobe/chromium/blob/master/ui/gfx/render_text_win.cc)

#### firefox

[Bug 797405 - use harfbuzz for all text shaping on Windows](https://bugzilla.mozilla.org/show_bug.cgi?id=797405)

[Font's fast code path doesn't handle partial runs correctly when kerning or ligatures are enabled](https://bugs.webkit.org/show_bug.cgi?id=100050)

[DirectWrite Text Rendering in Firefox 6](https://blog.mozilla.org/nattokirai/2011/08/11/directwrite-text-rendering-in-firefox-6/)

### Windows Uniscribe

[Introduction to Uniscribe](http://www.catch22.net/tuts/introduction-uniscribe)

`Source\WebCore\platform\graphics\win\UniscribeController.cpp`

### WebKit Layouts 
[WebCore Rendering 3](https://www.webkit.org/blog/116/webcore-rendering-iii-layout-basics/)

### Design
[Kerning and Tracking](http://www.graphics.com/article-old/design-fundamentals-kerning-and-tracking)