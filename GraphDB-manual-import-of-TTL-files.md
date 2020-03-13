# How to manually import TTL files into GraphDB

The preferred method to load TTL files into GraphDB is using the python load script as defined here: https://github.com/geological-survey-of-queensland/vocabularies/tree/master/scripts

But if you need to manually load a TTL file, here are the instructions:

### 1. Select the *GSQ_Vocabularies_Master* repository
![](https://github.com/geological-survey-of-queensland/vocabularies/blob/master/images/ttl-manual-import1.png)
 
 
### 2. Click *Import*, click *RDF* then select *Get RDF data from a URL*
![](https://github.com/geological-survey-of-queensland/vocabularies/blob/master/images/ttl-manual-import2.png)
 
 
### 3. Get the raw TTL file URL - right click the *Raw* button and copy the hyperlink
![](https://github.com/geological-survey-of-queensland/vocabularies/blob/master/images/ttl-manual-import3.png)
  
  
### 4. For large files, right click the *Download* button and copy the hyperlink
![](https://github.com/geological-survey-of-queensland/vocabularies/blob/master/images/ttl-manual-import4.png)
 
 
### 5. Paste the raw TTL file URL and click *Import*
![](https://github.com/geological-survey-of-queensland/vocabularies/blob/master/images/ttl-manual-import5.png)
 
 
### 6. Enter the *Base IRI* with a trailing slash, select *Named graph* and enter the PID without trailing slash, tick the checkboxes as shown, click *Import*
![](https://github.com/geological-survey-of-queensland/vocabularies/blob/master/images/ttl-manual-import6.png)
