Gerbil is capable of using a lucene indexed sameAs index retrieved from a DBpedia dump. 
The index is much faster in finding sameAs relations than the usual HTTP retrieval using the official DBpedia sparql endpoint. 

To create and use the index follow these steps: 

This process may take up to 20 hours, depending on your download speed

0. clone the repo.
1. execute [index.sh](https://github.com/dice-group/gerbil/blob/master/index.sh) to create the index (may take a while) (if you have a lot of ram you can use -ram to speed up the process)
2. Move the files located in `lucene_index` to `indexes/dbpedia` in your gerbil folder
3. Change your [gerbil.properties](https://github.com/dice-group/gerbil/blob/master/src/main/properties/gerbil.properties) accordingly 

If not already stated in the [gerbil.properties](https://github.com/dice-group/gerbil/blob/master/src/main/properties/gerbil.properties) file add these lines:
```properties
org.aksw.gerbil.semantic.sameas.impl.index.IndexBasedSameAsRetriever.domain=dbpedia.org
org.aksw.gerbil.semantic.sameas.impl.index.IndexBasedSameAsRetriever.folder=${org.aksw.gerbil.DataPath}/indexes/dbpedia
```

Thats it.