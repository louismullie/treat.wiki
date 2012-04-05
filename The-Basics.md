##Creating Entities From Strings

```ruby
	# Create a word
	w = Word 'run'
	
	# Create a sentence
	s = Sentence 'Welcome to Treat!'

	# Create a sentence
	s = Section "A small text\nHello world!"

```
##Creating Documents From Files and URLs

```ruby	

	# Format X can be .txt, .doc, .htm(l), .abw, .odt,
        # .pdf with poppler-utils installed
        # .doc with antiword installed
        # .jpg, .gif or .png with ocropus installed	
	d = Document 'text.X'	

        # Format will assumed to be HTML if no file extension.
        d = Document 'http://www.example.com/XX/XX'

```

##Creating Collections from Folders

```ruby	

	# Folder is recursively searched for files with any of the formats above		
	c = Collection 'existing_folder'

        # Folder is created and collection is opened.
        # Documents added to the collection are copied to folder.
        c = Collection 'new_folder'

```

##Individual Tasks

***Performing individual tasks***

```ruby
	s = Sentence 'Happiness is not an ideal of reason, but of imagination.'
	s.tokenize
```

![Visualization of test.dot using GraphViz](http://www.louismullie.com/sentence-tokenized.svg)
[SVG file](http://www.louismullie.com/sentence-tokenized.svg)

***Specifying workers for individual tasks***

```ruby
	s = Sentence 'Happiness is not an ideal of reason, but of imagination.'
	s.tokenize :stanford
```

##Recursive Tasks

***Performing recursive tasks***

```ruby
	s = Sentence 'Happiness is not an ideal of reason, but of imagination.'
	# Will tokenize the sentence, then find each word in that sentence, and
	# annotate them with their stem, tag and lexical category.
	s.do :tokenize, :stem, :tag, :category
```

***Specifying workers for recursive tasks***

```ruby
	s = Sentence 'Happiness is not an ideal of reason, but of imagination.'
	# Will find each word in the sentence and stem, tag and categorize it.
	s.do :stem => :porter_c, :tag => :stanford, :category => :default
```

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
	s.do :tokenize, :tag, :stem, :category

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

Next section: [Processing Texts](https://github.com/louismullie/treat/wiki/Processing-Texts) >>