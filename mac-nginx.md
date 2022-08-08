
### install nginx with homebrew
```
brew install nginx
```

### config 80 port for mac
https://stackoverflow.com/questions/41466283/nginx-not-started-homebrew-says-it-is

```
# stop service
launchctl unload ~/Library/LaunchAgents/homebrew.mxcl.nginx.plist

# move config
sudo mv ~/Library/LaunchAgents/homebrew.mxcl.nginx.plist /Library/LaunchDaemons/

# start service
sudo launchctl load -w /Library/LaunchDaemons/homebrew.mxcl.nginx.plist

# list service
sudo brew services list
```

### nginx congfig
```

```
