## Treat's basic structure

Treat is composed of:

* A tree model to represent textual and linguistic entities, from a single word to a collection of texts. These are the classes in the Treat::Entities module. All entities extend the Treat::Tree::Node class, an “abstract” tree node structure.
    - A **Collection** represents a folder with different textual documents.
    - A **Document** represents a file with a textual content.
    - A **Section** represents a logical subdivision of a document.
    - A **Zone** can be a Title, a Paragraph or a List and represents an intra-section division of content.
    - A **Sentence** represents just that.
    - A **Constituent** can be a Phrase or a Clause and represents a syntactical unit.
    - A **Token** can be a Word, a Number, a Punctuation or a Symbol (non-punctuation, non-alphanumeric characters).
* Six general categories of algorithms performing similar functions, clustered into groups of algorithms performing identical functions.
    - **Detectors** find out the meta-characteristics of an entity (language, encoding, format detection). 
    - **Processors** perform the building of tree of entities representing texts (chunking, segmenting, tokenizing, parsing).
    - **Lexicalizers** give lexical information about words (synsets, tag, word category).
    - **Extractors** extract semantic information about an entity (topic, date, time, named entity).
    - **Inflectors** allow to retrieve the different inflections of a word (declensors, conjugators, stemmers, lemmatizers).
    - **Formatters** handle the conversion of entities to and from different formats (readers, serializers, unserializers, visualizers).

## Proxies: Creation of Entities

`text = 'The lazy brown dog jumped the fence.'`

text.parse.print_tree`

Here, it could look that the function #parse is defined on the String class but it is not. Instead, the String class includes a proxy that catches method that are defined somewhere within Treat. The proxy detects which entity type the string represents (whether it is a text, sentence, token, etc.) and builds such an entity with the content of the string. The method calls is then truly passed to the entity.

## Delegators: Selecting an Algorithm

`When the entity receives the call from the proxy, the call is caught by a delegator, which selects one out of many possible algorithms available to perform that operation. The default algorithm is used when an operation is called without any arguments. A specific algorithm can be chosen by passing to the method an identifier representing the name of the algorithm in not_camel_case form. For example, 

`text = 'The lazy brown dog jumped the fence.'
	text.parse(:enju).print_tree
	text.parse(:stanford).print_tree
	text.parse(:link).print_tree`

The delegator selects the appropriate class for the requested algorithm and sends the method call to that class. In this case, the method call is sent, respectively, to the method #self.parse defined in Processors::Parsers::Enju, Processors::Parsers::Stanford and Processors::Parsers::Link.

## Delegators: Visitors and Types of Algorithms

Each class that defines an algorithm is in fact a visitor, which is accepted by the delegator. There are different types of visitors; each returns a different kinds of variable:

* **Computers** compute some value about one entity and do not store it in the entity (Formatters). They visit only one entity and return the value of the operation on that entity.
`entity = 'a phrase'
puts entity.serialize # This is not stored in entity.`
* **Annotators** are Computers that compute some value about one or more entities and attach the value (stores it in) the entity (Detectors, Inflectors, Extractors, Lexicalizers). They visit one or more entities and return the self of the entity on which they have been called.
`entity = 'a phrase'
entity.tag 		        # This is now stored.
puts entity.tag 		# It will not be computed again.`
The next time entity.tag is called on that instance, the value that has already been computed will be returned and no algorithm will be called.

* **Transformers** transform an entity tree by adding or removing children. They modify the entity on which they are called and return #self so that method calls may be chained.

`'A super small text\n By EAP. Hello world!'.segment.tokenize`
