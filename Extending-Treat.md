**Overview**

* [Introduction](https://github.com/louismullie/treat/wiki/Using-Treat)
* [The Basics](https://github.com/louismullie/treat/wiki/The-Basics)
* [Parsing Texts](https://github.com/louismullie/treat/wiki/Parsing-Texts)
* [Information Extraction](https://github.com/louismullie/treat/wiki/Information-Extraction)
* [Information Retrieval](https://github.com/louismullie/treat/wiki/Information-Retrieval)
* [Working With Other Languages](https://github.com/louismullie/treat/wiki/Working-With-Other-Languages)
* Extending Treat

**How to Extend Treat Dynamically**

Extending Treat within your program is extremely simple. You can dynamically define your own workers by adding them in the right group. Once this is done, the algorithm will be available on the right types of entities. Here is a dummy stemmer that removes the last letter of a word:

```ruby
    Treat::Inflectors::Stem.add(:dummy) do |word, options={}| 
      word.to_s[0..-2]
    end

    puts 'dummy'.stem(:dummy) # => dumm 
```

Here is a tokenizer that naively splits on space characters:
    
```ruby
    Treat::Processors::Tokenizers.add(:dummy) do |sentence, options={}| 
      sentence.to_s.split(' ').each do |token|
        sentence << Treat::Entities::Token.from_string(token)
      end
    end

    s = Sentence 'A sentence to tokenize.'
    s.tokenize(:dummy).print_tree
```