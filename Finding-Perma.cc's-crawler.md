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

### Previous comparisons

WARCProxy has a [comparison](https://github.com/odie5533/WarcProxy#comparison) of a few options (including Wayback, WARCProxy, and wget) used on the PC Gamer website, with pictures. The bottom line is: "The only method used that crawled the Flash ads on the site was using WarcProxy to manually navigate to the site." In other words, they browsed the site in an ordinary browser, and had a proxy server record every http request into a WARC file.

### Candidates

* Internet Archive's [Heretrix](https://webarchive.jira.com/wiki/display/Heritrix/Heritrix) and [Wayback](https://webarchive.jira.com/wiki/display/wayback/Wayback+Installation+and+Configuration+Guide)
* [GNU Wget](http://www.gnu.org/software/wget/)
* [Aleph Archive](http://aleph-archives.com/)'s UXTR (and Wayback for replay?)
* [WARCProxy](https://github.com/odie5533/WarcProxy) (and Wayback for replay?)
* [WarcMITMProxy](https://github.com/odie5533/WarcMITMProxy) (version of WARCProxy that can handle https sites)
* [HTTrack](http://www.httrack.com/html/fcguide.html)
* [archiveteam.org's list of WARC tools](http://www.archiveteam.org/index.php?title=The_WARC_Ecosystem)
* Chrome (see below)
* Firefox with Mozilla Archive Format plugin (see below)

### Mainstream rendering engines as archivers

__Update__: What is discussed below is basically equivalent to using WarcMITMProxy to capture a PhantomJS or Selenium session, assuming we have some way to then play the WARC back.

The alternative to one of the custom archival tools above is to piggyback on one of the popular, open-source rendering engines -- Chromium/Webkit or Firefox in particular.

This is the same strategy we're using for our screen capture: PhantomJS renders the page identically to Chrome (in theory), so sites that work in Chrome will also work for our screen capture. Since just about every site is tested against Chrome, that's the best screen capture we can hope for. It's not going to work for 100% of sites, but any alternative would be worse. The general rule would be: we should take our screenshot using the current most popular browser if possible.

Likewise, the list of files we need to save to get a good reliable archive is, at a minimum, _the list of files PhantomJS had to download to generate a good screenshot._ Right? So the general rule would be, our archive tool should at a minimum archive all of the files that the most popular browser downloads in order to render the page. If we just hacked PhantomJS to save a copy of everything it had to download when taking the screenshot, we'd be 90% of the way there.

The remaining problem is how to edit all the saved files so the relative links still work; I think we really don't want to be writing that code ourselves. So the question is, are there any tools that use Chrome or Firefox for parsing and rendering, but then save all the files so they're properly edited into an offline archive? Ideally we want this tool to be used by a whole lot of people so it's as widely tested as possible.

I looked around and PhantomJS doesn't have that capability built in as far as I can tell. It's seen as a Chromium-level feature instead of a Webkit-level feature. So one braindead-but-appealing option is to right-click in Chrome, choose Save as ..., and save as "Webpage, Complete." Incredibly simple, probably the most widely-used page archiving tool there is.

A similar option -- more sophisticated, less widely used -- is [Mozilla Archive Format](http://maf.mozdev.org/). This is a semi-official (?) plugin that allows Firefox to save zipped archives that "Include video and audio, WebM, Vorbis, Theora and more" in an open "MAFF" format defined by Mozilla.

So basically the suggestion is to include ordinary Chrome and Firefox (with MAF plugin) archives alongside the ones by dedicated archiving tools. If they're better, then we can figure out how to generate them from the command line.

### Features We Would Like:

It would be cool if whatever tool we're using let us sign the WARCs -- after the archiving is complete, slap a signature on with a perma.cc private key to certify that the WARC accurately represents the archiving session. Maybe that's a separate layer, but if it happens to be built in, all the better.