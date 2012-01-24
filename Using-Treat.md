## Getting started

### Including Treat

`require 'treat'`

### Configuring language options

Treat handles languages based on a few user-set options. If you are only working on English texts, you can skip right to section 3. Otherwise, you may want to set the following options (shown are default values):

* `Treat.default_language = :eng`, a three-letter (ISO-639-2) symbol representing the language to default to when detect_language is set to false. 
* `Treat.detect_language = false`, a boolean value indicating whether Treat should try to detect the language of newly input text.
* `Treat.language_detection_level = :sentence`,  a symbol representing the finest level at which language detection should be performed.

### Configuring the path to the Stanford JAR files

The variable Treat.bin holds the path in which the toolkit will look to find the stanford JAR files (see [installation procedure](https://github.com/louismullie/treat/wiki/Installing-Treat) for more details). The default value is the path of the /bin/ folder in the gem's directory. If you are not using the Stanford files, you do not need to worry about this.

### Configuring syntactic sugar

To provide the cleanest syntax possible, Treat provides a "DSL" for the reading of texts and the creation of entities. This syntax makes entities defined by Treat available under the global namespace. 

* Turn on syntactic sugar: `Treat.edulcorate`
* Turn off syntactic sugar (default): `Treat.unedulcorate`


> Note: Turning on syntactic sugar allows you to use the following syntax:
> `word = Word 'grizzly'`
> Instead of:
> `word = Treat::Entities::Word 'grizzly'`.
> In the rest of this document, we are assuming you have turned syntactic sugar on. If you choose not to, simply prefix the name of entities by `Treat::Entities::`, as above.

## Jumping Right In


3.5 Operations on Entities
3.5.1 Basic Features of Entities
The identifier and text value of an entity can be accessed using the #id and #value methods, respectively. The features of the entity can be accessed directly by calling the name of the feature on the entity. 
entity = ‘a phrase’  
puts entity.tag 		# This is now stored in @features.
puts entity.tag 		
# Is now equivalent to:
puts entity.features[:tag]

Table 1. Salient Methods Defined by All Entities

Method
	 Description
id
	 Return an integer ID of the entity.
value
	 Return the text value of the entity.
children	Return the children of the entity as an array.

features
	A hash of features and values, which can be accessed directly as method calls on the entity.

edges	A hash of edges keyed by target entity ID.

find(:id)	Attempt to find the entity with the given ID in the children of this entity.

each	Yield each child in the entity.

each_entity(:type1, :type2, …)	Yield each descendent of the entity that has one of the supplied types.

to_s, to_string	Return the plain text contained within this entity and its descendants.


3.5.2 Iteration of Entities and Navigation in the Tree Structure
The children of any entity can be retrieved by using the #children method. This array can be iterated by calling the #each method. Any descendant of an entity can be retrieved by id using the #find method. The tree may also be traversed vertically by ID as such:
text[paragraph_id][sentence_id][token_id][…]
Using the format above, no level in the tree may be “skipped”: an id has to be specified at each level. Finally, “magic methods” are defined for each entity type. For example, the method each_<entity> is defined for a text, a zone, or a token as each_zone, each_text, and each_token, respectively. These allow easy iteration of trees across many levels.

Table 2. Magic Methods For Entity Types

Example of Magic Method
	 Description
text.each_zone
	 Iterate over each entity of type zone.
sentence.words
	 Return an array of words in the entity.
sentence.word	Return the first word in the entity. Raises a warning if there is more than one word in the entity.

text.sentence_count
	 Return the number of sentences in the entity.
paragraph.words_with_cat(‘NP)	 words_with_*(value) returns the words with the feature specified by * set to value.

title.word_with_cat(‘V’)	 word_with_*(value) returns the first word with the feature specified by * set to value. Raises a warning if there is more than one such word.


There are also magic methods to retrieve different kinds (basic POS categories) of words:
Table 3. Magic Methods For Word Categories

Example of Magic Method
	 Description
sentence.each_noun
	 Iterate over each entity of category noun.
sentence.verbs
	 Return an array of verbs in the entity.
sentence.preposition	Return the first preposition in the entity. Raises a warning if there is more than one preposition in the entity.

…	See table 2.

