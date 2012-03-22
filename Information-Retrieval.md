**Overview**

* [Introduction](https://github.com/louismullie/treat/wiki/Using-Treat)
* [The Basics](https://github.com/louismullie/treat/wiki/The-Basics)
* [Parsing Texts](https://github.com/louismullie/treat/wiki/Parsing-Texts)
* [Information Extraction](https://github.com/louismullie/treat/wiki/Information-Extraction)
* Information Retrieval
* [Working With Other Languages](https://github.com/louismullie/treat/wiki/Working-With-Other-Languages)
* [Extending Treat](https://github.com/louismullie/treat/wiki/Extending-Treat)

**Setting up a Text Collection**

To test the scripts on this page, you should have a small collection of texts to work with. For example, to get started, you can download a small sample collection of texts from The Economist [here](http://www.louismullie.com/economist.zip), and put the economist/ folder in the same directory as your script.

> Note: The sample collection contains seven articles of similar length (~ 700 words) from The Economist's financial/international section. These articles are provided in a mix of formats (txt/html/doc/abw/odt/pdf) for testing purposes.

**Collection Indexing and Searching**

```ruby
    Treat.sweeten!

    # Collection is recursively scanned for files.
    c = Collection 'economist'

    # Collection is indexed using ferret 
    # (stored in economist/.index)
    c.index

    # Search for the word 'cocked' in the collection
    c.search(:ferret, :q => 'cocked').each do |doc|
      # Process the document of interest
      doc.chunk.segment
      puts doc.titles[0].value
    end
```

Next section: [Working With Other Languages](https://github.com/louismullie/treat/wiki/Working-With-Other-Languages) >>