_Warning_

The GitHub project is currently out-of-sync with the gem. I am holding back on pushing a new gem until I am able to put out a well-tested release. This Wiki is applicable to the latest version of Treat.

Install Ruby and run:

    (sudo) gem install treat

Only language-independent dependencies will be installed. Optionally, install dependencies for the English language:
    
    (sudo) irb

Type in:

```ruby
    require 'treat'
    Treat.install(:english)
```

The installer will guide you through the following process:

* Install required language-dependent dependencies
* Optionally, install alternative language-dependent dependencies
* Download all necessary model files for the language
* Optionally, automatically install binaries.

If the automatic installer isn't able to complete successfully, you can try to do a [manual install](https://github.com/louismullie/treat/wiki/Manual-Install) instead.

Next section: [Using Treat](https://github.com/louismullie/treat/wiki/Using-Treat) >>