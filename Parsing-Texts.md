**Overview**

* [Introduction](https://github.com/louismullie/treat/wiki/Using-Treat)
* [The Basics](https://github.com/louismullie/treat/wiki/The-Basics)
* Parsing Texts
* [Information Extraction](https://github.com/louismullie/treat/wiki/Information-Extraction)
* [Information Retrieval](https://github.com/louismullie/treat/wiki/Information-Retrieval)
* [Working With Other Languages](https://github.com/louismullie/treat/wiki/Working-With-Other-Languages)
* [Extending Treat](https://github.com/louismullie/treat/wiki/Extending-Treat)

**Parsers**

Treat currently supports two parser systems: the Stanford Parser, and the Enju Parser.

- The Stanford Parser toolkit has PCFG (Probabilized Context-Free Grammar) and lexicalized dependency parsers for several languages. It performs relatively shallow parsing of sentences.
- The Enju parser does deep parsing of English and is based on HPSG (Head-driven Phrase Structure Grammar) theory. 

See the [install procedures](https://github.com/louismullie/treat/wiki/Installing-Treat) for how to install the required dependencies for both parsers.

> Notes: Loading the Enju or Stanford Parser may take up to 15-20 seconds. Both parsers perform their own tokenization and will leave untouched any sentence that has already been tokenized. Currently, the Stanford Parser bindings do not retrieve grammatical relations (only the tree structure and tags). This is expected to change soon. Grammatical relations for English are available with Enju.

**Using the Stanford Parser**

The Stanford Parser is the default parser for all languages and does not need to be requested explicitly:

```ruby
    Treat.sweeten!
    s = Section  "A walk in the park\n"+
                 'Obama and Sarkozy met this friday to investigate the possibility of a new rescue plan. ' +
                 'The French president Sarkozy is to meet Merkel next Tuesday.'
             
    s.do(:chunk, :segment, :parse)
    s.visualize(:dot, :file => 'test-stanford-parser.dot')
```

Here's how to colorize the graph, like in the output example below, with nouns in blue and verbs in red:

```ruby
    s.visualize(
      :dot,
      :file => 'test-stanford-parser.dot',
      :colors => {
        :blue => lambda do |entity|
          entity.type == :word and 
          entity.category == :noun
        end,
        :red => lambda do |entity|
          entity.type == :word and
          entity.category == :verb
        end
      }
    )
```

This also introduces two new commands: `chunk` and `segment`. The first command separates a text into titles and paragraphs. The second command separates a text into sentences. 


**Example Output of the Stanford Parser**

![Output of the Stanford Parser](http://www.louismullie.com/sentence-parsed-categorized.svg)

[SVG file](http://www.louismullie.com/sentence-parsed.svg)

**Using the Enju Parser**

```ruby
    Treat.sweeten!
    s = Section  "A walk in the park\n"+
                 'Obama and Sarkozy met this friday to investigate the possibility of a new rescue plan. ' +
                 'The French president Sarkozy is to meet Merkel next Tuesday.'
             

    s.chunk.segment.parse(:enju)
    s.visualize(:dot, file => 'test-enju-parser.dot')
```

**Example Output of the Enju Parser**

See example output for Enju [here](http://www.louismullie.com/sentence-parsed-categorized-enju.svg).

Next section: [Information Extraction](https://github.com/louismullie/treat/wiki/Information-Extraction) >>