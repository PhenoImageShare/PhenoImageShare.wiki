Released August 21st, 2015


[http://beta.phenoimageshare.org/data/v0.0.8/rest/](http://beta.phenoimageshare.org/data/v0.0.8/rest/)

## REST methods

* **/getImages** - Added parameters for genomic location search (position, startPosition, endPosition, chromosome, strand)
* **[/getDataReleases](http://beta.phenoimageshare.org/data/v0.0.8/rest/getDataReleases)** - Added. Method to access summary data about each release, starting at beta v0.0.8. No parameters.

Backward incompatibilities: none.

## Functionality Changes
* Added HGU IP to CORS
* MA terms are now indexed from MP associations
* Indexed gene closest to the mutation point for TRACER (request from UX). [Note] Some of these genes cam with an id but no label
* Updated to enterprise edition Neo4j
* Changed /idGenerator to return shorter ids
* Fixed all reported bugs on the query, autosuggest and submission endpoints

## Schema changes
New fields added (from UX): magnification_level, genome_assembly, background_strain, associated_publication

[Git branch: beta v0.0.8](https://github.com/PhenoImageShare/PhenoImageShare/tree/beta-v0.0.8/PhIS)

[Jira tickets sprint 0.0.8](https://www.ebi.ac.uk/panda/jira/issues/?jql=project%20%3D%20PHIS%20AND%20fixVersion%20%3D%200.0.8%20AND%20assignee%20in%20(currentUser()))