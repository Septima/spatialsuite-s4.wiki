Spatial Map versions prior to 2.7 don't include an embedded database. You must create a database in postgres.
	
1: Create a s4 schema in your database (postgres script is included in /db/create-schema.sql)  
2: Update cbinfo.xml. Assuming that your database is located at localhost and that username/password is *s4* include the following parameters in cbinfo.xml:  
```xml	
<!-- =================================== -->
<!-- S4 Index parameters                 -->
<!-- =================================== -->
<param name="s4.config.dir">[cbinfo.misc.dir]/custom/s4</param>
<param name="module.s4.index.externdb.type">postgis</param>
<param name="module.s4.index.externdb.connect">localhost:5432/s4</param>
<param name="module.s4.index.externdb.user">s4</param>
<param name="module.s4.index.externdb.pwd">s4</param>
<param name="module.s4.index.externdb.srid">[cbinfo.mapserver.epsg]</param>
```  
3: Restart your site  
