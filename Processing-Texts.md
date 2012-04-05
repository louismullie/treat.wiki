##Chunkers

Chunkers split a document into its logical zones (sections, titles and paragraphs).

```ruby
d = Document 'doc.html'
d.chunk
```

##Segmenters

Segmenters split a zone of text into sentences.

```ruby
```

##Tokenizers

Tokenizers split sentences and phrases into tokens.

```ruby
```

##Parsers

Parsers parse a sentence or phrase into its syntactical tree.

```ruby
s = Section  "A walk in the park\n"+
'Obama and Sarkozy met this friday to investigate ' +
'the possibility of a new rescue plan. The French ' +
'president Sarkozy is to meet Merkel next Tuesday.'
s.parse
```


![Output of the Stanford Parser](http://www.louismullie.com/sentence-parsed-categorized.svg)

[Output of the Stanford Parser](http://www.louismullie.com/sentence-parsed.svg)

See example output for Enju [here](http://www.louismullie.com/sentence-parsed-categorized-enju.svg).