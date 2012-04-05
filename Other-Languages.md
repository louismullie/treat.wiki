Current support for other languages is as follows, _in theory_ (most of these models are untested):

- Parsers: English, French, German, Arabic, Chinese.
- Segmenters: Dutch, English, French, German, Greek, Italian, Polish, Portuguese, Russian, Spanish and Swedish.
- Taggers: English, French, German, Arabic, Chinese.
- Tag sets: 
  - Penn Tree-Bank for English
  - Negra Tag Set for German
  - Stanford Tag Set for French
  - Penn Chinese Tag Set support on the way ([can you help?](https://gist.github.com/1743913)) 

Refer to configuration options for how to set language defaults or automatic detection appropriately.

***Example: POS Tagging with multiple languages in the same text***

```ruby
    Treat.detect_language = true
    Treat.language_detection_level = :sentence

    p = Paragraph "I want to know God's thoughts; the rest are details - Albert Einstein." +
        'Wir haben die Kunst, damit wir nicht an der Wahrheit zugrunde gehen - Friedrich Nietzsche.'

    p.do :segment, :tag, :category, :visualize => [:dot, {:file => 'test.dot'}]
```

**Example output of POS tagging with multiple languages in the same text**

![Multilingual POS Tagging](http://www.louismullie.com/multilingual-tagging.svg)

[SVG File](http://www.louismullie.com/multilingual-tagging.svg)