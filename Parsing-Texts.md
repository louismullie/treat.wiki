**Introduction**

Treat supports two parsers for the parsing of texts: the Stanford Parser, and the Enju Parser.

- The Stanford Parser toolkit has PCFG (Probabilized Context-Free Grammar) and lexicalized dependency parsers for several languages.
- The Enju parser does deep parsing of English and is based on HPSG (Head-driven Phrase Structure Grammar) theory. 

See the [install procedures](https://github.com/louismullie/treat/wiki/Installing-Treat) for how to install the required dependencies for both parsers.

> Note: Loading the Enju or Stanford parser may take up to 15-20 seconds.
> Note: Both parsers perform their own tokenization and will leave untouched any sentence that has already been tokenized.
_Warning_
> Note: Currently, the Stanford Parser bindings do not retrieve grammatical relations (only the tree structure and tags). This is expected to change soon.

**Using the Stanford Parser**


[Output of the Stanford Parser