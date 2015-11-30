Released November 27th, 2015


[http://www.phenoimageshare.org/data/v1.0.1/rest/](http://www.phenoimageshare.org/data/v1.0.1/rest/)

## REST methods

* **/getRois** - Added parameters: userId, userGroup, lastEditBefore, lastEditAfter, createdBefore, createdAfter

* **/getComplexAutosuggest** - New method to get autosuggest options with more info than the basic one. Plain autosuggest is still available at /getAutosuggest with no changes made. 

* **/getImages** - Added parameter: hostName.

Backward incompatibilities: The submission API is secured, so the authorization needs to be added to the header.

## Functionality Changes
* Secured submission API
* Indexed in Solr the user who created the annotation through the API and it's group as well as the creation and last edit dates for each ROI.
* Extended getROI method to provide more parameters.

## Schema changes
New fields added to rois core: user_owner, user_group, creation_date, edit_date (meaning last edit date)

[Git branch v1.0.1](https://github.com/PhenoImageShare/PhenoImageShare/tree/v1.0.1/PhIS)
