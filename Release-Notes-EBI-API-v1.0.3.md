Released Sept 13th, 2016

http://phenoimageshare.org/data/v1.0.3/rest/

Backward incompatibilities: None known. 

### General Changes
* Added new features to the API. 
* Some changes in indexing, added fields to Solr. 
* Documentation update for new methods.
* Fixed bug related to multiple multi-word searches. 
* Indexing default ontologies to use with the annotation tool with each image.

### Solr fields

* anatomy_default_ontologies - default ontology ides to be used when setting up the connection to OLS for term autosuggest in annotation tool.
* phenotype_default_ontologies - default ontology ides to be used when setting up the connection to OLS for term autosuggest in annotation tool.
* publication_name
* publication_url
* publication_details 

### Functionality Changes

**/getImages**
* anatomy field can now accept order/position parameters for multi-term query. It is now possible to query for images of heart or eye, but sort the eye images first. The syntax is described in the API docs, basically the position is specified with **^[position]**
* **-anatomy** parameter allows the users to exclude certain anatomy parts from the 

**/similar**
* A new method is exposed to help identify similar images to the current one. Similarity is based on phenotype annotations (highest weight), expression annotation (second) and anatomy annotations (last).

**/download**
* a download method is now exposed
* downloads detailed information about one image only or results for the search, with links tot he image
* in TSV format only

**submission API**
* a new parameter was added: *publish*. An annotation can now be saved without being made public through the search API. The annotation can be accessed through the ROI API. 


[Git branch v1.0.3](https://github.com/PhenoImageShare/PhenoImageShare/tree/v1.0.3/PhIS)

[Jira tickets closed in v1.0.3](https://www.ebi.ac.uk/panda/jira/issues/?jql=project%20%3D%20PHIS%20AND%20fixVersion%20%3D%201.0.3%20ORDER%20BY%20due%20ASC%2C%20priority%20DESC%2C%20created%20ASC)