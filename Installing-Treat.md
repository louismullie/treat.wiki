Install Ruby and run:

```ruby
gem install treat
rake install[english]
```

The first command will install all language-independent dependencies - this includes tools for reading file formats, document indexation, language detection, classifiers, LDA, and the [Stanford Core NLP](https://github.com/louismullie/stanford-core-nlp) binaries. The second command will install all the additional dependencies and model files for the language that is supplied.

If the automatic installer isn't able to complete successfully, you can try to do a [manual install](https://github.com/louismullie/treat/wiki/Manual-Install) instead.

Next section: [Using Treat](https://github.com/louismullie/treat/wiki/Using-Treat) >>