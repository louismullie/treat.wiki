**Overview**

* [Introduction](https://github.com/louismullie/treat/wiki/Using-Treat)
* [The Basics](https://github.com/louismullie/treat/wiki/The-Basics)
* [Parsing Texts](https://github.com/louismullie/treat/wiki/Parsing-Texts)
* [Information Extraction](https://github.com/louismullie/treat/wiki/Information-Extraction)
* [Information Retrieval](https://github.com/louismullie/treat/wiki/Information-Retrieval)
* Working With Other Languages
* [Extending Treat](https://github.com/louismullie/treat/wiki/Extending-Treat)

**Working With Other Languages**

Current support for other languages is as follows:

- Parsers: English, French, German, [Arabic, Chinese in theory but untested].
- Segmenters: trained models are available for Arabic, Chinese, Dutch, English, French, German, Greek, Italian, Polish, Portuguese, Russian, Spanish and Swedish.
- Tokenizers: the English ones will work for most latin languages.
- Taggers: English, French, German, [Arabic, Chinese in theory, but untested].
- Tag sets: Penn for English, Negra for German, Penn Chinese for Chinese, simplified tag set for French.

**Segmenting and tokenizing**

    Treat.sweeten!
    Treat.detect_language = true

    a = Sentence 'I want to know God\'s thoughts; the rest are details. - Albert Einstein'
    b = Sentence 'Un bon Allemand ne peut souffrir les Français, mais il boit volontiers les vins de France. - Goethe'
    c = Sentence 'Wir haben die Kunst, damit wir nicht an der Wahrheit zugrunde gehen. - Friedrich Nietzsche'

    [a, b, c].each do |s|
      s.do(:segment, :tokenize, :tag)
      s.print_tree
    end

**POS Tagging with multiple languages in the same text**

    Treat.sweeten!
    Treat.detect_language = true
    Treat.language_detection_level = :sentence

    p = Paragraph 'I want to know God\'s thoughts; the rest are details - Albert Einstein.' +
        'Wir haben die Kunst, damit wir nicht an der Wahrheit zugrunde gehen - Friedrich Nietzsche.'

    p.do(:segment, :tokenize, :tag, :category, :visualize => [:dot, {:file => 'test.dot'}])

**Example output of POS tagging with multiple languages in the same text**

![Multilingual POS Tagging](http://www.louismullie.com/multilingual-tagging.svg)

[SVG File](http://www.louismullie.com/multilingual-tagging.svg)
