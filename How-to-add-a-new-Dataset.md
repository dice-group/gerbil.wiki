At the moment, there are two possibilities to add a new dataset to GERBIL.

## 1. Find the correct category

First, you need to find the correct category for your dataset with respect to the paper of Cornolti et al. [1]:

* If your dataset has named entities annotated (position and URI), your dataset can be used for A2W
* If your dataset has only tags added to the documents containing entities mentioned inside the text, your dataset can be used for C2W

[1] http://dl.acm.org/citation.cfm?id=2488411 

## 2. Implementing an Adapter

At first you need to implement an adapter that will be used to load your dataset.

### Solution A: a BAT-Framework adapter

You have to write an adapter for your dataset implementing its category, i.e., `A2WDataset` or `C2WDataset`. But for this implementation you have to take a closer look at the BAT-Framework itself. Therefore, you can examine already existing adapters like `it.acubelab.batframework.datasetPlugins.IITBDataset`.

Afterwards, you will have to create an `DatasetConfiguration`. For this step, you can simply take a look at the already existing configurations of IITB or others. After that, you will have to add your dataset configuration to the classes `org.aksw.gerbil.utils.DatasetName2ExperimentTypeMapping` and `org.aksw.gerbil.utils.Name2DatasetMapping`. We know that this solution is not really good and in the future weeks we will replace it by a novel solution.

### Solution B: a NIF dataset

For this solution, you have to transform your dataset into the NLP Interchanged Format (NIF). The resulting RDF could look like the following example.

```
        @prefix rdfs:    <http://www.w3.org/2000/01/rdf-schema#> .
        @prefix nif:     <http://persistence.uni-leipzig.org/nlp2rdf/ontologies/nif-core#> .
        @prefix itsrdf:  <http://www.w3.org/2005/11/its/rdf#> .
        @prefix owl:     <http://www.w3.org/2002/07/owl#> .
        @prefix xsd:     <http://www.w3.org/2001/XMLSchema#> .
        @prefix rdf:     <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
        @prefix aksw:    <http://aksw.org/> .

        <http://aksw.org/N3/Reuters-128/81#char=0,589>
                a       nif:String , nif:Context , nif:RFC5147String ;
                nif:beginIndex "0"^^xsd:nonNegativeInteger ;
                nif:endIndex "589"^^xsd:nonNegativeInteger ;
                nif:isString "General Motors Acceptance Corp, a unit of General Motors Corp..."@en ;
                nif:sourceUrl <http://www.research.att.com/~lewis/Reuters-21578/15108> .

        <http://aksw.org/N3/Reuters-128/81#char=0,30>
                a       nif:RFC5147String ;
                nif:anchorOf "General Motors Acceptance Corp"^^xsd:string ;
                nif:beginIndex "0"^^xsd:nonNegativeInteger ;
                nif:endIndex "30"^^xsd:nonNegativeInteger ;
                nif:referenceContext <http://aksw.org/N3/Reuters-128/81#char=0,589> ;
                itsrdf:taIdentRef <http://dbpedia.org/resource/Ally_Financial> ;
                itsrdf:taSource "DBpedia_en_3.9"^^xsd:string .
```

After creating the NIF file, the dataset should be added to the enum `org.aksw.gerbil.datasets.KnownNIFFileDatasetConfig.NIFDatasets` and a property `org.aksw.gerbil.datasets.KnownNIFFileDatasetConfig.<dataset-name>` pointing to the file should be added to the `gerbil.properties` file.