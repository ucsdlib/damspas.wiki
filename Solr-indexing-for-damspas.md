**Index a single record**
```
   bin/damsolrizer-single --hydra_home . bb02020202
```
**Index multiple records**
```
bin/damsolrizer-single --hydra_home . bb02020202 bb48484848 bb80808080
```
**Index all records, use the following script created by Esme**
<br>This script lists all the records using the REST API and then index them all using damsolrizer-single.  
```
#!/bin/sh

DIR=/pub/hydration<br>
curl http://localhost:8080/dams/api/records > $DIR/log/all_records.log 
cat $DIR/log/all_records.log | tr '>' '\n'| grep "/obj" | sed -e's/<.*//' -e's/.*\///' > $DIR/log/all_arks.log 
cd $DIR 
bundle exec bin/damsolrizer-single --hydra_home . `cat log/all_arks.log`
```