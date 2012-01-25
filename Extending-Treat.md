You can dynamically define your own algorithm-performing classes by adding them in the right group. Once this is done, the algorithm will be available on the right classes. Here is a dummy stemmer that removes the last letter of a word.

`Treat::Inflectors::Stemmers.add(:dummy) { |word, options={}| word[0..-2] }`

You can now use:

`'dummy'.stem(:dummy) # => dumm`
