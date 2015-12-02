#### Installazione

```
doskey gpg="%ProgramFiles%\Git\usr\bin\gpg" $*
SET HOME=%USERPROFILE%
gpg
```

Verra creata la dir `C:\Users\<username>\.gnupg`

#### Generazione di una chiave

````
C:\>gpg --gen-key
Please select what kind of key you want:
   (1) RSA and RSA (default)
   (2) DSA and Elgamal
   (3) DSA (sign only)
   (4) RSA (sign only)
Your selection? 4
RSA keys may be between 1024 and 4096 bits long.
What keysize do you want? (2048) 4096
Please specify how long the key should be valid.
         0 = key does not expire
      <n>  = key expires in n days
      <n>w = key expires in n weeks
      <n>m = key expires in n months
      <n>y = key expires in n years
Key is valid for? (0) 1y
Real name: Firstname Lastname
Email address: firstname.lastname@gmail.com
Comment:
````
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

Le chiavi vengono salvate in `%HOME%\.gnupg`

#### Pubblicare una chiave pubblica

Le chiavi vengono pubblicate di default su hkp://keys.gnupg.net (configurato in `%HOME%\.gnupg\gpg.conf`). Questi comandi richiedono che `C:\Program Files\Git\usr\bin` sia nel PATH, oppure possono essere eseguiti da GIT bash

```
gpg --send-key 6EE1350B
```

Per verificare la pubblicazione

```
gpg --search-keys firstname.lastname@gmail.com
```
