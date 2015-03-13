**March 13th, 2015**

This release is the result of a short 1-week sprint to fix some bugs and add minor functionality for the open beta release planned at the end of the month.

**REST API affected** : http://ves-ebi-d2.ebi.ac.uk:8110/data/rest/

**Version REST APIs** : http://ves-ebi-d2.ebi.ac.uk:8110/data/v0.0.5/rest/ *

###REST methods changed
**/getAutosuggest**

Parameters added : 6 (green)

Deprecate candidate parameters : 3 (gray)

Backward incompatibilities : 0

###Functionality Changes

* Added typed autosuggest for anatomy
* Rest of typed autosuggest moved to new method
* Added filter options for autosuggest i.e. autosuggest terms relevant for expression images alone
* Default autosuggest should have less to none duplication now
* Default multi-word search now includes sample type
* New facet: imageGeneratedBy

###Backend Changes

* Solrj indexer for autosuggest core (instead of temp DIH one)
* Autosuggest schema changed, is now term centric not image document centric

Indexing and query time improved considerably after above mentioned changes. Also autosuggest core will scale much better now.

###Schema changes
None relevant to the UI/IQS.

[Jira](https://www.ebi.ac.uk/panda/jira/issues/?jql=project%20%3D%20PHIS%20AND%20fixVersion%20%3D%200.0.5)
