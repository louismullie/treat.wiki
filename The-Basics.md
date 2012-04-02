### Overview

* [Introduction](https://github.com/louismullie/treat/wiki/Using-Treat)
* The Basics
* [Parsing Texts](https://github.com/louismullie/treat/wiki/Parsing-Texts)
* [Information Extraction](https://github.com/louismullie/treat/wiki/Information-Extraction)
* [Information Retrieval](https://github.com/louismullie/treat/wiki/Information-Retrieval)
* [Working With Other Languages](https://github.com/louismullie/treat/wiki/Working-With-Other-Languages)
* [Extending Treat](https://github.com/louismullie/treat/wiki/Extending-Treat)

##Lexical Information

***Lexical Category and Tag***

```ruby
	puts 'run'.tag				          # => "VB"
	puts 'run'.category			          # => :verb
	puts 'inflection'.tag			          # => "NN"
	puts 'inflection'.category		          # => :noun
```

***Synonyms, Antonyms, Hypernyms and Hyponyms***

```ruby
	puts 'ripe'.synonyms.inspect	
		# => ["mature", "ripe(p)", "good", "right", "advanced"]
	puts 'ripe'.antonyms.inspect
		# => ["green", "unripe", "unripened", "immature"]
	puts 'coffee'.hypernyms.inspect
		# => ["beverage", "drink",  [...], "drinkable", "potable"]
	puts 'juice'.hyponyms.inspect
		# => ["lemon_juice", "lime_juice", [...], "digestive_fluid"]
```

##Inflection

***Stemming***

```ruby
	puts 'running'.stem				# => "run"
	puts 'inflection'.stem				# => "inflect"
```

***Word declension***

```ruby
	puts 'inflection'.plural			# => "inflections"
	puts 'inflections'.singular			# => "inflection"
```

***Verb inflection***

```ruby
	puts 'running'.infinitive			# => "run"
	puts 'run'.present_participle			# => "running"
	puts 'runs'.plural_verb				# => "run"
```
	
***Number inflection***

```ruby
	puts 20.ordinal				        # => "twentieth"
	puts 20.cardinal   				# => "twenty"
```

Next section: [Parsing Texts](https://github.com/louismullie/treat/wiki/Parsing-Texts) >>