### Including Treat and setting encoding

Ruby 1.9 does not parse files with non-ASCII characters unless you specify the encoding. You can do so by adding a Ruby comment at the very top of the file, with the appropriate encoding, e.g.:

    # encoding: utf-8

> Note: Only UTF-8 and US-ASCII encodings have been tested for all tools at this point.

Then, require Treat to get started:

    require 'treat'

### Configuring language options

Treat handles languages based on a few user-set options. If you are only working on English texts, you can skip right to section 3. Otherwise, you may want to set the following options (shown are default values):

* `Treat.default_language = :eng`, a three-letter (ISO-639-2) symbol representing the language to default to when detect_language is set to false. 
* `Treat.detect_language = false`, a boolean value indicating whether Treat should try to detect the language of newly input text.
* `Treat.language_detection_level = :sentence`,  a symbol representing the finest level at which language detection should be performed if detect_language is true.

### Configuring the path to the Stanford JAR files

If you want to use any of the Stanford tools, be sure to [download the jar files](http://louismullie.com/stanford-core-nlp-english.zip) and place them in the /bin/ folder of the stanford-core-nlp gem. The package linked only has models for English. See the [stanford-core-nlp gem](https://github.com/louismullie/stanford-core-nlp) for more details and for how to add modules for other languages. 

### Configuring syntactic sugar

To provide the cleanest syntax possible, Treat provides a DSL for the reading, processing and annotating of texts and the creation of entities. This syntax makes entities defined by Treat available under the global namespace. 

* Turn on syntactic sugar: `Treat.sweeten!`
* Turn off syntactic sugar (default): `Treat.unsweeten!`

### Recap

Make sure you have at least the following lines at the top of your code before you begin:

    # (optional) encoding: some-encoding
    require 'treat'
    Treat.sweeten!
    # (optional) Treat.default_language = :ger   # or :fre, :ara, :chi, etc.
    # (optional) Treat.detect_language = true    # or false
    # (optional) Treat.language_detection_level = :sentence # or :word, etc.

Next section: [The basics](https://github.com/louismullie/treat/wiki/The-Basics) >>