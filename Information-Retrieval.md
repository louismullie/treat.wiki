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

**Collection Indexing and Searching**

```ruby
    Treat.sweeten!

    # Collection is recursively scanned for files.
    c = Collection 'economist'

    # Collection is indexed using ferret 
    # (stored in economist/.index)
    c.index

    # Search for the word 'cocked' in the collection
    c.search(:ferret, :q => 'cocked').each do |doc|
      # Process the document of interest
      doc.chunk.segment
      puts doc.titles[0].value
    end
```

**Information Retrieval Combined with Processing and Annotation**

```ruby
    Treat.sweeten!
    c = Collection 'economist'

    query = 'hungary'

    c.do(
      :index => :ferret,                                       # Index the collection using Ferret.
      :search => [                                             # Search for a keyword.
        :ferret, {
          :q => query,
          :callback => lambda do |doc, score|                  # Apply a callback to documents that are retrieved.
            doc.do :chunk, :segment, :tag, :topics
            doc.set :score, score
          end
        }
      ],
      :topic_words => [                                        # Get clusters of topics for the collection with LDA.
        :lda, {
          :num_topics => 5,
          :iterations => 20,
          :words_per_topic => 5
        }
      ],
      :serialize => [
        :yaml, {
          :file => 'test.yml'
        }
      ],
      :visualize => [
        :dot, {
          :file => 'test.dot'
        }
      ]
    )
```

**Simple Keyword Extraction using TF*IDF**

Notice that we filter out every section (and their children) when calling the DOT visualizer. Otherwise, the graph would be very cluttered.

```ruby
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
```

> Warning: TF*IDF is currently fairly slow; it will be optimized soon.

**Output of Keyword Extraction using only TF*IDF**

![Output of Keyword Extraction](http://www.louismullie.com/collection-tfidf-keywords.svg)

[SVG File](http://www.louismullie.com/collection-tfidf-keywords.svg)

**Getting LDA Topics**

LDA allows you to retrieve clusters of topics within documents.

```ruby
    require 'treat'
    Treat.sweeten!
    c = Collection 'economist'

    c.do(:chunk, :segment, :tokenize)

    puts c.topic_words(
      :lda,
      :num_topics => 10,
      :words_per_topic => 5,
      :iterations => 20
    ).inspect
```

**Sample LDA output**

```ruby
    {
      0=>["square", "music", "sunlight", "electric", "consume"], 
      1=>["solar", "power", "battery", "rukus", "show"], 
      2=>["euro", "sarkozy", "mr", "merkel", "fiscal"], 
      3=>["mr", "huntsman", "government", "smaller", "loyalty"], 
      4=>["risk", "basel", "banks", "trading", "charges"],
      5=>["mr", "hand", "re-orientation", "readily", "bank"], 
      6=>["economy", "jan", "recall", "america", "countries"], 
      7=>["mr", "orban", "government", "bajnai", "bank"], 
      8=>["america", "ad", "president", "countries", "obama"], 
      9=>["banks", "ecb", "funding", "bank", "loans"]
    }
```
**Keyword Extraction using LDA combined with TF*IDF**

This exemplifies well the power of Treat's syntax. This algorithm retrieves topic words from the collection using LDA and then selects the highest ranking topic words in terms of TF*IDF to assign keywords to a document.

```ruby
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
```

**Output of Keyword Extraction using combined LDA and TF*IDF**

![Output of Keyword Extraction](http://www.louismullie.com/collection-lda-keywords.svg)

[SVG File](http://www.louismullie.com/collection-lda-keywords.svg)

**Text Categorization/Topic Assignment using a Reuters-trained Corpus**

```ruby
    Treat.sweeten!

    s = Paragraph 'Michigan, Ohio (Reuters) - Unfortunately, the RadioShack is closing.'

    s.do(
      :segment, :tokenize, :topics,
      :visualize => [:dot, {:file => 'test-topics-reuters.dot'}]
    )    
```

**Output of Text Categorization/Topic Assignment using a Reuters-trained Corpus**

View the SVG file [here](http://www.louismullie.com/test-topics-reuters.svg).

Next section: [Working With Other Languages](https://github.com/louismullie/treat/wiki/Working-With-Other-Languages) >>