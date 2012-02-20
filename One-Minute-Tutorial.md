Here's an explained example of what Treat can do (this is one out of many more possibilities!):
```ruby
    require 'treat'                                            # Load Treat.
    Treat.sweeten!                                             # Enable DSL.
    c = Collection 'folder'                                    # Find and read all supported formats in folder.

    query = 'hungary'                                          # The query we want to search the collection with.

    c.do(                                                      # Apply macros to the collection successively.
      :index => :ferret,                                       # Index the collection using Ferret (stored in folder/.index).
      :search => [                                             # Search for a keyword.
        :ferret, {                                             # Use Ferret to search.
          :limit => 1,                                         # Retrieve only 1 document.
          :q => query,                                         # Tell Ferret to search for query.
          :callback => lambda do |doc, score|                  # Apply a callback to documents that are retrieved.
            doc.do :chunk, :segment, :tokenize                 # Split the retrieved doc into zones, sentences and words.
            doc.do :keywords, :tf_idf                          # Get the keywords in the document using TF*IDF.
            doc.set :score, score                              # Set the search score of the document.
          end
        }
      ],
      :topic_words => [                                        # Get clusters of topics words for the collection.
        :lda, {                                                # Use LDA (Latent Dirichlet Allocation) to do this.
          :num_topics => 5,                                    # Retrieve five clusters of topics.
          :iterations => 20,                                   # Apply 20 iterations of the EM algorithm.
          :words_per_topic => 5                                # Get 5 words per topic.
        }
      ],
      :serialize => [                                          # Serialize the annotated collection.
        :yaml, {                                               # Use YAML as a serialization format.
          :file => 'test.yml'                                  # Store in file 'test.yml'.
        }
      ],
      :visualize => [                                          # Visualize the annotated collection.
        :dot, {                                                # Generate a DOT graph.
          :file => 'test.dot'                                  # Store the DOT graph in file 'test.dot'.
        }                                                      # You can open this with GraphViz.
      ]
    )
```