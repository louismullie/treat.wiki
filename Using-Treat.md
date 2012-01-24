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
> `word = Treat::Entities::Word 'grizzly'`
> In the rest of this document, we are assuming you have turned syntactic sugar on. If you choose not to, simply prefix the name of entities by `Treat::Entities::`, as above.

## The basic structure of Treat

Treat is composed of:

* A tree model to represent textual and linguistic entities, from a single word to a collection of texts. These are the classes in the Treat::Entities module. All entities extend the Treat::Tree::Node class, an “abstract” tree node structure.
    - A **Collection** represents a folder with different textual documents.
    - A **Document** represents a file with a textual content.
    - A **Section** represents a logical subdivision of a document.
    - A **Zone** can be a Title, a Paragraph or a List and represents an intra-section division of content.
    - A **Sentence** represents just that.
    - A **Constituent** can be a Phrase or a Clause and represents a syntactical unit.
    - A **Token** can be a Word, a Number, a Punctuation or a Symbol (non-punctuation, non-alphanumeric characters).
* Six general categories of algorithms performing similar functions, clustered into groups of algorithms performing identical functions.
    - **Detectors** find out the meta-characteristics of an entity (language, encoding, format detection). 
    - **Processors** perform the building of tree of entities representing texts (chunking, segmenting, tokenizing, parsing).
    - **Lexicalizers** give lexical information about words (synsets, tag, word category).
    - **Extractors** extract semantic information about an entity (topic, date, time, named entity).
    - **Inflectors** allow to retrieve the different inflections of a word (declensors, conjugators, stemmers, lemmatizers).
    - **Formatters** handle the conversion of entities to and from different formats (readers, serializers, unserializers, visualizers).
