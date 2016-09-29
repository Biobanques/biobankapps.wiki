We built an API to export software data into a common format ( XML or JSON)

## How to use it
 get it with a url : http://biobankapps.local/softwareapi    
 if you want one object, give his ID : http://biobankapps.local/softwareapis/1    
 if you want a json type, give the special header attribute Accept : application/json    
 Exemple : curl -i -H "Accept:application/json" "http://biobankapps.local/softwareapi"    

The expected result : 
```xml
<response>
<item>    
<id>3</id>    
<name>TumoroteK</name>
<company>Hopital Saint Louis</company>
<url_company>http://ghparis10.aphp.fr/</url_company>
<url_software>http://193.48.40.7/</url_software>
<license>Ministère de la santé</license>
<price>0</price>
<description>The patient in the use of samples for research, Tumorotek ® is a valuable tool for managing collections. Originally developed for tumor banks (30 equipped to date), it is now also used by several Biological Resource Centres certified according to the standard NF S96-900.</description>
<logo/>
<keywords>samples management system collections</keywords>
<contact_email>NC</contact_email>
<contact_phone>NC</contact_phone>
<language_fr>1</language_fr>
<language_en>1</language_en><language_others>1</language_others><usage_rights>0</usage_rights></item>'```