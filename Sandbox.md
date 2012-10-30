###Treat : A Modular Toolkit for Natural Language Processing



####Treat DSL

**Including the DSL**

Most users will choose to use Treat through the DSL it provides. The `Treat::Core::DSL` module must be required first:


    require 'treat'
    include Treat::Core::DSL

The DSL provides for two things: creation of textual entities and machine learning functionalities. 

**Reserved Keywords**

The DSL uses a number of reserved keywords:


    # Keywords reserved for textual entities

    collection, document, section, page, block, zone, title, paragraph, list, zone, group, sentence, phrase, fragment, token, word, enclitic, number, punctuation, symbol, token, url, email, unknown

    # Keywords reserved for machine learning
    data_set, feature, problem, question, export, tag

**Entity Builders**

In Treat, empty entities are created simply by naming them:

    p = paragraph
    s = sentence
    w = word
    # etc.

The type of an entity is available through the `type` attribute.

If you add a string after the name, that will become the entity's value.

    p = phrase 'hello world'
    e = email 'louis@gmail.com'
 
There are two exceptions. If you are creating a document, the string will be considered to refer to a local file or a remote webpage. The entity's value becomes the content of that file:

    d = document 'local_file.txt'
    s = document 'http://www.a.com/z.html'

The value of an entity is available:

- As a string, through the `value` or `to_s` methods for nodes that have no children.
- As a string, through the `to_s` method for nodes that have children.
- As an array, through `to_a` for nodes that have children (calls `to_s` on each).
- Note that `to_str` and `to_ary` are defined as aliases for `to_s` and `to_a` respectively.

If you add a list of entities after the name, they will be nested under that entity:

    p = phrase 'hello', 'world', '!'

Entities themselves can be nested instead of strings, or a mix of the two is also fine.

You can see the tree structure of any entity in the terminal by calling `print_tree` on it.

**Transparent Casting**

The Treat DSL also provides transparent casting of strings and numbers to textual entities using the `to_entity` method. This is used in two contexts. 

In the context of a builder (see last example), any string or number will automatically be converted to its corresponding type.

When not in the context of a builder, casting only occurs if a method defined by Treat is called on a string or a number:

    s = 'inflection'.stem
    # is equivalent to
    s = 'inflection'.to_entity.stem
    # which comes down to
    s = word('inflection').stem

Since `stem` is a method defined by Treat, the string `inflection` is cast to a word, and the method is called on the resulting entity.