To install Treat, you need to [install Ruby](http://www.ruby-lang.org/en/downloads/) and run the following command in the terminal (where sudo is optional, depending on your configuration):

`(sudo) gem install nat`

Treat has several gem dependencies, and will try to install all of them by default. Additionally, some parts of the library require external programs in the form of executable files. To use these modules, you must install the relevant libraries manually and make them available in your path:

* The [Enju Parser](http://www-tsujii.is.s.u-tokyo.ac.jp/downloads/downloads.cgi) to parse English text.
* The [Google Ocropus OCR Engine](http://code.google.com/p/ocropus/downloads/list) to read image files.
* The [GNU OCR Engine](http://jocr.sourceforge.net/) to read image files.
* The [Poppler text utilities](http://poppler.freedesktop.org/) to read PDF files.
* The [Antiword MS Word Document Reader](http://www.winfield.demon.nl/) to read DOC files.
* The [Graphviz Graph Visualizer](http://www.graphviz.org/) to visualize and export DOT graphs.

On Mac OS X, it is easiest to use MacPorts to install the last five libraries:

    port install ocropus
    port install gocr
    port install poppler
    port install antiword
    port install graphviz

Finally, the JAR files for the Stanford NLP utilities must be available under their respective folders in the /bin/ directory of the gem.

* The [Stanford Parser](http://nlp.stanford.edu/software/lex-parser.shtml#Download)
* The [Stanford POS Tagger](http://nlp.stanford.edu/software/tagger.shtml#Download)

Treat will attempt to find the following files (-X can be anything):

* /bin/stanford-parser-X/stanford-parser-X.jar
* /bin/stanford-tagger-X/stanford-postagger-X.jar

Alternatively, you may specify a directory in which to look for these libraries at runtime (no trailing slash), for example:

`Treat.bin = '/usr/local/bin'`

