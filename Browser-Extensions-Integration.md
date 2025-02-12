# Browser Extensions Integration (Yomitan, 10ten, etc...)

LLPlayer can work with language-specific browser extensions such as [Yomitan](https://github.com/yomidevs/yomitan) and [10ten](https://github.com/birchill/10ten-ja-reader) via the clipboard.

I plan to incorporate these into the player in the future, but here is a way to send subtitles text to the browser via the clipboard.

## Steps

### 1. Install "Clipboard Inserter" extesion in your browser

An extension is needed to send subtitles text to the browser via the clipboard.

[Chromium](https://chromewebstore.google.com/detail/clipboard-inserter/deahejllghicakhplliloeheabddjajm)  
[Firefox](https://addons.mozilla.org/en-US/firefox/addon/lap-clipboard-inserter/)

### 2. Install browser extensions such as Yomitan and 10ten

Install any browser extension to look up words.  
For learning Japanese, there are [Yomitan](https://github.com/yomidevs/yomitan) and [10ten](https://github.com/birchill/10ten-ja-reader).

### 3. Open "Texthooker" page in your browser

You need a web page to insert subtitles obtained via the clipboard.  
I recommend a specialized page such as "Texthooker" below, which has convenient features such as auto-scrolling.

https://anacreondjt.gitlab.io/docs/texthooker/

It is also possible to run offline by downloading the following pages as html.

https://anacreondjt.gitlab.io/texthooker.html

### 4. Enables the auto subtitle copy feature in LLPlayer

Please open settings in LLPlayer and open section `Subtitles > Word Action`.

In `Subtitles Special Actions`, Please enable `Auto Text Copy` toggle.
In `Auto Text Copy Target`, You can select the subtitles to be copied. The default is to copy the primary subtitle.
