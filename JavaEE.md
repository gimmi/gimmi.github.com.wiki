
### Oracle WebLogic Dev Setup

* Download Oracle WebLogic Server vX.Y.Z  Quick Installer (~200MB)
  * README_QUICK_Inst.txt

```
SET ORACLE_HOME=D:\Tools\oracle-weblogic-server
java -jar fmw_12.2.1.1.0_wls_quick.jar ORACLE_HOME=%ORACLE_HOME%
%ORACLE_HOME%\oracle_common\common\bin\config.cmd
%ORACLE_HOME%\user_projects\domains\base_domain\startWebLogic.cmd
```

http://localhost:7001/console

### Eclipse Setup

Help -> Eclipse Marketplace -> Oracle WebLogic Server Tools
