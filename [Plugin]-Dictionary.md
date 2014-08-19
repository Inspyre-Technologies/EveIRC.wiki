### Authors
@Namasteh

### Files
* [dictionary.rb](https://github.com/Namasteh/Eve-Bot/blob/master/lib/plugins/dictionary.rb)

### Dependencies
* [Cinch](https://rubygems.org/gems/cinch)
* JSON
* OStruct
* OpenURI
* CGI

### Required Eve Plugins/Helpers
* [CheckIgnore (Helper)](https://github.com/Namasteh/Eve-Bot/blob/master/lib/plugins/config/check_ignore.rb)

### Description
The _Dictionary_ plugin uses a RESTful API from WordNik.com to query the site and fetch definitions, synonyms, rhyming words, varients, and equivelants, then it returns the results to the channels.

### Configuration
In order for the _Dictionary_ plugin to work it must first be loaded into the bot. It should be loaded into the bot by default, but just in case:

* At the end of plugins.rb put this:
```ruby
require_relative "../lib/plugins/dictionary"
```
* In the c.plugins section of Eve.rb put this:
```ruby
[Cinch::Plugins::Dictionary]
```

No further configuration is needed for this plugin.

### Usage
Here are the commands that are enabled by this plugin:
* !define <word>: Fetches and returns the definition for the given word.
* !synonym <word>: Returns synonyms of <word>.
* !equivalent <word>: Returns equivalents of <word>.
* !variants <word>: Returns variants of <word>.
* !rhyme <word>: Returns words that rhyme with <word>.

Example:

> [17:52:32] <@Namaste> !define happy

> [17:52:32] <@Eve> happy: (adjective) - Experiencing the effect of favourable fortune; having the feeling arising from the consciousness of well-being or of enjoyment; enjoying good of any kind, as peace, tranquillity, comfort; contented; joyous.

> [17:52:32] <@Eve> happy: (adjective) - Favored by luck or fortune; lucky.

> [17:52:39] <@Namaste> !synonym happy

> [17:52:39] <@Eve> Here are some synonyms for happy: ["lucky", "fortunate", "successful", "prosperous", "contented", "joyous", "dexterous", "ready", "apt", "felicitous"]

> [17:52:48] <@Namaste> !equivalent happy

> [17:52:48] <@Eve> Here are some equivalents for happy: ["blessed", "laughing", "prosperous", "bright", "halcyon", "blissful", "golden", "riant", "willing", "fortunate"]

> [17:53:02] <@Namaste> !rhyme happy

> [17:53:02] <@Eve> Here are some words that rhyme with happy: ["chappie", "scrappy", "snappy", "unhappy"]

> [17:53:10] <@Namaste> !variants happy

> [17:53:10] <@Eve> Here are some variants of happy: ["happier", "happiest"]