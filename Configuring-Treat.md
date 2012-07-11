###Configuration Options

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
Treat.core.verbosity.silence = true

# A boolean value indicating whether to output 
# information useful for debugging purposes.
Treat.core.verbosity.debug = false
```

###Languages

```ruby
# A boolean value indicating whether Treat should 
# try to detect the language of newly input text.
Treat.core.language.detect = false

# The language to default to when detection is off.
Treat.core.language.default = :english

# A symbol representing the finest level at which 
# language detection should be performed if 
# language detection is turned on.
Treat.core.language.detect_at = :sentence
```

###Paths

```ruby
# A directory in which to create temporary files.
Treat.core.paths.tmp = '/treat-X/tmp/'

# A directory in which to store downloaded files.
Treat.core.paths.files = '/treat-X/files/'

# The directory containing executables and JAR files.
Treat.core.paths.bin = '/treat-X/bin/'

# The directory containing training models.
Treat.core.paths.models = '/treat-X/models/'
```