### Rimuovere i certificati HTTPS dal sistema

* In Windows, point to Start, and then click Run.
* In the Run dialog box, in the Open box, type MMC, and then click OK.The Microsoft Management Console (MMC) appears.
* In the MMC, on the File menu, click Add/Remove Snap-in.
* In the Add or Remove Snap-in dialog box, click Certificates, and then click Add.
* In the Certificates snap-in dialog box, click Computer Account, and then click Next.
* In the Select Computer dialog box, enter the name of the computer for the snap-in to manage. In your case, select Local Computer.
* Click Finish, click Close, and then click OK.
* Expand the Certificates node.
* Expand `Trusted Root Certification Authorities > Certificates`
* Delete the root CA certificates that you do not trust.

[LINK](https://mspoweruser.com/how-to-remove-superfish-root-certificate-from-your-lenovo-pc/)

### IISExpress con Fiddler

Per vedere le chiamate `C# => localhost => IISExpress` utilizzare l'indirizzo 

```
http://localhost.fiddler:1234
```

al posto di 

```
http://localhost:1234
```

[LINK](http://fiddlerbook.com/fiddler/help/hookup.asp#Q-LocalTraffic)