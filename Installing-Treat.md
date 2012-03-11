In a terminal prompt, run the following commands:

```
git clone git@github.com:louismullie/treat.git
cd treat
bundle install
rake treat:install[english]
```

The `bundle install` command will install all language-independent dependencies. The ``rake treat:install[english]`` command will install all the additional dependencies and model files for the language that is supplied. An alternative to using Rake is to run the following code in `irb`:

```ruby
require 'treat'
Treat.install(:english)
```

Finally, check that all tests are passing by running:

```
rake treat:spec
```

If the automatic installer isn't able to complete successfully, you can try to do a [manual install](https://github.com/louismullie/treat/wiki/Manual-Install) instead.

Next section: [Using Treat](https://github.com/louismullie/treat/wiki/Using-Treat) >>