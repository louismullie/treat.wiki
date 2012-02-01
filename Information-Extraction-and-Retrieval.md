**Simple Keyword Extraction using TF*IDF**

    Treat.sweeten!

    c = Collection 'economist'

    c.annotate(:chunk, :segment, :tokenize, :keywords)

    # Print the title of each document and its keywords.
    c.each_document do |doc|
      puts doc.titles[0].to_s
      puts doc.keywords.inspect
    end

    # Save a DOT graph
    c.visualize(
      :dot, 
      :file => 'test-tfidf.dot', 
      :filter_out => [:section]
    )

**Output of Keyword Extraction using only TF*IDF**

![Output of Keyword Extraction](http://www.louismullie.com/collection-tfidf-keywords.svg)

[SVG File](http://www.louismullie.com/collection-tfidf-keywords.svg)

**Advanced Keyword Extraction using LDA combined with TF*IDF**

This exemplifies well the power of Treat's syntax.

    Treat.sweeten!

    c = Collection 'economist'

    c.each_document do |doc| 
      doc.chunk.segment.tokenize
    end

    # Get the topic words using LDA and select
    # keywords from the topic words by ranking them
    # by tf*idf.

    c.annotate(
      :chunk => :default,
      :segment => :stanford,
      :tokenize => :stanford,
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
      ]
    )

    # Print the topic words for the collection.
    puts c.topic_words.inspect

    # Save a DOT graph
    c.visualize(
      :dot, 
      :file => 'test-lda-tfidf.dot', 
      :filter_out => [:section]
    )

**Output of Keyword Extraction using combined LDA and TF*IDF**

![Output of Keyword Extraction](http://www.louismullie.com/collection-lda-keywords.svg)

[SVG File](http://www.louismullie.com/collection-lda-keywords.svg)


**Time Extraction**


