###Creating Entities From Strings

```ruby
# Create a word
wor = Word 'run'
	
# Create a phrase
phr = Phrase 'am running'

# Create a sentence
sen = Sentence 'Welcome to Treat!'

# Create a section, add title and paragraph
sec = Section ""
tit = Title "A small text"
par = Paragraph "A factitious paragraph."
sec << tit
sec << pa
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

# Folder is recursively searched for files with any of the formats above		
c = Collection 'existing_folder'

# Folder is created and collection is opened.
# Documents added to the collection are copied to folder.
c = Collection 'new_folder'

```