###Introduction

All of the following configuration options are facultative, but may be useful to you. Shown are default values.

###Encoding

Ruby 1.9 does not parse files with non-ASCII characters unless you specify the encoding. 
You can do so by adding a Ruby comment at the very top of the file, with the appropriate encoding, e.g.:

```ruby
    # encoding: utf-8
```

###Verbosity

```ruby
    # A boolean value indicating whether to silence 
    # the output of external libraries (e.g. Stanford
    # tools, Enju, LDA) when they are used. 
    Treat.silence = true

    # A boolean value indicating whether to output 
    # information useful for debugging purposes.
    Treat.debug = false
```

###Languages and language detection

```ruby

    # A three-letter (ISO-639-2) symbol representing 
    # the language to default to when detect_language 
    # is set to false. 
    Treat.default_language = :eng

    # A boolean value indicating whether Treat should 
    # try to detect the language of newly input text.
    Treat.detect_language = false

    # A symbol representing the finest level at which 
    # language detection should be performed if 
    # detect_language is true.
    Treat.language_detection_level = :sentence
```

###Syntactic Sugar

```ruby

    # Creates builders for the classes classes of all 
    # textual entities (Word, Sentence, etc.) under 
    # the global namespace (enabled by default).
    Treat.sweeten!

    # Remove aliases under the global namespace.
    Treat.unsweeten!
```
Next section: [The basics](https://github.com/louismullie/treat/wiki/The-Basics) >>