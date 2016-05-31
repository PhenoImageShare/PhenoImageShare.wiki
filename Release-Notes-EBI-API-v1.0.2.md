# Released ???
http://phenoimageshare.org/data/v1.0.2/rest/

Backward incompatibilities: http connections to the submission API are not accepted any more. HTTPS required. 

### General Changes
* Updated libs: apache commons, OWL API, OWL Tools
* Removed Solr header with information about the query from the API response. 
* Documentation update & styling for /rest, excluding /submission and /generateIds.


### Functionality Changes

**/getAutosuggest** 

* Apply selected filters. The functionality has been exposed a while ago but there were some bugs. Please use it. Parameters available for all filters/facets currently exposed on the UI
* Fixed bug (returning allel name as gene, due to wrong response type)

**/getImages**
* Improved behaviour of multi-word queries
* Added parameters for last ROI edit date and last ROI creation date

**/getDataReleases**
* Added date field to the JSON, so we can inform users on the date of the release. EXPORT_DATE for individual DB exports and RELEASE_DATE for the actual release date. Please use them as they will be much more informative to the users. 


**/getRois**
* added parameter for remaining filter (host_name) 


### New fields added : 


[Git branch v1.0.2](https://github.com/PhenoImageShare/PhenoImageShare/tree/v1.0.2/PhIS)

[Jira tickets closed in v1.0.2](https://www.ebi.ac.uk/panda/jira/issues/?filter=12190&jql=project%20%3D%20PHIS%20AND%20fixVersion%20%3D%201.0.2%20AND%20status%20%3D%20Resolved%20AND%20assignee%20in%20(currentUser()))