### Aggiunta di un root certificate per TLS/HTTPS

Show stored certificates

```
"%JAVA_HOME%\bin\keytool.exe" -list -keystore "%JAVA_HOME%\jre\lib\security\cacerts" -storepass changeit
```

Add a certificates 

```
"%JAVA_HOME%\bin\keytool.exe" -importcert -keystore "%JAVA_HOME%\jre\lib\security\cacerts" -storepass changeit -alias "Cloud Services Root CA" -file "Cloud Services Root CA.cer"
```

### Connessione a SQLServer

* e' necessario abilitare il TCPIP e la SQL autentication

```
Class.forName("com.microsoft.sqlserver.jdbc.SQLServerDriver");
Connection con = DriverManager.getConnection("jdbc:sqlserver://localhost:1433;database=master", "sa", "sa");
Statement statement = con.createStatement();
ResultSet rs = statement.executeQuery("SELECT GETDATE()");
rs.next();
System.out.println(rs.getDate(1));
con.close();
```

### Analizza le dipendenze statiche in .class e .jar

```
jdeps -R -cp "my\jar\dir\*;my\other\jar\dir\*" my\classes\dir
```