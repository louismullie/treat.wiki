If you now about a ruby gem, a C or JAVA program, etc. that would be nice to include in the library, or if you have built your own class that would be useful for inclusion, please fork the project and send me a pull request. 

Here is a list of ideas for contributing to the project:

* Java bindings for Wordnet (e.g. JAWS, RitaWN)
* Similarity metrics
* Classifiers and machine learning
* Export of annotations in RDF format
* Sentiment analysis (could easily be implemented using WordNet hypernyms + classifier)
* Inflection functions for other languages
* Interfaces to corpora
* Apache OpenNLP interface
* Interface to Parallel LDA
* Interface to search/indexing engines: [Spider](http://spidr.rubyforge.org/), [Ferret](
* If you want to contribute inflection functions for a new language, I suggest you contribute them as a language module to the [Ruby Linguistics gem](http://deveiate.org/projects/Linguistics/). They would then be automatically available within Treat.
Here is a list of some current development goals for the project:

* Port key sections of the code to inline C and make available as an optional extension
* Improve tests; the current ones are very loose
* Implement automated testing for languages
* Implement automated benchmarking for workers
