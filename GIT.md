#### Comandi utili

Cancellare branch locali e remoti

```
git push origin --delete mybranch
```

revert di un commit

```
git revert dd61ab32
```

Padre comune di 2 branch

```
git merge-base A B
```

#### Salvare la password in Windows

```
git config --global credential.helper wincred
```

[LINK](https://help.github.com/articles/caching-your-github-password-in-git/)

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

````
cd ~
mkdir .gnupg
gpg --gen-key
````

* RSA (sign only)
* key does not expire
* Real name: FirstName LastName
* Email address: firstname.lastname@gmail.com

#### Per ottenere l'ID, e' una roba tipo '6EE1350B'

````
gpg --list-keys
gpg --list-secret-keys
````

#### Per esportare la chiave

````
gpg --output firstname.lastname.pub.gpg --armor --export 6EE1350B
gpg --output firstname.lastname.sec.gpg --armor --export-secret-keys 6EE1350B
````

`6EE1350B` e' il codice che si legge nella lista delle chiavi

#### Per importare la chiave

````
gpg --import firstname.lastname.pub.gpg
gpg --allow-secret-key-import --import firstname.lastname.sec.gpg
````

Le chiavi vengono salvate in `C:\Users\<username>\AppData\Roaming\gnupg`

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