**Overview**

* [Introduction](https://github.com/louismullie/treat/wiki/Using-Treat)
* [The Basics](https://github.com/louismullie/treat/wiki/The-Basics)
* [Parsing Texts](https://github.com/louismullie/treat/wiki/Parsing-Texts)
* Information Extraction
* [Working With Other Languages](https://github.com/louismullie/treat/wiki/Working-With-Other-Languages)
* [Extending Treat](https://github.com/louismullie/treat/wiki/Extending-Treat)

**Setting up a Text Collection**

To test the scripts on this page, you should have a small collection of texts to work with. For example, to get started, you can download a small sample collection of texts from The Economist [here](http://www.louismullie.com/economist.zip), and put the economist/ folder in the same directory as your script.

> Note: The sample collection contains seven articles of similar length (~ 700 words) from The Economist's financial/international section. These articles are provided in a mix of formats (txt/html/doc/abw/odt/pdf) for testing purposes.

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
          :filter_out => [:section] 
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
           :filter_out => [:section]
        }
      ]
    )

**Output of Keyword Extraction using combined LDA and TF*IDF**

![Output of Keyword Extraction](http://www.louismullie.com/collection-lda-keywords.svg)

[SVG File](http://www.louismullie.com/collection-lda-keywords.svg)


**Time Extraction**

Notice the use of lambdas to colorize the graph based on whether a time event is in the past or the future.

    Treat.sweeten!
    s = Section  "A walk in the park\n"+
    'Obama and Sarkozy met on January 1st to investigate the possibility of a new rescue plan. ' +
    'The French president Sarkozy is to meet Merkel next Tuesday.'

    s.do(
      :chunk, :segment, :parse, :time,
      :visualize => [
        :dot, {
          :file => 'time-extraction.dot',
          :colors => {
            :red => lambda { |entity| 
              entity.has?(:time) and
              entity.time[:start_time] < DateTime.now 
            },
            :blue => lambda { |entity| 
              entity.has?(:time) and
              entity.time[:start_time] > DateTime.now 
            }
          }
        }
      ]
    )

**Output of Time Extraction**

In the following figure, red indicates a phrase related to an event in the past ("Obama and Sarkozy met on January 1st..."), while blue indicates an event in the future ("The French president Sarkozy is to meet Merkel next Tuesday."). Also see an [alternative graph](http://www.louismullie.com/time-extraction-enju.svg) in which the Enju parser, rather than the Stanford parser, has been used.

![Output of Time Extraction](http://www.louismullie.com/time-extraction-stanford.svg)

[SVG File](http://www.louismullie.com/time-extraction-stanford.svg)

**Semantic Relationships Between Entities**

The following code extracts and highlights agent-verb-patient information from sentences. Note that this is only available with the Enju parser until grammatical relations are supported for the Stanford Parser.

    s = Sentence 'Merkel subjected Sarkozy to her fury on Monday.'

    s.parse(:enju)

    s.do(
      :patient, :main_verb, :agent, 
      :visualize =>
        [:dot, {
          :file => 'test-relationship-extraction.dot',
          :colors => {
            :green =>  lambda { |entity| entity.is_main_verb? },
            :blue =>   lambda { |entity| entity.is_patient? },
            :red =>    lambda { |entity| entity.is_agent? }
            }
          }
        ]
    )

**Semantic Relationship Extraction Output**

View the SVG file [here](http://www.louismullie.com/test-relationships.svg). The main verb is in green, the patient is in blue and the agent is in red (scroll down).

**Named Entity and Coreference Resolution Extraction**

    Treat.sweeten!
    p = Paragraph "Obama and Sarkozy met on January 1st to investigate the possibility of a new rescue plan." +
        "President Sarkozy is to meet Merkel next Tuesday in Berlin."

    p.do(
      :segment, :tokenize,
      :coreferences,
      :visualize => [
        :dot, {
          :file => 'ner-coref-extraction.dot',
          :colors => {
            :green => lambda do |entity| 
              entity.has?(:named_entity_tag) && 
              entity.named_entity_tag == :person
            end,
            :blue => lambda do |entity| 
              entity.has?(:named_entity_tag) &&
              entity.named_entity_tag == :date
            end,
            :red => lambda do |entity| 
              entity.has?(:named_entity_tag) &&
              entity.named_entity_tag == :location
            end
          }
        }
      ]
    )    

> Note: to get only named entities (no coreferences) use: `p.do(:named_entity_tag, etc.)`

**Named Entity and Coreference Resolution Extraction Output**

Person names are in green, date/time information is in blue, and location information is in red.

![Output of Time Extraction](http://www.louismullie.com/ner-coref-extraction.svg)

[SVG File](http://www.louismullie.com/ner-coref-extraction.svg)

**Text Categorization/Topic Assignment using a Reuters-trained Corpus**

    Treat.sweeten!

    s = Paragraph 'Michigan, Ohio (Reuters) - Unfortunately, the RadioShack is closing.'

    s.segment.tokenize.topics
    s.do(
      :segment, :tokenize, :topics,
      :visualize => [
          :dot, {
            :file => 'test.dot',
            :filter_out => [:token]
          }
        ]
    )    

**Output of Text Categorization/Topic Assignment using a Reuters-trained Corpus**

View the SVG file [here](http://www.louismullie.com/topic-extraction-reuters.svg). 

Next section: [Working With Other Languages](https://github.com/louismullie/treat/wiki/Working-With-Other-Languages) >>