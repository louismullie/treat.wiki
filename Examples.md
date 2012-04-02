##Creating entities

```ruby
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
	s.do(:stem => :porter_c, :category => :default)
        # This is valid.
	s.do(:stem, :tag, :category => :from_tag)
```

To keep the default annotator which would have been used using the shorter syntax, we supply the :default annotator.

**Passing information to workers**

Each worker may take in a hash containing options to be passed to it. In that case, the name of the worker and the hash of options to use are grouped in an array:

```ruby
    Treat.sweeten!
    s = Sentence 'Happiness is not an ideal of reason, but of imagination.'
    s.do(
      :tag => :stanford, 
      :category => :default,
      :stem => :porter_c,
      :visualize => [
           :dot, {:file => 'test-chaining-with-opts.dot'}
      ],
      :serialize => [
           :xml, {:file => 'test-xml.xml'}
      ]
    )
```

You can see a sample XML output [here](https://gist.github.com/1748343).

Next section: [Parsing Texts](https://github.com/louismullie/treat/wiki/Parsing-Texts) >>