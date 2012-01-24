# Step 1: Including Treat

`require 'treat'`

# Step 2: Configuring Language Options

A number of options related to how Treat handles languages should be set. If you are only working on English texts, you can skip right to section 3. Otherwise, you may want to set the following options:

* Treat.default_language => a three-letter (ISO-639-2) symbol representing a language to default to when detect_language is set to false. Default: `Treat.default_language = :eng`
* Treat.detect_language => a boolean value indicating whether Treat should try to detect the language of newly input text. `Treat.detect_language = false`
* Treat.language_detection_level => a symbol representing the finest level at which language detection should be performed. Default: `Treat.language_detection_level = :sentence`


