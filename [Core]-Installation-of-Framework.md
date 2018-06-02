Eve-Bot runs on the [Cinch IRC Bot Framework](https://github.com/cinchrb/cinch), and is programmed in the Ruby language. It uses the [Cinch Gem](https://rubygems.org/gems/cinch).

In order to even get the core of the bot going you need to install Ruby, RVM, RubyGems, and the Cinch Gem:

### Ubuntu (12.10 - 18.04 | Tested)
1.) The first thing we need to do is make sure your package manager is up to date:

`sudo apt-get update`

2.) Secondly, you should upgrade all your packages:

`sudo apt-get upgrade`

3.) Next, if you don't have curl, you need to install it now:

`sudo apt-get install curl`

4.) Fetch the gpg key from the source:

`gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3`

5.) Now, you need to install RVM:

`curl -L https://get.rvm.io | bash -s stable`

6.) You need to load RVM:

`source ~/.rvm/scripts/rvm`

7.) You need to install RVM's dependencies:

`rvm requirements`

8.) Next, you need to install Ruby:

`rvm install ruby`

9.) Now, you need to tell the system what version to use by default:

`rvm use ruby --default`

10.) You may need to install rubygems:

`rvm rubygems current`

Now that you are done installing Ruby, RVM, RubyGems, and the Cinch Framework you are ready to move onto [installing the dependencies](https://github.com/Namasteh/Eve-Bot/wiki/%5BCore%5D-Installation-of-Dependencies).