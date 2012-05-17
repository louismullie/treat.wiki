Current support for other languages is as follows, _in theory_ (most of these models are untested):

- Parsers: English, French, German, Arabic, Chinese.
- Segmenters: Dutch, English, French, German, Greek, Italian, Polish, Portuguese, Russian, Spanish and Swedish.
- Taggers: English, French, German, Arabic, Chinese.
- Tag sets: 
  - Penn Treebank for English
  - Stuttgart-Tübingen Tag Set for German
  - Paris7 Tag Set for French

Refer to configuration options for how to set language defaults or automatic detection appropriately.

***Example: POS Tagging with Language Detection***

```ruby

Treat.detect_language = true

s1 = "I want to know God's thoughts; the rest are details - AE. "
s2 = "Bienvenue au château! Mettez-vous tous bien à l'aise - SI."
par = Paragraph (s1 + s2)

par.do :segment, :tag, :category

```