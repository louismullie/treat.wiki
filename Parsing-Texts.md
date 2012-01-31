**Introduction**

Treat supports two parsers for the parsing of texts: the Stanford Parser, and the Enju Parser.

- The Stanford Parser toolkit has PCFG (Probabilized Context-Free Grammar) and lexicalized dependency parsers for several languages.
- The Enju parser does deep parsing of English and is based on HPSG (Head-driven Phrase Structure Grammar) theory. 

See the [install procedures](https://github.com/louismullie/treat/wiki/Installing-Treat) for how to install the required dependencies for both parsers.

> Notes: Loading the Enju or Stanford parser may take up to 15-20 seconds. Both parsers perform their own tokenization and will leave untouched any sentence that has already been tokenized. Currently, the Stanford Parser bindings do not retrieve grammatical relations (only the tree structure and tags). This is expected to change soon.

**Using the Stanford Parser**

    Treat.sweeten!
    s = Section  "A walk in the park\n"+
                 'Obama and Sarkozy met this friday to investigate the possibility of a new rescue plan. ' +
                 'The French president Sarkozy is to meet Merkel next Tuesday.'
             
    s.chunk.segment.parse   # Stanford is default
    s.visualize(:dot, :file => 'test-stanford-parser.dot')

![Output of the Stanford Parser](http://www.louismullie.com/sentence-parsed-categorized.svg)

[SVG file](http://www.louismullie.com/sentence-parsed.svg)

**Using the Enju Parser**

    Treat.sweeten!
    s = Section  "A walk in the park\n"+
                 'Obama and Sarkozy met this friday to investigate the possibility of a new rescue plan. ' +
                 'The French president Sarkozy is to meet Merkel next Tuesday.'
             
    s.chunk.segment.parse(:enju)
    s.visualize(:dot, :file => 'test-enju-parser.dot')

![Output of the Enju Parser](http://www.louismullie.com/sentence-parsed-categorized-enju.svg)

[SVG file](http://www.louismullie.com/sentence-parsed-enju.svg)
