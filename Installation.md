###Installing Treat Core

You can install Treat as a gem:

```
gem install treat
```

Or clone the git repo:

```
git clone git@github.com:louismullie/treat.git
```

###Getting Language Packages

A language package is a set of dependencies that Treat uses for a given language. This can include gems, JAR files and training models. 

You can install a package through a Ruby program or IRB session:

```ruby
require 'treat/installer'
Treat::Installer.install 'english'
```

Or install it from rake:

```
rake treat:install[english]
```

If no language is specified, English will be assumed.

###Running the Specs

You can run all spec tests:

```
rake treat:spec
```

Or choose a specific language to spec as follows:

```
rake treat:spec[language]
```

> Note: this is not available in the gem yet.

###Running the Benchmarks

You can run the benchmarks for all languages:

```
rake treat:benchmark
```

Or choose a specific language to benchmark as follows:

```
rake treat:benchmark[language]
```

> Note: this is not available in the gem yet.

###Installing Binaries

You may want to install some of the following libraries and make the binary files available in your path. This is only necessary if you plan on using the feature supplied by the relevant binary.

* The [Enju Parser](http://www-tsujii.is.s.u-tokyo.ac.jp/downloads/downloads.cgi) for deep parsing of English text.
* The [Google Ocropus OCR Engine](http://code.google.com/p/ocropus/downloads/list) to read image files.
* The [Poppler text utilities](http://poppler.freedesktop.org/) to read PDF files.
* The [Antiword MS Word Document Reader](http://www.winfield.demon.nl/) to read DOC files.
* The [Graphviz Graph Visualizer](http://www.graphviz.org/) to visualize and export DOT graphs.

It is easiest to use `port` or `apt-get` to install the last four libraries, e.g.:

    port install ocropus poppler antiword graphviz

Alternatively you can use `brew` to install all but the `ocropus` library, e.g.:

    brew install poppler antiword graphviz

##Manual Installation

###Download JARs and Models 

Any necessary JARs and model files will be downloaded when installing a language package (see above). The next section explains how to download them manually.

***Download Stanford JAR Files and Models***

If you want to use any of the Stanford tools, be sure to download either:

- The JAR files [with one tagger and one parser model for English](http://louismullie.com/treat/stanford-core-nlp-minimal.zip) (15 MB)
- The JAR files [with all models for English](http://louismullie.com/treat/stanford-core-nlp-english.zip) (150 MB)
- The JAR files [with all models for all languages](http://louismullie.com/treat/stanford-core-nlp-all.zip) (300 MB)

The JAR files should be placed under `/bin/stanford/`, and the model files under `/models/stanford/` (inside the Treat gem folder).

***Download Punkt Segmenter Models***

You can download trained segmenter models for the Punkt segmenter [here](http://louismullie.com/treat/punkt/). Models are available for Dutch, English, German, French, Greek, Italian, Polish, Portuguese, Russian, Spanish, and Swedish. 

The Punkt model files should be placed under `/models/punkt/`.

***Download Reuters Keyword Model***

You can download a general topic classification model trained on a corpus of Reuters news tickers [here](http://louismullie.com/treat/reuters/). 

Place all the model files under `/models/reuters/`.