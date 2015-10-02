### Javascript in ANT

```xml
<script language="javascript"><![CDATA[
  var baseDir = project.getBaseDir();
  var rootFile = project.getResource('../a/b/c').getFile()
  var childFiles = rootFile.listFiles();
  var javacExcludes = [];
  for (var i = 0; i < childFiles.length; i++) {
    var childFile = childFiles[i];
    var childFileName = childFile.getName();
    if (childFile.isFile()) {
      continue;
    } else if (childFileName.equalsIgnoreCase(project.getProperty('customization.code'))) {
      continue;
    } else if (childFileName.equalsIgnoreCase('_common')) {
      continue;
    }
    javacExcludes.push('a/b/' + childFileName + '/**');
  }
  project.setNewProperty('javac.excludes', javacExcludes.join(','));
  print(project.getProperty('javac.excludes'));
]]></script>
```