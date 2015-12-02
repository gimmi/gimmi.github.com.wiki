#### Installazione

```
doskey gpg="%ProgramFiles%\Git\usr\bin\gpg" $*
SET HOME=%USERPROFILE%
gpg
```

Verra creata la dir `C:\Users\<username>\.gnupg`

#### Generazione di una chiave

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

Le chiavi vengono salvate in `C:\Users\<username>\AppData\Roaming\gnupg` oppure `C:\Users\<username>\.gnupg`

#### Pubblicare una chiave pubblica

https://sks-keyservers.net/