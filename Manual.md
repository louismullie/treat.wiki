##Configuration

All values shown on this page are the default values for the relevant configuration options.

> Note: Version 1.1.0 breaks backward compatibility for all configuration options.

###Encoding

Ruby 1.9 does not parse files with non-ASCII characters unless you specify the encoding. 
You can do so by adding a Ruby comment at the very top of the file, with the appropriate encoding, e.g.: `# encoding: utf-8`

###Verbosity

```ruby
# A boolean value indicating whether to silence 
# the output of external libraries (e.g. Stanford
# tools, Enju, LDA) when they are used. 
Treat.core.verbosity.silence = true

# A boolean value indicating whether to output 
# information useful for debugging purposes.
Treat.core.verbosity.debug = false
```

###Languages

```ruby
# A boolean value indicating whether Treat should 
# try to detect the language of newly input text.
Treat.core.language.detect = false

# The language to default to when detection is off.
Treat.core.language.default = :english

# A symbol representing the finest level at which 
# language detection should be performed if 
# language detection is turned on.
Treat.core.language.detect_at = :sentence
```

###Paths

```ruby
# A directory in which to create temporary files.
Treat.core.paths.tmp = '/X/tmp/'

# A directory in which to store downloaded files.
Treat.core.paths.files = '/X/files/'

# The directory containing executables and JAR files.
Treat.core.paths.bin = '/X/bin/'

# The directory containing training models.
Treat.core.paths.models = '/X/models/'
```

Where `/X/` is the Treat gem folder.

## Entities

###Creating Entities From Strings

```ruby
# Create a word
word = Word 'run'
	
# Create a phrase
phrase = Phrase 'am running'

# Create a sentence
sentence = Sentence 'Welcome to Treat!'

# Create a section
section = Section "A small text\nA factitious paragraph."
```

###Creating Documents From Files and URLs

```ruby	
# Format X can be .txt, .doc, .htm(l), .abw, .odt,
# .pdf with poppler-utils installed
# .doc with antiword installed
# .jpg, .gif or .png with ocropus installed	
d = Document 'text.X'	

# Format will assumed to be HTML if no file extension.
d = Document 'http://www.example.com/XX/XX'
```

###Creating Collections from Folders

```ruby	
# Folder is recursively searched for files 
# with any of the formats above		
c = Collection 'existing_folder'

# Folder is created and collection is opened.
c = Collection 'new_folder'

# Documents added to the collection are copied 
# to the newly created folder.
d = Document 'http://www.someurl.com'
c << d
```

## Information Retrieval

###Indexing

This builds a searchable index for a collection.

```ruby
c = Collection 'folder'
c.index 
```

###Searching

This allows to retrieve documents inside a collection by searching through the index.

```ruby
c.search(:q => 'some query').each do |doc|
  # Process the document of interest
end
```

##Text Processing

###Chunkers

Chunkers split a document into its logical zones (sections, titles and paragraphs).

```ruby
d = Document 'doc.html'
d.chunk
```

###Segmenters

Segmenters split a zone of text into sentences.

```ruby
p = Paragraph 'A walk in the park. A trip on a boat.'
p.segment
```

###Tokenizers

Tokenizers split sentences and phrases into tokens.

```ruby
s = 'An uninteresting sentence that is not one.'
s.tokenize
```

###Parsers

Parsers parse a sentence or phrase into its syntactical tree.

```ruby
s = 'The prospect of an Asian arms race is genuinely frightening.'
s.parse
```

###Chains

You can chain any number of processors using `do`.

```ruby

sect = Section  "A walk in the park\n"+
'Obama and Sarkozy met this friday to investigate ' +
'the possibility of a new rescue plan. The French ' +
'president Sarkozy is to meet Merkel next Tuesday.'

sect.do :chunk, :segment, :tokenize, :parse

```

##Word Annotations

###Lexical Information

***Lexical Category and Tag***

```ruby
'run'.tag			# => "VB"
'run'.category			# => :verb
'inflection'.tag		# => "NN"
'inflection'.category		# => :noun
```

***Synonyms, Antonyms, Hypernyms and Hyponyms***

```ruby
'ripe'.synonyms
	# => ["mature", "ripe(p)", "good", "right", "advanced"]
'ripe'.antonyms
	# => ["green", "unripe", "unripened", "immature"]
'coffee'.hypernyms
	# => ["beverage", "drink",  [...], "drinkable", "potable"]
'juice'.hyponyms
	# => ["lemon_juice", "lime_juice", [...], "digestive_fluid"]
```

###Inflection

***Stemming***

```ruby
'running'.stem			# => "run"
'inflection'.stem		# => "inflect"
```

***Word declension***

```ruby
'inflection'.plural		# => "inflections"
'inflections'.singular		# => "inflection"
```

***Verb inflection***

```ruby
'running'.infinitive		# => "run"
'run'.present_participle	# => "running"
'runs'.plural_verb		# => "run"
```
	
***Number inflection***

```ruby
20.ordinal			# => "twentieth"
20.cardinal			# => "twenty"
```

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

**Keyword Extraction**

The annotation `:keywords` allows to retrieve the keywords of a document. Uses a naive TF*IDF approach.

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

> Notice that we filter out every section (and their children) when calling the DOT visualizer. Otherwise, the graph would be very cluttered.

**Topic Word Extraction**

The annotation `:topic_words` allows you to retrieve clusters of topics within documents. Uses Latent Dirichlet Allocation (LDA).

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

**General Topic Extraction**

The annotation `:topic` allows to retrieve the general topic of a text. Uses a model trained on a large set of Reuters articles.

```ruby
    Treat.sweeten!

    s = Paragraph 'Michigan, Ohio (Reuters) - Unfortunately, the RadioShack is closing.'

    s.do(
      :segment, :tokenize, :topics,
      :visualize => [:dot, {:file => 'test-topics-reuters.dot'}]
    )    
```

Next section: [Information Retrieval](https://github.com/louismullie/treat/wiki/Information-Retrieval) >>

## Other Languages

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

##Extending Treat

Extending Treat within your program is extremely simple. You can dynamically define your own pluggable workers by adding them in the right group. Once this is done, the algorithm will be available on the right types of entities. For example, if you add a stemmer, it will be callable on words or strings representing words. If you add a tokenizer, it will be callable on any phrase/sentence or a string representing one.

***Stemmer Example***

Here is a dummy stemmer that removes the last letter of a word:

```ruby
Treat::Inflectors::Stem.add(:dummy) do |word, options={}| 
  word.to_s[0..-2]
end

'dummy'.stem(:dummy)     # => dumm 
```

***Tokenizer Example***

Here is a tokenizer that naively splits on space characters:
    
```ruby
Treat::Processors::Tokenizers.add(:dummy) do |sentence, options={}| 
  sentence.to_s.split(' ').each do |token|
    sentence << Treat::Entities::Token.from_string(token)
  end
end

s = Sentence 'A sentence to tokenize.'
s.tokenize(:dummy)
```