## Treat's basic structure


## Proxies: Creation of Entities

`text = 'The lazy brown dog jumped the fence.'`

`text.parse.print_tree`

Here, it could look that the function #parse is defined on the String class but it is not. Instead, the String class includes a proxy that catches method that are defined somewhere within Treat. The proxy detects which entity type the string represents (whether it is a text, sentence, token, etc.) and builds such an entity with the content of the string. The method calls is then truly passed to the entity.

## Delegators: Selecting an Algorithm

When the entity receives the call from the proxy, the call is caught by a delegator, which selects one out of many possible algorithms available to perform that operation. The default algorithm is used when an operation is called without any arguments. If the algorithm is language-specific, the default algorithm for the language of the entity will be used. A specific algorithm can also be explicitly chosen by passing to the method an identifier representing the name of the algorithm as a lowercase identifier. For example, 

`'fence'.tag(:brill)`
`'A super short sentence.'.parse(:stanford)`

The delegator selects the appropriate class for the requested algorithm and sends the method call to that class. In this case, the method call is sent, respectively, to the classes Processors::Taggers:Brill and Processors::Parsers::Stanford.

## Delegators: Visitors and Types of Algorithms

Each class that defines an algorithm is in fact a visitor, which is accepted by the delegator. There are different types of visitors; each performs a different type of action.

* **Computers** compute some value about an entity and do not store it in the entity. These include Formatters.

`entity = 'a phrase'`
`puts entity.serialize     # This is not stored in entity.`

* **Annotators** are Computers that compute some value about an entity and attach the result to the entity. These are the Detectors, Inflectors, Extractors and Lexicalizers. 

`entity = 'champion'
entity.tag 		        # This is now stored.
puts entity.tag 		# It will not be computed again.`

The next time entity.tag is called on that instance, the value that has already been computed will be returned and no algorithm will be called.

* **Transformers** transform an entity tree by adding or removing children. These are represented by the Processors. They modify the entity on which they are called and return the modified entity, so that method calls may be chained.

`"A super small text\n By E.A.P. Hello world!".chunk.segment.tokenize`