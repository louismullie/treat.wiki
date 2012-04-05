Extending Treat within your program is extremely simple. You can dynamically define your own pluggable workers by adding them in the right group. Once this is done, the algorithm will be available on the right types of entities. For example, if you add a stemmer, it will be callable on words or strings representing words. If you add a tokenizer, it will be callable on any phrase/sentence or a string representing one.

***Stemmer Example***

Here is a dummy stemmer that removes the last letter of a word:

```ruby
Treat::Inflectors::Stem.add(:dummy) do |word, options={}| 
  word.to_s[0..-2]
end

puts 'dummy'.stem(:dummy) # => dumm 
```

***Tokenizer Example***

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