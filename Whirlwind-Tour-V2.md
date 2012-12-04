## Warning: V2 is not released yet.

**DSL for textual entities**

Treat is built around a tree structure that represents a wide variety of structural elements found within a text, from text collections, to documents, paragraphs and words. The Treat DSL (which can be included by calling `include Treat::Core::DSL`) allows you to easily build these textual entities from the data you have. For example, the following will load each file found in the folder into a collection object:

```ruby
c = collection './folder'
```

Documents can be created from [various formats](https://github.com/louismullie/treat/tree/master/lib/treat/workers/formatters/readers). The .txt format is supported natively, but HTML, DOC, PDF are also supported with the proper [binaries] (https://github.com/louismullie/treat/wiki/Installation).

```ruby
d = document 'text.txt'
d = document 'page.html'
d = document 'essay.doc'
d = document 'paper.pdf'
```

You can even directly load in images with [Google Ocropus](http://code.google.com/p/ocropus/) installed:

```ruby
d = document 'image.jpg'
```

> Use `port install ocropus poppler antiword graphviz` to install all binaries that Treat supports.

If you input a URL, a local copy of the file found at that location will be downloaded automatically:

```ruby
d = document 'http://www.website.com/page.html'
```

> The format is always determined based on file extension.

Finally, you can just create entities from pure Ruby strings. You can create any type of entity from strings, except for documents and collection. For example:

```ruby
sent = sentence 'Those who dream by day know the most.'
phra = phrase 'who dream by day'
word = word 'who'
```

You can also compose entities in trees any way you like:

```ruby
phra = phrase 'Obama', 'Sarkozy', 'Meeting'

para  = paragraph 'Obama and Sarkozy met on January 1st to'
'investigate the possibility of a new rescue plan. Nicolas ' +
'Sarkozy is to meet Merkel next Tuesday in Berlin.'

sect = section title(phra), para
```

**A simple example: Tokenization**

You can tokenize a sentence as follows:

```ruby
s = sentence 'Those who dream by day know most.'
s.tokenize
s.print_tree
```

To apply a function recursively on a tree, use `apply`. For example, to tag all tokens in our tokenized sentence:

```ruby
s.apply :tag
```

Any "task" (such as part-of-speech tagging) that can be "applied" is an abstraction for several different workers that can offer to perform that task. In this case, several workers are available:

```ruby
s.apply :tag => :stanford # or
s.apply :tag => :brill    # or
s.apply :tag => :lingua
```

If language detection is turned on, the worker to perform the task is determined also on the basis of the tags available for the particular language.

```ruby
Treat.core.language.detect = true

sent = "Une phrase en Français pour entourlouper les Anglais."
sent.apply(:tokenize, :tag).print_tree

sent = sentence "Wegen ihres Jahrestages bereiten wir unseren " +
       "Eltern eine Exkursion nach München vor."

sent.apply(:parse).print_tree
```

**Iterating Entities**

In this example, we'll show how we can iterate the subtree of any entity either a) by entity type or b) by POS category.

```ruby
# Iterate all the words.
s.each_word do |word|
  puts word.tag
  puts word.stem
end

# Tag all words with category.
s.apply :category

# May be called for any POS.
s.each_noun do |noun|
  puts word.hyponyms
  puts word.hypernyms
end

```

**Text structuring, sentence segmentation and syntactic parsing**

Here we'll create a section of text, split out the title and paragraph, segment the sentences and parse the syntactic structure using the Stanford parser.

```ruby
section = section "Obama-Sarkozy Meeting\n" +
"Obama and Sarkozy met on January 1st to investigate " +
"the possibility of a new rescue plan. President " +
"Sarkozy is to meet Merkel next Tuesday in Berlin."

# Chunk: split the titles and paragraphs.
# Segment: perform sentence segmentation.
# Parse: parse the syntax of each sentence.
section.apply :chunk, :segment, :parse

# View the tree structure.
section.print_tree
```

Once this is done it's easy to get quick information about the text:

```ruby
# Get some basic info on the text.
puts section.title
puts section.sentence_count
puts section.word_count

section.apply :category
puts section.noun_count
puts section.frequency_of 'president'

section.each_phrase_with_tag('NP') do |phrase|
  puts phrase.to_s
end
```