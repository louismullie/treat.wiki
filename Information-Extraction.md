**Overview**

* [Introduction](https://github.com/louismullie/treat/wiki/Using-Treat)
* [The Basics](https://github.com/louismullie/treat/wiki/The-Basics)
* [Parsing Texts](https://github.com/louismullie/treat/wiki/Parsing-Texts)
* Information Extraction
* [Information Retrieval](https://github.com/louismullie/treat/wiki/Information-Retrieval)
* [Working With Other Languages](https://github.com/louismullie/treat/wiki/Working-With-Other-Languages)
* [Extending Treat](https://github.com/louismullie/treat/wiki/Extending-Treat)


**Named Entity and Coreference Resolution**

```ruby
    Treat.sweeten!
    p = Paragraph "Obama and Sarkozy met on January 1st to investigate the possibility of a new rescue plan." +
        "President Sarkozy is to meet Merkel next Tuesday in Berlin."

    p.do(
      :coreferences,
      :visualize => [
        :dot, { :file => 'ner-coref-extraction.dot' }
      ]
    )  
```

> Tip: to get only named entities (no coreferences) use: `p.do(:segment, :named_entity_tag, etc.)`

**Named Entity Recognition and Coreference Resolution Output**

Person names are in green, date/time information is in blue, and location information is in red. See this [gist](https://gist.github.com/1749281) for how to colorize the graph like in the example.

![Output of Time Extraction](http://www.louismullie.com/ner-coref-extraction.svg)

[SVG File](http://www.louismullie.com/ner-coref-extraction.svg) 

**Date and Time Extraction**

The annotation :date supports a variety of date formats, and the annotation :time parses natural language expressions describing events in time.

```ruby
    require 'date'
    Treat.sweeten!
    s = Section  "A bad day for leaders\n2011-12-23 - Obama and Sarkozy announced that they will start meeting every Tuesday."
   
    s.do(
      :chunk, :segment, :parse, :time, :date,
      :visualize => [:dot, {:file => 'test-date-time-extraction.dot'}]
    )
```

**Output of Time Extraction**

In the following figure, red indicates a phrase related to an event in the past, while blue indicates an event in the future, and green indicates a formatted date (e.g. 2011/02/20). See [this gist](https://gist.github.com/1748600) to learn how to colorize the graph like in the example.

![Output of Time Extraction](http://www.louismullie.com/time-extraction-stanford.svg)

[SVG File](http://www.louismullie.com/time-extraction-stanford.svg)

**Semantic Roles in Sentences**

The following code extracts and highlights the agent, patient, main verb, object and subject from phrases.

> Note: This is only available with the Enju parser until grammatical relations are supported for the Stanford Parser.

```ruby
    Treat.sweeten!
    s = Sentence 'Merkel subjected Sarkozy to her fury on Monday.'

    s.parse(:enju)

    s.do(
      :roles,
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
```

**Semantic Relationship Extraction Output**

View the SVG file [here](http://www.louismullie.com/test-relationships.svg). The main verb is in green, the patient is in blue and the agent is in red (scroll down).

Next section: [Information Retrieval](https://github.com/louismullie/treat/wiki/Information-Retrieval) >>