_Warning_

This section is currently out of date.

**Download Stanford JAR files**

If you want to use any of the Stanford tools, be sure to download either:

- The JAR files [with models for English only](http://louismullie.com/stanford-core-nlp-english.zip) (86 MB)
- The JAR files [with models for all languages](http://louismullie.com/stanford-core-nlp-all.zip) (202 MB)

**Install Binaries**

You may want to install some of these libraries and make the binary files available in your path. This is only necessary if you plan on using the feature supplied by the relevant binary.

* The [Enju Parser](http://www-tsujii.is.s.u-tokyo.ac.jp/downloads/downloads.cgi) for deep parsing of English text.
* The [Google Ocropus OCR Engine](http://code.google.com/p/ocropus/downloads/list) to read image files.
* The [Poppler text utilities](http://poppler.freedesktop.org/) to read PDF files.
* The [Antiword MS Word Document Reader](http://www.winfield.demon.nl/) to read DOC files.
* The [Graphviz Graph Visualizer](http://www.graphviz.org/) to visualize and export DOT graphs.

On Mac OS X, it is easiest to use MacPorts to install the last four libraries:

    port install ocropus poppler antiword graphviz
