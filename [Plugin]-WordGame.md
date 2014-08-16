***Description:***

The *WordGame* plugin allows users to play a word guessing game in an IRC channel.

***Dependencies:***

This plugin has no dependencies other than Cinch.

***Required Eve Plugins/Helpers:***

 - [CheckIgnore (Helper)](https://github.com/Namasteh/Eve-Bot/blob/master/lib/plugins/config/check_ignore.rb)

Without this helper, the bot will throw an exception saying that *check_ignore* is an unidentified method or variable. If you've removed this from the bot, please put it back. If you're using just this plugin for your own bot, please check out the cinch-wordgame gem instead.

***Configuration:***

In order for this plugin to work the following is required to insert into Eve.rb for operation.

At the beginning of Eve.rb in the required scripts section put this:

    require_relative "lib/eve/plugins/word_game"

In the c.plugins section of Eve.rb put this:

    [Cinch::Plugins::WordGame]

Finally, you need to specify a path to your dictionary in word_game.rb:

    	@dict = Dictionary.from_file "/home/user/Eve-Bot/lib/plugins/config/words.txt"

***A future patch will no long require this action by you in the plugin itself.

***Usage:***

The bot comes with a comprehensive help system and the *WordGame* plugin was incorporated by default. You can use the !help wordgame command to get a full list of commands:

* **!word start**: Starts a word guessing game in the channel in which it is invoked.
* **!guess (word)**: Take a guess at the word. The bot will tell you whether your guessed word comes before or after the secret word, alphabetically.
* **!word quit**: This command will end the game and reveal the secret word.

Here's an example of this game being played:

> [23:52:12] <@Namaste> ~word start
[23:52:12] <@Eve> Starting a new word game
[23:52:19] <@Namaste> ~guess pizza
[23:52:19] <@Eve> My word comes after pizza.
[23:52:26] <@Namaste> ~guess zebra
[23:52:27] <@Eve> My word comes before zebra.
[23:52:31] <@Namaste> ~word quit
[23:52:32] <@Eve> You quitter! Alright, the word was: raspiest. Ending the game now!