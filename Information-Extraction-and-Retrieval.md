**Load a collection, process it and find keywords using tf*idf:**

This really shows the power of Treat's syntax.

    Treat.sweeten!

    c = Collection 'economist'

    c.each_document do |doc| 
      doc.chunk.segment.tokenize
    end

    # Get the topic words using LDA and select
    # keywords for each text by ranking them
    # by tf*idf.

    c.annotate(  # with
      :keywords => [ # using
        :topics_tf_idf, # with options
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

    # Print the title of each document and its keywords.
    c.each_document do |doc|
      puts doc.titles[0].to_s
      puts doc.keywords.inspect
    end

    # Save a DOT graph
    c.visualize(
      :dot, 
      :file => 'test.dot', 
      :filter_out => [:section]
    )

_Output_

![Output of Keyword Extraction](http://www.louismullie.com/collection-lda-keywords.svg)

[SVG File](http://www.louismullie.com/collection-lda-keywords.svg)