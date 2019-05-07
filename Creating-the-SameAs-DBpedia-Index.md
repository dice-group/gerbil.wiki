Gerbil is capable of using a lucene indexed sameAs index retrieved from a DBpedia dump. 
The index is much faster in finding sameAs relations than the usual HTTP retrieval using the official DBpedia sparql endpoint. 

To create and use the index follow these steps: 

1. execute index.sh to create the index (may take a while) 
2. Change your gerbil.properties accordingly 

If not already stated in the gerbil.properties file add these lines:
```properties
org.aksw.gerbil.semantic.sameas.impl.index.IndexBasedSameAsRetriever.domain=dbpedia.org
org.aksw.gerbil.semantic.sameas.impl.index.IndexBasedSameAsRetriever.folder=${org.aksw.gerbil.DataPath}/indexes/dbpedia
```

Thats it.