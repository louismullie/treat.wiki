##Indexing Collections

This must be done before a collection can be searched.

```ruby
c = Collection 'folder'
c.index 
```

##Searching

This allows to retrieve documents inside a collection by searching through the index.

```ruby
c.search(:q => 'some query').each do |doc|
  # Process the document of interest
end
```