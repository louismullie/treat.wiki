**Installing as a Gem**

```
gem install treat
irb
> require 'treat'
> Treat.install
```

If installing for non-English language, e.g. French:

```
Treat.install :french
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
require 'treat'
Treat.install :language
```

If installing from Git:

```
rake treat:install[language]
```

**Troubleshooting**

If Treat fails to install all dependencies, you may want to proceed to a [manual install](https://github.com/louismullie/treat/wiki/Manual-Install).

Next section: [Using Treat](https://github.com/louismullie/treat/wiki/Using-Treat) >>