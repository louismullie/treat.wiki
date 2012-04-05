##Indexing

This builds a searchable index for a collection.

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