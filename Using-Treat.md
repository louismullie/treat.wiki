## Getting started

### Including Treat

`require 'treat'`

### Configuring language options

Treat handles languages based on a few user-set options. If you are only working on English texts, you can skip right to section 3. Otherwise, you may want to set the following options (shown are default values):

* `Treat.default_language = :eng`, a three-letter (ISO-639-2) symbol representing the language to default to when detect_language is set to false. 
* `Treat.detect_language = false`, a boolean value indicating whether Treat should try to detect the language of newly input text.
* `Treat.language_detection_level = :sentence`,  a symbol representing the finest level at which language detection should be performed.

### Configuring the path to the Stanford JAR files

The variable Treat.bin holds the path in which the toolkit will look to find the stanford JAR files (see [installation procedure](https://github.com/louismullie/treat/wiki/Installing-Treat) for more details). The default value is the path of the /bin/ folder in the gem's directory. If you are not using the Stanford files, you do not need to worry about this.

### Configuring syntactic sugar

To provide the cleanest syntax possible, Treat provides a "DSL" for the reading of texts and the creation of entities. This syntax makes entities defined by Treat available under the global namespace. 

* Turn on syntactic sugar: `Treat.edulcorate`
* Turn off syntactic sugar (default): `Treat.unedulcorate`


> Note: Turning on syntactic sugar allows you to use the following syntax:
> `word = Word 'grizzly'`
> Instead of:
> `word = Treat::Entities::Word 'grizzly'`.
> In the rest of this document, we are assuming you have turned syntactic sugar on. If you choose not to, simply prefix the name of entities by `Treat::Entities::`, as above.

## Jumping Right In

Let's load in a plain text file, and split it into sections, sentences and tokens:

    include 'treat'
    Treat.edulcorate
    d = Document 'test.txt'
    d.chunk.segment.tokenize
    d.print_tree }}}
