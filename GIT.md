### Grep

```
# Search for text in repo files
git grep -Fin mytext
```

### Edit last commit

Change date

```
LC_ALL=C GIT_COMMITTER_DATE="$(date -d '+5 hours')" git commit --amend --no-edit --date "$(date -d '+5 hours')"
```

Change author

```
git commit --amend --author="First Last <first.last@gmail.com>"
```

#### Alias utili

```
git config --global alias.tree "log --graph --decorate --pretty=oneline --abbrev-commit"
```

[LINK](http://stackoverflow.com/a/5354644/66629)

#### Configurazione

Visualizzare configurazione

```
git config --list --show-origin
```

aggiungere parametri

```
git config --global core.autocrlf false
git config --global user.name "Gian Marco Gherardi"
git config --global user.email "YOUR EMAIL ADDRESS"
```

impostare proxy specifico per url [SRC](https://gist.github.com/evantoli/f8c23a37eb3558ab8765)

```
git config --global http.https://domain.com.proxy http://proxyUsername:proxyPassword@proxy.server.com:port
```

### Uso di SourceGear DiffMerge

Modificare `~/.gitconfig` nel modo seguente

```
[merge]
	tool = sgdm
[mergetool "sgdm"]
	path = C:/Program Files/SourceGear/Common/DiffMerge/sgdm.exe
	cmd = --merge --result=$MERGED --title1=Mine --title2=Merged --title3=Theirs $LOCAL $BASE $REMOTE
[diff]
	guitool = sgdm
[difftool "sgdm"]
	path = C:/Program Files/SourceGear/Common/DiffMerge/sgdm.exe
	cmd = $LOCAL $REMOTE --title1=Mine --title2=Theirs
```

#### Problema "Path too long" in Windows

```
git config --global core.longpaths true
```

* [LINK](https://stackoverflow.com/a/22575737/66629)

#### Comandi utili

Reimpostare un branch alla versione di un commit precedente

```
git checkout 7c8688eb5c51eb1fa0b0e7f3ab09425aa7e7ae85
git symbolic-ref HEAD refs/heads/master
```

Cancellare branch locali e remoti

```
git push origin --delete mybranch
git branch -d mybranch
```

revert di un commit

```
git revert dd61ab32
```

Padre comune di 2 branch

```
git merge-base A B
```

[LINK](https://help.github.com/articles/caching-your-github-password-in-git/)

Visualizzare la configurazione

```
git config --list --show-origin
```

#### Configurare HTTPS custom con sslBackend=schannel

* Verificare che `sslBackend` sia impostato su `schannel`

```
git config --show-origin http.sslBackend
```

* Installare il certificato appropriato nello store di windows

Se si verifica il seguente problema

```
The revocation function was unable to check revocation for the certificate.
```

Verificare che [QUESTO](https://github.com/git-for-windows/git/issues/1531) sia stato risolto, quindi configurare:

```
git config --system http.schannel.checkRevoke false
```

#### Configurare HTTPS custom con sslBackend=openssl

* Verificare che [QUESTO](https://github.com/desktop/desktop/issues/3326) problema non sia ancora stato risolto
* Verificare che `sslBackend` sia impostato su `openssl`
* Prendere il percorso di `sslCAInfo`

```
git config --show-origin http.sslBackend
git config --show-origin http.sslcainfo
```

* Aggiungere `miocert.cer`

```
type miocert.cer >> "C:\Program Files\Git\mingw64\ssl\certs\ca-bundle.crt"
```

#### Cercare testo nella storia

tutti i commit con cambiamenti che matchano una regex

````
git log -G "regex" --regexp-ignore-case --all --pretty=oneline
````

Cercare all'interno di un commit le righe che matchano una regex

````
git grep --ignore-case --line-number --context 2 -G "regex" 1f31016dfca22920d20fe944932d13d92bc2b93c
````

Cercare i commit con commenti che matchano una regex

```
git log --grep="regex" --pretty=oneline --regexp-ignore-case
```


GPG su GIT
==========

Vedi [GPG](https://github.com/gimmi/gimmi.github.com/wiki/GPG)

#### Impostare la chiave utilizzata in GIT

```
cd local-git-repo
git config user.signingkey 6EE1350B
```

#### Firmate tag GIT

Creare il tag in questo modo: `git tag --sign TagName -m "Your Message Here"`

Verificare un tag: `git tag --verify TagName`

Visualizzare le info sulla firma del tag `git cat-file tag TagName`

#### Firmare commits

Vedi [QUI](http://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work)

[LINK](http://irtfweb.ifa.hawaii.edu/~lockhart/gpg/gpg-cs.html)