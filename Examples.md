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

##Performing Tasks on Entities

```ruby
	s = Sentence 'Happiness is not an ideal of reason, but of imagination.'
	s.tokenize
	s.visualize :dot => :file => 'test-tasks.dot'
```

![Visualization of test.dot using GraphViz](http://www.louismullie.com/sentence-tokenized.svg)
[SVG file](http://www.louismullie.com/sentence-tokenized.svg)

##Specifying Workers for Individual Tasks

A "task" can be performed on an entity by any of several "workers", which encapsulate knowledge about how to perform that task. You can specify the worker you want to use for any given task as such:

```ruby
	s = Sentence 'Happiness is not an ideal of reason, but of imagination.'
        # When performing a task directly on an entity
        s.tokenize :perl
        # When chaining tasks recursively on an entity's children
	s.do :stem => :porter_c, :tag => :stanford, :category => :default
	s.visualize :dot, :file => 'test-alternative-chaining.dot'
```

##Passing Configuration Options to Workers

Each worker may take in options to be passed to it. In that case, the name of the worker and the hash of options to use are grouped in an array:

```ruby

	s = Sentence 'Happiness is not an ideal of reason, but of imagination.'
        # When performing a task directly on an entity
        s.tokenize :perl
        # When chaining tasks recursively on an entity's children
	s.do :stem => :porter_c, :tag => :stanford, :category => :default
	s.visualize :dot, :file => 'test-alternative-chaining.dot'
```

```ruby
    Treat.sweeten!
    s = Sentence 'Happiness is not an ideal of reason, but of imagination.'
    s.do(
      :tokenize, :tag, :category,
      :stem => :porter_c,
      :visualize => [:dot, {:file => 'test-chaining-with-opts.dot'}],
      :serialize => [:xml, {:file => 'test-xml.xml'}]
    )
```

##Serializing and Visualizing Entities

```ruby 
        s = Sentence 'Happiness is not an ideal of reason, but of imagination.'
        s.do :tag, :stem, :category

	# Return the string value of the sentence.
	puts s.to_s
	
	# Return a shortened version of the sentence.
	puts s.short_value
	
	# Return a debug description of the sentence.
	puts s.inspect
	
	# Print out an ASCII tree of the sentence.
	s.print_tree
	
	# Create a DOT graph (visualize with Graphviz)
	s.visualize :dot, :file => 'test-tokenizing.dot' 
	
	# Serialize the sentence to a file.
	s.serialize :yaml, :file => 'test-yaml.yaml'
	
	# Reopen the file
	s2 = Sentence 'test-yaml.yaml'
	puts s.id == s2.id # => true
```