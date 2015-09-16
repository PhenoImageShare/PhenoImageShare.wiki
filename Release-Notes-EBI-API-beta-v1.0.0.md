# Released September 16th, 2015

http://beta.phenoimageshare.org/data/v1.0.0/rest/

*Release candidate for live 1.0.0.*

Backward incompatibilities: none.

### Functionality Changes

Bug fixes.
Removed methods which have been deprecated for more than 3 releases.
Simplified representation of developmental stages, now using UBERON.

### New fields added : 

*stage_facet* - to be used only for facet display of developmental stages (instead of "stage"). All other uses of the field stage should remain unchanged, such as query parameter or display on details page.