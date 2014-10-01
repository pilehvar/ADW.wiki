Easy! just need to download semantic signatures.

1- Download the [Semantic signatures](http://http://151.100.179.51:8080/ADWeb/ppvs.30g.5k.tar.gz) (for all the 118K  concepts in WordNet 3.0, size ~ 1.4 GB).

2- Extract the downloaded file in the directory of your choice.
For example:
``` 
/home/username/resources/
```

3- Update the **wn30g.ppv.path** entry in the **config/adw.properties** file with the directory containing semantic signatures.  

For example:

```javascript
wn30g.ppv.path=/home/username/resources/ppvs.30g.5k/
```

4- Done! To get started, follow [these instructions](https://github.com/pilehvar/ADW/wiki/Get-started).