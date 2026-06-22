After 2025, DAILP amended and expanded existing metadata structures to support data stewardship, long-term preservation, and ease of discovery. The addition of fields such as _Contributors_, _Format_, and _Language_ bolster descriptive metadata across current collections, while _Keywords_, _Subject Headings_, and _Spatial Coverages_ support community-oriented findability and thematic organization. Updates adhere to [Dublin Core Metadata Terms (DCMT)](https://www.dublincore.org/specifications/dublin-core/usageguide/), such as the recommended addition of _Creator_. 

These preliminary revisions reflect DAILP’s commitment to sustainable and community-informed metadata practices. The changes are as follows:

* **Title**
* **Collection:** which Edited Collection the resource is a part of.
* **Date Created:** date that the original, physical resource was created.
* **Document Type:** identifies the nature and content of the resource, helping distinguish what kind of material it is.
  * **Type Examples:** collection, dataset, event, image, interactive resource, model, party, physical object, place, service, software, sound, and text. 
* **Format:** describes a resource’s file format, medium, or dimensions.
* **Creator:** entity responsible for making the resource.
* **Contributors:** names and roles of each person who contributed to the document.
  * **Examples:** creator/author, translator, annotator, collector, etc.
* **Keywords:** supports discoverability and findability using a controlled vocabulary that reflects Indigenous knowledge practices and aligns with ways of describing and relating to materials.
* **Subject Headings:** terms from a controlled vocabulary that describe a resource’s subject matter.
* **Language:** describes which language(s) a document was written in.
* **Spatial Coverage:** describes the geographical and/or the temporal scope of the resource, which includes the location, creek names, plant names, date, time period, and/or jurisdiction that appear in the story. 
* **Citation:** provides information about a document’s source (APA format), including a stable DOI (Digital Object Identifier). 

Desired features to be implemented in later phases of work include:

* **Dialect:** describes what particular dialect(s) a document is written in.
* **Writing System:** not a current part of the DAILP project, but may be added at the request of a community in future work to describe the details of a document’s orthography (e.g. writing system, script).
* **Traditional Knowledge (TK) Labels:** each team or DAILP site should select their own TK categories to include keywords that will be important and useful to the specific community members using their site. 

# Editing Metadata

Only users with a role of Editor or Administrator are able to directly edit metadata tags, such as keywords. Editors and Administrators can also add new options to the drop-down vocabulary for Spatial Coverage and Subject Headings. 

Programmers should allow for community access to titling of keywords and knowledge to enable such collective knowledge sharing processes on the site.

# Metadata History

Prior to 2025, metadata fields including the following information and were structured in this order: 

* **Document ID:** DAILP-defined unique identifier for this document.
* **Genre**
* **Source Text**
* **Title**
* **Page # in Source Text:** the number of the page this document starts with, within a larger source (like the Willie Jumper stories). If uncertain, use 1.
* **Page Count:** total number of pages contained within a document.
* **Translation Document ID:** identifier of a Google Doc containing the translation, pulled from the share url of that document.
* **Image Source:** a shorthand identifier for a source repository. Current possible values: beinecke, dailp.
* **Image OIDs:** the IIIF OID for each page within the source repository, where each column corresponds to a page.
* **Date:** date-time in ISO format like YYYY-MM-DD hh:mm:ss that indicates when this document was created.
* **Contributor Names:** names of each contributor to the document, whether as creator/author, translator, annotator, collector, etc. Each name goes in a column.
* **Contributor Role:** short description of the person above's role in the document, i.e. Annotator. The role should match with the person name in the same column one row above.
* **Source Attribution:** where this manuscript was sourced from, i.e. Beinecke Rare Book & Manuscript Library.
* **Source Attribution Link:** a link to the organization or specific record this document was sourced from. Each entry should correspond with the source just above it.