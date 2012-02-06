**Overview**

* [Introduction](https://github.com/louismullie/treat/wiki/Using-Treat)
* [The Basics](https://github.com/louismullie/treat/wiki/The-Basics)
* [Parsing Texts](https://github.com/louismullie/treat/wiki/Parsing-Texts)
* [Information Extraction](https://github.com/louismullie/treat/wiki/Information-Extraction)
* Information Retrieval
* [Working With Other Languages](https://github.com/louismullie/treat/wiki/Working-With-Other-Languages)
* [Extending Treat](https://github.com/louismullie/treat/wiki/Extending-Treat)

**Setting up a Text Collection**

To test the scripts on this page, you should have a small collection of texts to work with. For example, to get started, you can download a small sample collection of texts from The Economist [here](http://www.louismullie.com/economist.zip), and put the economist/ folder in the same directory as your script.

> Note: The sample collection contains seven articles of similar length (~ 700 words) from The Economist's financial/international section. These articles are provided in a mix of formats (txt/html/doc/abw/odt/pdf) for testing purposes.
> Note: The information retrieval capabilities of Treat are currently very limited, but a lot is on the way for future versions!

**Simple Keyword Extraction using TF*IDF**

Notice that we filter out every section (and their children) when calling the DOT visualizer. Otherwise, the graph would be very cluttered.

    Treat.sweeten!
    c = Collection 'economist'

    c.do(
      :chunk, :segment,
      :tokenize, :keywords,
      :visualize => [
        :dot, { 
          :file => 'test-tfidf.dot', 
          :remove_types => [:section] 
        }
      ]
    )

> Warning: TF*IDF is currently pretty slow; it will be optimized soon.

**Output of Keyword Extraction using only TF*IDF**

![Output of Keyword Extraction](http://www.louismullie.com/collection-tfidf-keywords.svg)

[SVG File](http://www.louismullie.com/collection-tfidf-keywords.svg)

**Advanced Keyword Extraction using LDA combined with TF*IDF**

This exemplifies well the power of Treat's syntax. This algorithm retrieves topic words from the collection using LDA and then selects the highest ranking topic words in terms of TF*IDF to assign keywords to a document.

    Treat.sweeten!
    c = Collection 'economist'

    c.do(
      :chunk, :segment, :tokenize,
      :keywords => [
        :topics_tf_idf, 
        {
          :num_keywords => 5,
          :topics =>   
            c.topic_words(
              :lda,
              :num_topics => 20,
              :words_per_topic => 20,
              :iterations => 20
            )
        }
      ],
      :visualize => [
        :dot, { 
           :file => 'test-lda-tfidf.dot', 
           :remove_types => [:section]
        }
      ]
    )

**Output of Keyword Extraction using combined LDA and TF*IDF**

![Output of Keyword Extraction](http://www.louismullie.com/collection-lda-keywords.svg)

[SVG File](http://www.louismullie.com/collection-lda-keywords.svg)

Next section: [Working With Other Languages](https://github.com/louismullie/treat/wiki/Working-With-Other-Languages) >>