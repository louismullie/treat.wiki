**1. Install Treat**

    gem install treat

This will also install all language-independent dependencies for Treat. This is the only required step.

**_Warning_**

The Ferret gem is currently broken on Ruby 1.9.1 and above. You can download a patched version [here](http://pennysmalls.com/ferret-on-ruby-191) (download the .gem file and run `gem install ferret-0.11.6.19.gem`).

**2. Install Language-Dependent Dependencies**

Additional dependencies are required only for the English language. If you need to install these, run `irb` and type in the following lines:

    require 'treat'
    Treat.install(:english)

You will be prompted to determine whether you want to install additional optional dependencies (you can always install them later if you need them).

**3. Download Stanford JAR files**

If you want to use any of the Stanford tools, be sure to download either:

- The JAR files [with models for English only](http://louismullie.com/stanford-core-nlp-english.zip) (86 MB)
- The JAR files [with models for all languages](http://louismullie.com/stanford-core-nlp-all.zip) (202 MB)

Place the content of the archive /bin/ folder of the stanford-core-nlp gem. See the [stanford-core-nlp gem](https://github.com/louismullie/stanford-core-nlp) for more details.

**4. Install Binaries**

You may want to install some of these libraries and make the binary files available in your path. This is only necessary if you plan on using the feature supplied by the relevant binary.

* The [Enju Parser](http://www-tsujii.is.s.u-tokyo.ac.jp/downloads/downloads.cgi) for deep parsing of English text.
* The [Google Ocropus OCR Engine](http://code.google.com/p/ocropus/downloads/list) to read image files.
* The [Poppler text utilities](http://poppler.freedesktop.org/) to read PDF files.
* The [Antiword MS Word Document Reader](http://www.winfield.demon.nl/) to read DOC files.
* The [Graphviz Graph Visualizer](http://www.graphviz.org/) to visualize and export DOT graphs.

On Mac OS X, it is easiest to use MacPorts to install the last four libraries:

    port install ocropus poppler antiword graphviz

Next section: [Using Treat](https://github.com/louismullie/treat/wiki/Using-Treat) >>