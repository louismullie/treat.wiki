**Installing as a Gem**

In your shell, run the following commands:

```
gem install treat
```

Then, open an `irb` session and type:

```ruby
require 'treat'
Treat.install
```

Or, save the above code inside a file and execute the file with `ruby`.

**Installing from Git Repo**

In your shell, run the following commands:

```
git clone git@github.com:louismullie/treat.git
cd treat
rake treat:install
```

The ``rake treat:install`` command will open an installer that lets you customize the dependencies you want to include in your installation. You can specify a language to install dependencies for by putting it in brackets after the install command (English is default). For example, you can use ``rake treat:install[french]``.

Next section: [Using Treat](https://github.com/louismullie/treat/wiki/Using-Treat) >>