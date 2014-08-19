### Adding Yourself as Master

When you run Eve, you will need the bot to recognize you as master, and you must add yourself as a master to the bot's userinfo.yaml file in order for any of the userinfo dependent plugins to work.

So open docs/userinfo.yaml and place the following inside, save, and close
```yaml
    yourircnick:
      auth: yourauthname
      master: true
```