##Chunkers

Chunkers split a document into its logical zones (sections, titles and paragraphs).

```ruby
d = Document 'doc.html'
d.chunk
```

##Segmenters

Segmenters split a zone of text into sentences.

```ruby
p = Paragraph 'A walk in the park. A trip on a boat.'
p.segment
```

##Tokenizers

Tokenizers split sentences and phrases into tokens.

```ruby
s = 'An uninteresting sentence that is not one.'
s.tokenize
```

##Parsers

Parsers parse a sentence or phrase into its syntactical tree.

```ruby
s = 'The prospect of an Asian arms race is genuinely frightening.'
s.parse
```

##Chaining Processors

```ruby

sect = Section  "A walk in the park\n"+
'Obama and Sarkozy met this friday to investigate ' +
'the possibility of a new rescue plan. The French ' +
'president Sarkozy is to meet Merkel next Tuesday.'

sect.do(:chunk, :segment, :tokenize, :parse)

```

![Output of the Stanford Parser](http://www.louismullie.com/sentence-parsed-categorized.svg)

[Output of the Stanford Parser](http://www.louismullie.com/sentence-parsed.svg)

See example output for Enju [here](http://www.louismullie.com/sentence-parsed-categorized-enju.svg).