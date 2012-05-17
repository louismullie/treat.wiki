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