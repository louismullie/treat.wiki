##Creating Entities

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

## Performing Tasks on Entities

```ruby
	s = Sentence 'Happiness is not an ideal of reason, but of imagination.'
	s.tokenize
        s.visualize :dot, :file => 'test-chaining.dot'
```	

![Visualization of test.dot using GraphViz](http://www.louismullie.com/sentence-tokenized.svg)
[SVG file](http://www.louismullie.com/sentence-tokenized.svg)

##Recursively Performing Tasks on Entities

```ruby
    Treat.sweeten!
    s = Sentence 'Happiness is not an ideal of reason, but of imagination.'
    s.do :tag, :stem, :category
    s.visualize :dot, :file => 'test-chaining.dot'
```

![Visualization of test.dot using GraphViz](http://www.louismullie.com/sentence-tokenized-stemmed-tagged-categorized.svg)
[SVG file](http://www.louismullie.com/sentence-tokenized-stemmed-tagged-categorized.svg)

##Specifying Workers for Individual Tasks

A "task" can be performed on an entity by any of several "workers", which encapsulate knowledge about how to perform that task. You can specify the worker you want to use to "do" a certain task by using the following syntax:

```ruby
	Treat.sweeten!
	s = Sentence 'Happiness is not an ideal of reason, but of imagination.'
	s.do :tokenize, :stem => :porter_c, :tag => :stanford, :category => :default
	s.visualize :dot, :file => 'test-alternative-chaining.dot'
```

##Passing Configuration Options to Workers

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

##Serializing and Visualizing Entities

```ruby 
        s = Sentence 'Happiness is not an ideal of reason, but of imagination.'
        s.do :tag, :stem, :category
	# Print out an ASCII tree of the sentence.
	s.print_tree
	
	# Return the string value of the sentence.
	puts s.to_s
	
	# Return a debug description of the sentence.
	puts s.inspect
	
	# Return a shortened version of the Sentence with [...]
	puts s.short_value
	
	# Create a DOT graph (visualize with Graphviz)
	s.visualize :dot, :file => 'test-tokenizing.dot' 
	
	# Serialize
	s.serialize :yaml, :file => 'test-yaml.yaml'
	
	# Reopen the file
	s2 = Sentence 'test-yaml.yaml'
	puts s.id == s2.id # => true
```

You can see a sample XML output [here](https://gist.github.com/1748343).

Next section: [Parsing Texts](https://github.com/louismullie/treat/wiki/Parsing-Texts) >>