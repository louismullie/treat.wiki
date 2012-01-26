## Getting started

### Including Treat and setting encoding

Ruby 1.9 does not parse files with non-ASCII characters unless you specify the encoding. You can do so by adding a Ruby comment at the very top of the file, with the appropriate encoding, e.g.:

    # encoding: utf-8

Then, require Treat to get started:

    require 'treat'

### Configuring language options

Treat handles languages based on a few user-set options. If you are only working on English texts, you can skip right to section 3. Otherwise, you may want to set the following options (shown are default values):

* `Treat.default_language = :eng`, a three-letter (ISO-639-2) symbol representing the language to default to when detect_language is set to false. 
* `Treat.detect_language = false`, a boolean value indicating whether Treat should try to detect the language of newly input text.
* `Treat.language_detection_level = :sentence`,  a symbol representing the finest level at which language detection should be performed.

### Configuring the path to the Stanford JAR files

If you are not using the Stanford files, you do not need to worry about this. The variable Treat.bin holds the path in which the toolkit will look to find the stanford JAR files (see [installation procedure](https://github.com/louismullie/treat/wiki/Installing-Treat) for more details). The default value is the path of the /bin folder in the gem's directory. You can change this by setting (e.g.):

    Treat.bin = '/usr/local/bin'

### Configuring syntactic sugar

To provide the cleanest syntax possible, Treat provides a DSL for the reading of texts and the creation of entities. This syntax makes entities defined by Treat available under the global namespace. 

* Turn on syntactic sugar: `Treat.sweeten`
* Turn off syntactic sugar (default): `Treat.unsweeten`


Turning on syntactic sugar allows you to create entities in this fashion: 

    word = Word 'grizzly'

Instead of the longer, unsweetened form:

    word = Treat::Entities::Word 'grizzly' 

In the rest of this document, we are assuming you have turned syntactic sugar on. If you choose not to, simply prefix the name of entities by `Treat::Entities::`, as above.

## Input/Output

### Before starting...

Make sure you have at least the following lines at the top of your code:

    # (optional) encoding: some-encoding
    require 'treat'
    Treat.edulcorate
    # (optional) Treat.default_language = :eng, :ger, :fra, etc.
    # (optional) Treat.detect_language = true
    # (optional) Treat.language_detection_level = :word, :sentence, :document, etc.

You may also want to put a couple of texts to try stuff on in the same folder as the script above.

### Loading text from a document

You can create a document simply by running:

    doc = Document 'filename.txt'

Supported filetypes are .txt, .pdf, .html, .doc, .odt, .abw, .png, .jpg and .gif. Treat will automatically try to extract the text from the file you supply to it based on its format.

### Loading a collection of texts

Loading a collection of texts is done by running:

    coll = Collection 'folder'

The folder will be searched recursively for supported file types, and text will be extracted from each file.

### Serializing an entity

Any entity (for example, a document or a collection, but also a sentence or a word) can be serialized by calling:

    entity.serialize

You are responsible for saving the file. The default serialization format is YAML. An XML serializer is also available, and can be accessed by calling:

    entity.serialize(:xml)

### Loading serialized entities

Once you have serialized an entity, you can revive it by recreating the same type of entity with the serialized file:

    coll = Collection 'serialized.xml'

## Looking into entities

### Sending messages to entities

Entities accept messages in the following standard format:

    entity.message([:delegate[, option1: value [, option2: value]]])
    # or...
    entity.message([:delegate[, :option1 => value [, :option2 => value]]])

Where both the delegate name and the options are facultative.

### Basic selection and iteration of entities

This attempts to find the entity with the given ID in the children of the entity:

`entity.find(id)`	

This yields each first-level child of the entity (non-recursive):

`entity.each { |child| ... }`	

This yields each descendent of the entity that has one of the supplied types (recursive):

`entity.each_entity(:type1, :type2, ...) { |child| ... } `	

### Magic methods

## Full list of algorithms