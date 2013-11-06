## Corpus of test sites

### Top ten sites:
Worldwide. According to [Alexa](http://www.alexa.com/topsites)

    http://google.com
    http://facebook.com
    http://youtube.com
    http://yahoo.com
    http://baidu.com
    http://wikipedia.org
    http://qq.com
    http://linkedin.com
    http://live.com
    http://twitter.com

### Top ten list form Hacker News
From Nov 06, 2013 at about 3:00pm

    https://www.facebook.com/notes/facebook-engineering/presto-interacting-with-petabytes-of-data-at-facebook/10151786197628920
    http://www.forbes.com/sites/andygreenberg/2013/11/06/silk-road-2-0-launches-promising-a-resurrected-black-market-for-the-dark-web/
    http://edition.cnn.com/2013/11/05/opinion/annan-cordoso-humane-drug-policy/
    http://nautil.us/blog/the-math-trick-behind-mp3s-jpegs-and-homer-simpsons-face
    https://www.djangoproject.com/download/
    https://static.googleusercontent.com/external_content/untrusted_dlcp/www.google.com/en//webmasters/docs/search-engine-optimization-starter-guide.pdf
    http://www.gq.com/life/fitness/201311/six-day-water-fast-diet?printable=true
    https://medium.com/entrepreneur-advice/4e8aff11668e
    https://hacks.mozilla.org/2013/11/firefox-developer-tools-episode-27-edit-as-html-codemirror-more/


### Five most recently submitted problem sites
Note: These could be broken at the crawler level, or any other level in Perma.cc

    http://www.hurricaneanalytics.com/2013/02/three_levee_fact
    http://vietnamnet.vn/vn/chinh-tri/33802/sua-hien-phap--giai-ma--quyen-luc-nha-nuoc-thuoc-ve-dan-.html
    http://www.levin.senate.gov/newsroom/press/release/?id=14bf4e07-8476-4f36-ba03-91a9e7c52f27
    http://kokkai.ndl.go.jp/SENTAKU/sangiin/093/1260/09311111260003c.html
    http://www.berlin.de/orte/sehenswuerdigkeiten/checkpoint-charlie/index.en.php


## Crawlers

We need a crawler that will index the source (HTML markup, CSS, JS, images, and other assets). WARC output is nice.

Candidates include:
* Internet Archive's [Heretrix](https://webarchive.jira.com/wiki/display/Heritrix/Heritrix) and [Wayback](https://webarchive.jira.com/wiki/display/wayback/Wayback+Installation+and+Configuration+Guide)
* [GNU Wget](http://www.gnu.org/software/wget/)
* [Aleph Archive](http://aleph-archives.com/)'s UXTR (and Wayback for replay?)
* [WARCProxy](https://github.com/odie5533/WarcProxy) (and Wayback for replay?)