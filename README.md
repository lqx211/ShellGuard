# ShellGuard
Shell Guard built for macOS's zsh.
Put sg1.0 into /etc/zshenv (zshenv does not exist for original macs) using command:
```zsh
sudo mv /etc/zshenv /etc/zshenv.bak
sudo mv sg1.0 /etc/zshenv
```
Default password for guard is 114514. Please change password using ```secu passwd``` before enabling password verification.
Not recommended to touch strict mode in configuration.
