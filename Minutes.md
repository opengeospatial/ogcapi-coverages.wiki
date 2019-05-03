# Minutes of various meetings

## Teleconference 20190426

### Agenda

* OGC API Coverages - https://github.com/opengeospatial/ogc_api_coverages

### Attendees

Amy, Chuck, Eugene, Paul, Peter, Stephan

### Minutes

* Chuck presents changes made to the GitHub repository
  * got rid of distracting stuff, e.g. removed OAPI-Common directory
  * requirements directory
    * is the only normative part
    * they are included in clause 7
  * examples directory
    * are important to see how the requirements are actually implemented
    * again included in clause 7
  * for the hackathon clause 7 is the most important one
  * anything not specific to coverages should probably be in [common](https://github.com/opengeospatial/oapi_common)
    * don't waste time on it
    * tie back to common via requirements class
  * everything needed for functional complete implementation should go in core, everything else in extensions
  * pattern for extensions
    * top level directory for each along OAPI-Coverages
  * naming convention will be in mail from Clemens soon, following ISO nomenclature
  * focus on getting requirements written
* Stephan introduces new wiki page capturing [decisions](decisions)
* We review some issues and try to close them
  * #2 - Resolution captured in [decisions](decisions) and closed
  * #15 - Newly introduced
  * #14, #13 - Discussed

### Actions

* Chuck: Write some notes about structure and next steps up in the wiki
* All: Review and contribute issues and requirements

### Recording

[GoToMeeting](https://transcripts.gotomeeting.com/?utm_source=transcriptReadyNotification&utm_medium=email#/s/545bb52f3e36903d49b1b90f4d16443e183dfbfe7d8e34ee0de56aaaf0b371ca)
