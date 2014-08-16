***Description:***

The *Reddit* plugin allows users to query Reddit for useful information such as a user's karma count, moderators and subscribers on a subreddit, and search and display thread data all while working in an IRC channel.

***Dependencies***

 - JSON*
 - OpenURI*
 - CGI*
 - [ActionView](http://rubygems.org/gems/actionview)
 - Date*

In order for this plugin to work at all you will need to already have these dependencies installed or you need to install them before trying to load the plugin. Dependencies marked with a * are already available out-of-the-box on at least Ruby 1.9.

***Required Eve Plugins/Helpers:***

 - [CheckIgnore (Helper)](https://github.com/Namasteh/Eve-Bot/blob/master/lib/plugins/config/check_ignore.rb)

Without this helper, the bot will throw an exception saying that *check_ignore* is an unidentified method or variable. If you've removed this from the bot, please put it back. If you're using just this plugin for your own bot, please check out the cinch-reddit gem instead.

***Configuration:***

In order for this plugin to work the following is required to insert into Eve.rb for operation.

At the beginning of Eve.rb in the required scripts section put this:

    require_relative "lib/eve/plugins/reddit"

In the c.plugins section of Eve.rb put this:

    [Cinch::Plugins::Reddit]

No API keys are needed for this plugin as it utilizes a RESTful API and does not query data that isn't public.

***Usage:***

The bot comes with a comprehensive help system and the *Reddit* plugin was incorporated by default. You can use the !help reddit command to get a full list of commands:

 - **!reddit karma (user)**: Check the karma data of <reddit user> and have it displayed in the channel.
 - **!reddit moderators (subreddit)**: This command queries Reddit and returns the moderators of (subreddit).
 - **!reddit subscribers (subreddit**): This command queries Reddit and returns with the number of subscribers of (subreddit).
 - **!reddit lookup (terms)**: This command will look up a thread that matches your terms. (This is a beta command).
 - **!reddit link (reddit link)**: When invoked this command will return with the thread data of (reddit link).

Here are some examples:

> [21:59:31] <@Namaste> !reddit karma ask_me_if_im_a_truck
[21:59:32] <@Eve> ASK_ME_IF_IM_A_TRUCK has 15,604 link karma, and 58,038 comment
> karma
>
> [22:00:10] <@Namaste> !reddit moderators iama
[22:00:11] <@Eve> /r/iama has 21 moderator(s): karmanaut, roastedbagel, brownboy13, lula2488, herpderpherpderp, SupermanV2, squatly, Ooer, flyryan, flippityfloppityfloo, cahaseler, IKingJeremy, grant0, UnholyDemigod, ImNotJesus, orangejulius, anonymous123421, Seraph_Grymm, IAmAMods, AutoModerator, and iama_sidebar
>
> [22:00:52] <@Namaste> !reddit subscribers iama
[22:00:52] <@Eve> /r/iama has 5,941,926 subscribers!
>
> [22:01:27] <@Namaste> !reddit lookup happy
[22:01:28] <@Eve> http://redd.it/28ge4x - "Towns and guilds and temples and stuff" 0(+0|-0) by mp5k13, about 1 month ago, to /r/Mianite
>
> [22:03:35] <@Namaste> !reddit link http://www.reddit.com/r/Mianite/comments/28ge4x/towns_and_guilds_and_temples_and_stuff/
> [22:03:36] <@Eve> |"Towns and guilds and temples and stuff"| 0(+0|-0)
> by mp5k13, about 1 month ago, to /r/Mianite | http://redd.it/28ge4x |

