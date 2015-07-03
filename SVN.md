### Commandline svn+ssh on Windows

Esegui da Git Bash

```
$ ssh-keygen -t rsa -f /c/Users/gimmi/.ssh/svn_id
$ scp -p ~/.ssh/svn_id.pub ggherardi@svnsrv.com:~/
$ ssh ggherardi@svnsrv.com
ggherardi@vm0366:~$ mkdir .ssh
ggherardi@vm0366:~$ chmod 755 .ssh
ggherardi@vm0366:~$ cat svn_id.pub >> .ssh/authorized_keys2
ggherardi@vm0366:~$ chmod 644 .ssh/authorized_keys2
ggherardi@vm0366:~$ exit
```

Edit `~/.ssh/config`

```
Host svnsrv.com
	User ggherardi
	IdentityFile ~/.ssh/svn_id
```

Per fare in modo che `ssh.exe` da `cmd` sia in grado di risolvere `~`, impostare la env `HOME`:

```
SET HOME=%USERPROFILE%
```

Edit `C:\Documents and Settings\gimmi\Application Data\Subversion\config`

```
ssh = C:/Program Files (x86)/Git/bin/ssh.exe
```

### TortoiseSVN svn+ssh

TortoiseSVN -> Settings -> Network -> SSH Client

```
C:\Program Files\TortoiseSVN\bin\TortoisePlink.exe -l username -pw password
```

* [Implement RSA Authentication Under SSH](http://betweengo.com/2006/02/22/howto-implement-rsa-authentication-under-ssh/)
* [Running git from Windows Cmd line: Where are key files?](http://stackoverflow.com/a/6127148/66629)
* [Does ssh key need to be named id_rsa?](http://askubuntu.com/questions/30788)