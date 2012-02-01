To install Treat, you need to [install Ruby](http://www.ruby-lang.org/en/downloads/) and run the following command in the terminal (where sudo is optional, depending on your configuration):

`(sudo) gem install nat`

Treat has several gem dependencies, and will try to install all of them by default. Additionally, some parts of the library require external programs in the form of executable files. To use these modules, you must install the relevant libraries manually and make them available in your path:

* The [Enju Parser](http://www-tsujii.is.s.u-tokyo.ac.jp/downloads/downloads.cgi) to parse English text.
* The [Google Ocropus OCR Engine](http://code.google.com/p/ocropus/downloads/list) to read image files.
* The [Poppler text utilities](http://poppler.freedesktop.org/) to read PDF files.
* The [Antiword MS Word Document Reader](http://www.winfield.demon.nl/) to read DOC files.
* The [Graphviz Graph Visualizer](http://www.graphviz.org/) to visualize and export DOT graphs.

On Mac OS X, it is easiest to use MacPorts to install the last five libraries:

    port install ocropus poppler antiword graphviz

Finally, the JAR files for the Stanford NLP utilities must be available under their respective folders in the /bin/ directory of the stanford-core-nlp gem ([more information](https://github.com/louismullie/stanford-core-nlp)).