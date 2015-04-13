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

#### Per firmare un tag

`git tag --sign TagName -m "Your Message Here"`

#### Per verificare un tag

`git tag --verify TagName`

#### Impostare la chiave utilizzata in GIT

```
cd local-git-repo
git config user.signingkey 6EE1350B
```

[LINK](http://irtfweb.ifa.hawaii.edu/~lockhart/gpg/gpg-cs.html)