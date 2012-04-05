##Words

###Lexical Information

***Lexical Category and Tag***

```ruby
'run'.tag			# => "VB"
'run'.category			# => :verb
'inflection'.tag		# => "NN"
'inflection'.category		# => :noun
```

***Synonyms, Antonyms, Hypernyms and Hyponyms***

```ruby
'ripe'.synonyms
	# => ["mature", "ripe(p)", "good", "right", "advanced"]
'ripe'.antonyms
	# => ["green", "unripe", "unripened", "immature"]
'coffee'.hypernyms
	# => ["beverage", "drink",  [...], "drinkable", "potable"]
'juice'.hyponyms
	# => ["lemon_juice", "lime_juice", [...], "digestive_fluid"]
```

###Inflection

***Stemming***

```ruby
'running'.stem			# => "run"
'inflection'.stem		# => "inflect"
```

***Word declension***

```ruby
'inflection'.plural		# => "inflections"
'inflections'.singular		# => "inflection"
```

***Verb inflection***

```ruby
'running'.infinitive		# => "run"
'run'.present_participle	# => "running"
'runs'.plural_verb		# => "run"
```
	
***Number inflection***

```ruby
20.ordinal			# => "twentieth"
20.cardinal			# => "twenty"
```

## Phrases and Sentences

## Documents


```ruby
20.ordinal			# => "twentieth"
20.cardinal			# => "twenty"
```

