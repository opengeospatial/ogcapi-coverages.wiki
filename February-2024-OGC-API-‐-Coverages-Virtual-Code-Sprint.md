The Open Geospatial Consortium (OGC) invites developers to the 2024 OGC API – Coverages Virtual Code Sprint to be held February 13-15, 2024, on GoToMeeting and [Discord](https://discord.gg/3uyaZZuXr3). Registration for the code sprint is free and open to the public. Please add your name to [this wiki page](https://github.com/opengeospatial/ogcapi-coverages/wiki/February-2024-OGC-API-%E2%80%90-Coverages-Virtual-Code-Sprint#registration).

The Sprint will focus on refining the OGC API – Coverages candidate Standard.

The [OGC API – Coverages Standard](https://ogcapi.ogc.org/coverages/) supports the efficient retrieval of spatiotemporal data subsets for a given time, area and/or resolution of interest by clients through a Web API. Typically, this data is returned in a gridded format such as netCDF, GeoTIFF, CoverageJSON or CIS JSON, although this also extends to other coverage data types such as point clouds, for example in LAS/LASZip format. Additionally, the candidate Standard includes support for coverage tiles and listing and retrieving data and metadata for individual scenes making up the coverage.

Example types of a coverage, sometimes called a GeoDataCube, include weather and climate datasets, Earth Observation time series, static environmental data such as digital elevation models, land cover classification and point clouds obtained from LiDAR capture or photogrammetry.

In recent OGC activities, the development of a proposed  GeoDataCube API Standard leverages OGC API – Coverages as a Core foundation for data access.

An OGC Sprint is a collaborative and inclusive event driven by innovative and rapid programming with minimal process and organization constraints to support the development of new applications and candidate standards.

During the virtual code sprint, there will be an opportunity for joint discussion with all participants on the goals and objectives of the event, as well as the final briefing of findings and opinions of the participants. However, the majority of the time will be spent in collaboration between participants in active coding. The virtual code sprint will mainly run from 8:00 am to 6:30 pm US Eastern Time each day.

To learn more about how the family of OGC API Standards work together to provide modular "building blocks for location" that address both simple and the most complex use-cases, visit [ogcapi.org](https://www.ogcapi.org/). The Sprint will take place on GoToMeeting and the [OGC events Discord server](https://discord.gg/3uyaZZuXr3) from 8:00am to 6:30pm (US Eastern) each day from February 13-15, 2024.

# Objectives

The overarching objective of the sprint is to get the draft ready for review by the OAB and a following public comment period.

- Address remaining [open issues](https://github.com/opengeospatial/ogcapi-coverages/projects/1) for OGC API - Coverages - Part 1: Core
- Perform Technology Integration Experiments between [Client](https://github.com/opengeospatial/ogcapi-coverages/blob/master/implementations.adoc#clients) and [Server implementations](https://github.com/opengeospatial/ogcapi-coverages/blob/master/implementations.adoc#services)
   - Server implementations are encouraged to support at minimum the [Core](https://docs.ogc.org/DRAFTS/19-087.html#rc-core), [Subsetting](https://docs.ogc.org/DRAFTS/19-087.html#rc-subsetting), [Scaling](https://docs.ogc.org/DRAFTS/19-087.html#rc-scaling) and [Field Selection](https://docs.ogc.org/DRAFTS/19-087.html#rc-fieldselection) requirement classes
- Validate the latest Candidate Standard [draft document](https://docs.ogc.org/DRAFTS/19-087.html) against implementations
- Experiment with the [CRS](https://docs.ogc.org/DRAFTS/19-087.html#rc-crs), [Coverage Tiles](https://docs.ogc.org/DRAFTS/19-087.html#rc-coverage-tiles) and [Scenes](https://docs.ogc.org/DRAFTS/19-087.html#rc-scenes) requirement classes in particular
- Experiment with [different encodings](https://docs.ogc.org/DRAFTS/19-087.html#encodings-section) (the candidate Standard defines conformance classes for some specific encodings, but implementations can support any other encoding)

Please share your own plans for the sprint in [this issue](https://github.com/opengeospatial/ogcapi-coverages/issues/179).

# Agenda

NOTE: Additional discussion items on specific topics may be added during the sprint within the _Practical work_ sessions

| Time (EDT) | Item |
|--- | --- |
| **Tuesday, February 13th, 2024** | **Day 1** |
| 8:00 - 9:00 | Opening Session: Overview of the candidate Standard and Objectives of the Sprint
| 9:00 - 13:00 | Practical work
| 13:00 - 13:30 | Catch-up Plenary
| 13:30 - 17:30 | Practical work
| 17:30 - 18:30 | Daily brief back

| Time (EDT) | Item |
|--- | --- |
| **Wednesday, February 14th, 2024** | **Day 2** |
| 8:00 - 9:00 | Daily stand up session
| 9:00 - 13:00 | Practical work
| 13:00 - 13:30 | Catch-up Plenary
| 13:30 - 17:30 | Practical work
| 17:30 - 18:30 | Daily brief back

| Time (EDT) | Item |
|--- | --- |
| **Thursday, February 15th, 2024** | **Day 3** |
| 8:00 - 9:00 | Daily stand up session
| 9:00 - 13:00 | Practical work
| 13:00 - 13:30 | Catch-up Plenary
| 13:30 - 17:00 | Practical work
| 17:00 - 18:30 | Final demonstrations and wrap-up

# Registration

Please add your name below if you plan to participate:

| Name | Organization | GitHub handle |
|---   | ---          | --- |
|   Glenn Laughlin | [pelagis.io](https://pelagis.io/)  |     |
|   Jerome St-Louis | [Ecere](http://ecere.ca) | [@jerstlouis](https://github.com/jerstlouis)    |
|   Gobe Hobona | [OGC](https://ogc.org/)  |  [@ghobona](https://github.com/ghobona)   |
|   Patrick Dion | [Ecere](http://ecere.ca) | [@pcdion](https://github.com/pcdion)    |
|   Joan Masó | [CREAF](https://www.creaf.cat/) | [@joanma747](https://github.com/joanma747) |
|    Núria Julià | [CREAF](https://www.creaf.cat/) | [@NuriaJulia](https://github.com/NuriaJulia) |
|    Joana Simoes | [OGC](https://ogc.org/) | [@doublebyte1](https://github.com/doublebyte1) |
| Patricia Perelló | CNIG ||
| Add yourself here | | |

Additional steps for Discord server registration (for chat discussions and additional break-out rooms):

- Get an account on discord (if you do not already have one) at https://discord.com
- Join the [OGC events Discord server](https://discord.gg/3uyaZZuXr3)
- Send @doublebyte a DM on discord, asking to be checked-in
