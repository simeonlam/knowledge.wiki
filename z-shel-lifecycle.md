[source](http://zsh.sourceforge.net/Doc/Release/Files.html#Startup_002fShutdown-Files)

1. init 
  - /etc/zshenv
  - $ZDOTDIR/.zshenv
2. If the shell is a login shell
  - /etc/zprofile
  - $ZDOTDIR/.zprofile
3. If the shell is interactive
  - /etc/zshrc
  - $ZDOTDIR/.zshrc
4. If the shell is a login shell
  - /etc/zlogin
  - $ZDOTDIR/.zlogin
5. If the shell is a login shell and exit or logout
  - /etc/zlogout (installation-specific - /etc is the default)
  - $ZDOTDIR/.zlogout

${TMPPREFIX}* (default is /tmp/zsh*)