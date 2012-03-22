**Overview**

* [Introduction](https://github.com/louismullie/treat/wiki/Using-Treat)
* [The Basics](https://github.com/louismullie/treat/wiki/The-Basics)
* [Parsing Texts](https://github.com/louismullie/treat/wiki/Parsing-Texts)
* Information Extraction
* [Information Retrieval](https://github.com/louismullie/treat/wiki/Information-Retrieval)
* [Working With Other Languages](https://github.com/louismullie/treat/wiki/Working-With-Other-Languages)
* [Extending Treat](https://github.com/louismullie/treat/wiki/Extending-Treat)


***Language Extraction***

The annotation `:language` allows to retrieve the language when `Treat.detect_language` is set to `true`. Otherwise, the annotation defaults to `Treat.default_language`. `Treat.language_detection_level` defines the finest level at which to perform language detection (if possible), which defaults to `:document`. Uses the `whatlanguage` gem to perform this task.

```ruby
    Treat.detect_language = true

    a = "I want to know God's thoughts; the rest are details. - Albert Einstein"
    b = "El mundo de hoy no tiene sentido, así que ¿por qué debería pintar cuadros que lo tuvieran? - Pablo Picasso"
    c = "Un bon Allemand ne peut souffrir les Français, mais il boit volontiers les vins de France. - Goethe"
    d = "Wir haben die Kunst, damit wir nicht an der Wahrheit zugrunde gehen. - Friedrich Nietzsche"

    puts a.language    # => :eng
    puts b.language    # => :spa
    puts c.language    # => :fre
    puts d.language    # => :ger
```

**Named Entity Tagging**

The annotation `:name_tag` allows to retrieve person, location and dates in texts. Uses the Stanford NER system through the `stanford-core-nlp` bindings.

```ruby
    Treat.sweeten!
    p = Paragraph "Obama and Sarkozy met on January 1st to investigate the possibility of a new rescue plan." +
        "President Sarkozy is to meet Merkel next Tuesday in Berlin."

    p.do(
      :name_tag,
      :visualize => [
        :dot, { :file => 'name-tag-recognition.dot' }
      ]
    )  
```

**Date and Time Extraction**

The annotation `:time` allows to retrieve natural language expressions describing events in time. 

Available annotators: `:chronic` (most precise for common time expressions), `:ruby` (uses `DateTime.parse`, best for well-formatted dates), `:natural_inputs` (provides additional information concerning time recurrence).

```ruby
    Treat.sweeten!
    s = Section  "A bad day for leaders\n2011-12-23 - Obama and Sarkozy announced that they will start meeting every Tuesday."
   
    s.do(
      :chunk, :segment, :parse, :time,
      :visualize => [:dot, {:file => 'test-time-extraction.dot'}]
    )
```

Next section: [Information Retrieval](https://github.com/louismullie/treat/wiki/Information-Retrieval) >>