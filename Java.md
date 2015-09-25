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