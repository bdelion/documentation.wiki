# Utilitaires et astuces

## Utilitaires
* https://github.com/sharkdp/bat
* https://github.com/sharkdp/fd
* https://github.com/BurntSushi/ripgrep
* http://www.tisseurdetoile.net/blog/2018/2018-09-08-console_steroid.html
* https://github.com/wting/autojump

## Astuces
### Recherches dans l'historique des commandes
```bash
└─> cat ~/.inputrc                                                                                                                                                            14:57
# When pressing up or down arrows,
# show only history entries that match what was already typed
"\e[A":history-search-backward
"\e[B":history-search-forward
```
pour chercher ma dernière commande `git push` je tape g et je navigue dans mon historique de commande via ⬆️⬇️