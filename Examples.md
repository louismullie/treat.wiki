**Information Retrieval Combined with Processing and Annotation**

```ruby
    Treat.sweeten!
    c = Collection 'economist'

    query = 'hungary'

    c.do(
      :index => :ferret,                                       # Index the collection using Ferret.
      :search => [                                             # Search for a keyword.
        :ferret, {
          :q => query,
          :callback => lambda do |doc, score|                  # Apply a callback to documents that are retrieved.
            doc.do :chunk, :segment, :tag, :topics
            doc.set :score, score
          end
        }
      ],
      :topic_words => [                                        # Get clusters of topics for the collection with LDA.
        :lda, {
          :num_topics => 5,
          :iterations => 20,
          :words_per_topic => 5
        }
      ],
      :serialize => [
        :yaml, {
          :file => 'test.yml'
        }
      ],
      :visualize => [
        :dot, {
          :file => 'test.dot'
        }
      ]
    )
```