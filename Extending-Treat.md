**Overview**

* [Introduction](https://github.com/louismullie/treat/wiki/Using-Treat)
* [The Basics](https://github.com/louismullie/treat/wiki/The-Basics)
* [Parsing Texts](https://github.com/louismullie/treat/wiki/Parsing-Texts)
* [Information Extraction](https://github.com/louismullie/treat/wiki/Information-Extraction)
* [Working With Other Languages](https://github.com/louismullie/treat/wiki/Working-With-Other-Languages)
* Extending Treat

**How to Extend Treat**

You can dynamically define your own algorithm-performing classes by adding them in the right group. Once this is done, the algorithm will be available on the right classes. Here is a dummy stemmer that removes the last letter of a word.

`Treat::Inflectors::Stemmers.add(:dummy) { |word, options={}| word[0..-2] }`

You can now use:

`'dummy'.stem(:dummy) # => dumm`
