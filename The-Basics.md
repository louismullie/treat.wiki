### Overview

* [Introduction](https://github.com/louismullie/treat/wiki/Using-Treat)
* The Basics
* [Parsing Texts](https://github.com/louismullie/treat/wiki/Parsing-Texts)
* [Information Extraction](https://github.com/louismullie/treat/wiki/Information-Extraction)
* [Information Retrieval](https://github.com/louismullie/treat/wiki/Information-Retrieval)
* [Working With Other Languages](https://github.com/louismullie/treat/wiki/Working-With-Other-Languages)
* [Extending Treat](https://github.com/louismullie/treat/wiki/Extending-Treat)

**Operations available directly on strings and numbers**

***Language detection***

```ruby
    Treat.detect_language = true

    a = 'I want to know God\'s thoughts; the rest are details. - Albert Einstein'
    b = 'El mundo de hoy no tiene sentido, así que ¿por qué debería pintar cuadros que lo tuvieran? - Pablo Picasso'
    c = 'Un bon Allemand ne peut souffrir les Français, mais il boit volontiers les vins de France. - Goethe'
    d = 'Wir haben die Kunst, damit wir nicht an der Wahrheit zugrunde gehen. - Friedrich Nietzsche'

    puts a.language    # => :eng
    puts b.language    # => :spa
    puts c.language    # => :fre
    puts d.language    # => :ger
```

***Basic lexical information***

```ruby
	puts 'run'.tag					# => "VB"
	puts 'run'.category				# => :verb
	puts 'inflection'.tag			# => "NN"
	puts 'inflection'.category		# => :noun
```

***More advanced lexical information***

```ruby
	puts 'ripe'.synonyms.inspect	
		# => ["mature", "ripe(p)", "good", "right", "advanced"]
	puts 'ripe'.antonyms.inspect
		# => ["green", "unripe", "unripened", "immature"]
	puts 'coffee'.hypernyms.inspect
		# => ["beverage", "drink",  [...], "drinkable", "potable"]
	puts 'juice'.hyponyms.inspect
		# => ["lemon_juice", "lime_juice", [...], "digestive_fluid"]
```

***Stemming***

```ruby
	puts 'running'.stem					# => "run"
	puts 'inflection'.stem				# => "inflect"
```

***Verb inflection***

```ruby
	puts 'running'.infinitive			# => "run"
	puts 'run'.present_participle		# => "running"
	puts 'runs'.plural_verb				# => "run"
```

***Word declension***

```ruby
	puts 'inflection'.plural			# => "inflections"
	puts 'inflections'.singular			# => "inflection"
```
	
***Number inflection***

```ruby
	puts 20.ordinal_words				# => "twentieth"
	puts 20.cardinal_words				# => "twenty"
```

**Creating entities**

```ruby
	# Enable DSL
	Treat.sweeten!

	# Create a word
	w = Word 'run'
	
	# Create a sentence
	s = Sentence 'Welcome to Treat!'

	# Create a sentence
	s = Section "A small text\nHello world!"
		
	# Format X can be txt|doc|html|htm|yaml|yml|abw|odt|pdf|jpg|gif|png
        # With necessary libraries installed.		
	d = Document 'text.X'	
	
	# Folder is recursively searched for files with any of the formats above		
	c = Collection 'folder'
```

**Creating a sentence, tokenizing it and outputting it in different ways, and serializing it**

```ruby
	Treat.sweeten!
	
	s = Sentence 'Happiness is not an ideal of reason, but of imagination.'
	s.tokenize
	
	# Print out an ASCII tree of the sentence.
	s.print_tree
	
	# Return the string value of the sentence.
	puts s.to_s
	
	# Return a debug description of the sentence.
	puts s.inspect
	
	# Return a shortened version of the Sentence with [...]
	puts s.short_value
	
	# Create a DOT graph (visualize with Graphviz)
	s.visualize(:dot, :file => 'test-tokenizing.dot')
	
	# Serialize
	s.serialize(:yaml, :file => 'test-yaml.yaml')
	
	# Reopen the file
	s2 = Sentence 'test-yaml.yaml'
	puts s.id == s2.id # => true
```

What it looks like:

![Visualization of test.dot using GraphViz](http://www.louismullie.com/sentence-tokenized.svg)
[SVG file](http://www.louismullie.com/sentence-tokenized.svg)

**Chaining tasks**

```ruby
    Treat.sweeten!
    s = Sentence 'Happiness is not an ideal of reason, but of imagination.'
    s.do(:tag, :stem, :category)
    s.visualize(:dot, :file => 'test-chaining.dot')
```

![Visualization of test.dot using GraphViz](http://www.louismullie.com/sentence-tokenized-stemmed-tagged-categorized.svg)
[SVG file](http://www.louismullie.com/sentence-tokenized-stemmed-tagged-categorized.svg)

**Specifying workers**

A "task" can be performed on an entity by any of several "workers", which encapsulate knowledge about how to perform that task. You can specify the worker you want to use to "do" a certain task by using the following syntax:

```ruby
	Treat.sweeten!
	s = Sentence 'Happiness is not an ideal of reason, but of imagination.'
	s.do(:tokenize, :stem => :porter_c, :tag => :stanford, :category => :default)
	s.visualize(:dot, :file => 'test-alternative-chaining.dot')
```

Here, we switch from the default Ruby simplified Porter tagger to a faster, more precise Porter tagger written in C. We also switch from a default Brill tagger (C extension) to the Stanford tagger (written in Java). 
	
Note that if you mix both syntaxes, you must put all the variables without the association operator at the beginning:

```ruby
	# This is not valid.
	s.do(:stem => :porter_c, :category)
	# This is valid.
	s.do(:stem, :category => :from_tag)
```

To keep the default annotator which would have been used using the shorter syntax, we supply the :default annotator.

**Passing information to workers**

Each worker may take in a hash containing options to be passed to it. In that case, the name of the worker and the hash of options to use are grouped in an array:

```ruby
    Treat.sweeten!
    s = Sentence 'Happiness is not an ideal of reason, but of imagination.'
    s.do(
      :tag => [
            :stanford, {
            :silence => true, 
            :log_to_file => 'log.txt'
        }], 
      :category => :default,
      :stem => :porter_c
    )
    s.visualize(:dot, :file => 'test-chaining-with-opts.dot')
    s.serialize(:xml, :file => 'test-xml.xml')
```

You can see a sample XML output [here](https://gist.github.com/1748343).

Next section: [Parsing Texts](https://github.com/louismullie/treat/wiki/Parsing-Texts) >>