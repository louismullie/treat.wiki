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

##Individual Tasks
***Performing Individual Tasks***

```ruby
	s = Sentence 'Happiness is not an ideal of reason, but of imagination.'
	s.tokenize
```

![Visualization of test.dot using GraphViz](http://www.louismullie.com/sentence-tokenized.svg)
[SVG file](http://www.louismullie.com/sentence-tokenized.svg)

***Specifying Workers for Individual Tasks***

A "task" can be performed on an entity by any of several "workers", which encapsulate knowledge about how to perform that task. You can specify the worker you want to use for any given task as such:

```ruby
	s = Sentence 'Happiness is not an ideal of reason, but of imagination.'
        s.tokenize :perl
```

##Recursive Tasks

***Performing recursive tasks***

        s = Sentence 'Happiness is not an ideal of reason, but of imagination.'
        # Will tokenize the sentence, then find each word in that sentence, and
        # annotate them with their stem, tag and lexical category.
	s.do :tokenize, :stem, :tag, :category

***Specifying workers for recursive tasks***

        s = Sentence 'Happiness is not an ideal of reason, but of imagination.'
        # Will find each word in the sentence and stem, tag and categorize it.
	s.do :stem => :porter_c, :tag => :stanford, :category => :default

***Passing configuration for recursive tasks***

```ruby
    Treat.sweeten!
    s = Sentence 'Happiness is not an ideal of reason, but of imagination.'
    s.do(
      :tokenize, :tag, :category, :stem,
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