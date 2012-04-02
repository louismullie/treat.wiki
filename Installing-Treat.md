**Installing as a Gem**

```
gem install treat
irb
> require 'treat'
> Treat.install
```

**Installing from Git Repo**

```
git clone git@github.com:louismullie/treat.git
cd treat
rake treat:install
```

**Installing Dependencies for Other Languages than English**

If installing as gem:

```
Treat.install(:language)
```

If installing from Git:

```
rake treat:install[language]
```

> Note: Replace "language" by the language of your choice - french, german, etc.

Next section: [Using Treat](https://github.com/louismullie/treat/wiki/Using-Treat) >>