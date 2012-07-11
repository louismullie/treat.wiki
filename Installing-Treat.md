###Treat Core

You can install Treat as a gem:

```
gem install treat
```

Or clone the git repo:

```
git clone git@github.com:louismullie/treat.git
```

###Language Packages

A language package is a set of dependencies that Treat uses for a given language. This can include gems, JAR files and training models. 

You can install a package through a Ruby program or IRB session:

```ruby
require 'treat'
Treat.install :language
```

Or install it from rake:

```
rake treat:install[language]
```

If no language is specified, English will be assumed.

**Running the specs**

You can run all spec tests:

```
rake treat:spec
```

Or choose a specific spec test file as follows:

```
rake treat:spec[file]
```

Next section: [Using Treat](https://github.com/louismullie/treat/wiki/Using-Treat) >>