Released Dec 19th, 2016

http://phenoimageshare.org/data/v1.0.4/rest/

Backward incompatibilities: None known.

Bug fixes:
- Slow repository update on annotation creation or update. Solr was configured to manage this operations on its own, within a limit of 30s. Now forcing commits so they should happen close to instant.

Changes:
- More data to DR 1.0.4
- Added data submission documentation
- Added styling to Query API documentation http://www.phenoimageshare.org/data/v1.0.4/rest/
- Dynamic data release page based on existing data release API

[Jira tracker](https://www.ebi.ac.uk/panda/jira/browse/PHIS-455?jql=project%20%3D%20PHIS%20AND%20fixVersion%20%3D%201.0.4%20ORDER%20BY%20due%20ASC%2C%20priority%20DESC%2C%20created%20ASC)

