Released Sept 13th, 2016

http://phenoimageshare.org/data/v1.0.3/rest/

Backward incompatibilities: None known. 

### General Changes
* Added new features to the API. 
* Some changes in indexing, added fields to Solr. 
* Documentation update for new methods.


### Functionality Changes

**/getAutosuggest** 

* no changes.

**/getImages**
* anatomy field can now accept order/position parameters for multi-term query. It is now possible to query for images of heart or eye, but sort the eye images first. The syntax is described in the API docs, basically the position is specified with **^[position]**
* **-anatomy** parameter allows the users to exclude certain anatomy parts from the 

**/similar**
* A new method is exposed to help identify similar images to the current one. Similarity is based on phenotype annotations (highest weight), expression annotation (second) and anatomy annotations (last).

**/download**
* a download method is now exposed
* downloads detailed information about one image only or results for the search, with links tot he image
* in TSV format only

[Git branch v1.0.3](https://github.com/PhenoImageShare/PhenoImageShare/tree/v1.0.3/PhIS)

[Jira tickets closed in v1.0.2](https://www.ebi.ac.uk/panda/jira/issues/?filter=12190&jql=project%20%3D%20PHIS%20AND%20fixVersion%20%3D%201.0.2%20AND%20status%20%3D%20Resolved%20AND%20assignee%20in%20(currentUser()))