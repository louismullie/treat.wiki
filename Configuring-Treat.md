###Configuration

All values shown on this page are the default values for the relevant configuration options.

> Note: Version 1.1.0 breaks backward compatibility for all configuration options.

###Encoding

Ruby 1.9 does not parse files with non-ASCII characters unless you specify the encoding. 
You can do so by adding a Ruby comment at the very top of the file, with the appropriate encoding, e.g.: `# encoding: utf-8`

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
Treat.core.paths.tmp = '/X/tmp/'

# A directory in which to store downloaded files.
Treat.core.paths.files = '/X/files/'

# The directory containing executables and JAR files.
Treat.core.paths.bin = '/X/bin/'

# The directory containing training models.
Treat.core.paths.models = '/X/models/'
```

Where `/X/` is the Treat gem folder.