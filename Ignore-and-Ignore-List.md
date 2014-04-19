### The Ignore System

Many users have issues with abusive users using their bot to annoy other users, or irritate the master. Since this is unfortunately so common we have implemented an ignore system which is controlled exclusively by masters.

The handler is operated through the [IgnoreHandler](https://github.com/Namasteh/Eve-Bot/blob/master/lib/eve/plugins/ignore_handler.rb) plugin. 

### Required Files
[check_master](https://github.com/Namasteh/Eve-Bot/blob/master/lib/eve/plugins/config/check_master.rb): This is used to verify the Master's identity with the bot. 

[userinfo.yaml](https://github.com/Namasteh/Eve-Bot/blob/master/docs/userinfo.yaml): This is where the bot stores the entries in YAML for each user. In this plugin it's used to add and remove the 'ignore' entry.

### Usage

> [22:53:59] <@Namaste> !add-ignore foo
> 
[22:54:00] *Eve* Namaste used the 'add-ignore' command to add foo.
> 
[22:54:00] <@Eve> foo added to ignore list.

As you can see above, I commanded Eve to add 'foo' to the 'ignore list'. The ignore list is contained within the fields of userinfo.yaml. This is why userinfo.yaml is required, if you do not have it, it will not work. The entire bot will be broken without this file. 

> 
[22:54:17] <@Namaste> !del-ignore foo
> 
[22:54:18] *Eve* Namaste used the 'del-ignore' command to delete foo's info.
> 
[22:54:18] <@Eve> Removed ignore on foo.

Again, with the usage above we are triggering Eve to do something, this time it is to remove the ignore entry for 'foo'.