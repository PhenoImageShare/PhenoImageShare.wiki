June 9th, 2015

The main changes in this release are backend changes needed to allow the import of EMAGE data. Minor bug fixes and some Solr changes.

**Version REST APIs :** [http://beta.phenoimageshare.org/data/v0.0.7/rest/](http://beta.phenoimageshare.org/data/v0.0.7/rest/)

### REST methods changed
None

Backward incompatibilities : 0

### Functionality Changes
* All ontology ancestors are indexed and are applicable to search 
* Autosuggest works on ids too + ancestors are added to it
* Genomic location is available
* Added mutation type field (populated for WTSI and TRACER)
* Added facets for image_type, sample_type and host
* Submission API – fixed typo for deleteAnnotation method

### Backend changes
* Significant changes to the XSD schema, to accommodate EMAGE data.
* Changes in the import process
* Changes to building the autosuggest core
* Using Elk reasoner for ancestors
* Refactored exception handling for submission API


### Schema changes

**Added fields**

* **image_license** - Indexed only when applicable. If the field is not present it means the data/images are free to use with no restriction.
* **thumbnail_url** – to be used for image display on results page or any other place with thumbnails. This will hold the thumbnails although in this release it links to the same images.
* **imaging_method_freetext** – in version 0.0.5  only ontology terms were allowed
* **sample_preparation_freetext** – in version 0.0.5  only ontology terms were allowed 
* **visualisation_method_freetext** – in version 0.0.5  only ontology terms were allowed
* **mutation_type** – generic mutaton type
* **expressed_gf_mutation_type** – the mutation type for expression

**Changed fields:**

* **image_generated_by** -  multivalued (sued to be single valued)
* **imaging_method_label**, imaging_method_id – multivalued (used to be singlevalued) 
* **sample_preparation_id**, sample_preparation_label – multivalued (used to be single valued)
* **age** – to be used instead of  age_since_birth and embryonic_age

