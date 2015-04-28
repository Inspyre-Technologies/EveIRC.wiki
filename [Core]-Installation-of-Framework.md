Eve-Bot runs on the [Cinch IRC Bot Framework](https://github.com/cinchrb/cinch), and is programmed in the Ruby language. It uses the [Cinch Gem](https://rubygems.org/gems/cinch).

In order to even get the core of the bot going you need to install Ruby, RVM, RubyGems, and the Cinch Gem:

### Ubuntu (12.10 - 14.10 | Tested)
1.) The first thing we need to do is make sure your package manager is up to date:

`sudo apt-get update`

2.) Secondly, you should upgrade all your packages:

`sudo apt-get upgrade`

3.) Next, if you don't have curl, you need to install it now:

`sudo apt-get install curl`

4.) Now, you need to install RVM:

`curl -L https://get.rvm.io | bash -s stable`

5.) You need to load RVM:

`source ~/.rvm/scripts/rvm`

6.) You need to install RVM's dependencies:

`rvm requirements`

7.) Next, you need to install Ruby:

`rvm install ruby`

8.) Now, you need to tell the system what version to use by default:

`rvm use ruby --default`

9.) You need to install RubyGems:

`rvm rubygems current`

10.) Finally, you need to install the Cinch Framework:

`gem install cinch`

Now that you are done installing Ruby, RVM, RubyGems, and the Cinch Framework you are ready to move onto [installing the dependencies](https://github.com/Namasteh/Eve-Bot/wiki/%5BCore%5D-Installation-of-Dependencies).