This Wiki provides information about the RDF ontologies and models used in the Kerameikos.org id namespace (http://kerameikos.org/id/).

##ID naming convention
The ID should generally be a human readable string that follows the preferred English label. It should be lower case with whitespace replaced with the underscore '_' character. Any character allowable by HTTP URIs is acceptable. Do not use '?' or '#' in the ID. The ID should exclude the preceding 'The' for Periods, Persons, etc. E.g., 'berlin_painter', not 'the_berlin_painter'.

##Categories of Concepts
* Collection (ecrm:E78_Collection)
* Institution (ecrm:E40_Legal_Body)
* Material (ecrm:E57_Material)
* Organization (Workshop) (foaf:Organization)
* Period (ecrm:E4_Period)
* Person (foaf:Person)
* Production Place (kon:ProductionPlace)
* Shape (kon:Shape)
* Style (kon:Style)
* Technique (kon:Technique)
* Uncertainty (un:Uncertainty)
* Ware (kon:Ware)

##Properties
###Descriptive
* Preferred Label (skos:prefLabel): The preferred label for a concept for a given language. Limit one per language. English is required.
* Alternative Label (skos:altLabel): Optional alternative labels for a concept. Include as many as necessary.
* Definition (skos:definition): The definition of the concept. Limit one per language. English is required.
* Scope Note (skos:scopeNote): Information governing the scope and usage of a concept. This is unlikely to be used under normal circumstances.

###Linking
* Bibliographic Source (dcterms:source): Presently, this should be a URI to the Worldcat or JSTOR permalink. The Worldcat permalink is located at the top right of the page and follows the format [http://www.worldcat.org/oclc/1093987](http://www.worldcat.org/oclc/1093987). The JSTOR link is under "Article Stable URL" on the right side of the page, following the format [http://www.jstor.org/stable/3047700](http://www.jstor.org/stable/3047700).
* Exact Match (skos:exactMatch): An exactly matching concept in a different thesaurus system, such as a Getty AAT or Pleiades URI.
* Related Match (skos:relatedMatch): A vaguely related matching concept.
* Broader Concept (skos:broader): Identifies a broader category of concepts. Broader matches are in the same class as the current ID, except for Person, for which this property does not apply. For example, Squat Lekythos has a broader concept of Lekythos. This dictates that broader categories should be made first to expedite linking.


