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
* [Preferred Label (skos:prefLabel)](http://www.w3.org/2009/08/skos-reference/skos.html#prefLabel): The preferred label for a concept for a given language. Limit one per language. English is required.
* [Alternative Label (skos:altLabel)](http://www.w3.org/2009/08/skos-reference/skos.html#altLabel): Optional alternative labels for a concept. Include as many as necessary.
* [Definition (skos:definition)](http://www.w3.org/2009/08/skos-reference/skos.html#definition): The definition of the concept. Limit one per language. English is required.
* [Scope Note (skos:scopeNote)](http://www.w3.org/2009/08/skos-reference/skos.html#scopeNote): Information governing the scope and usage of a concept. This is unlikely to be used under normal circumstances.

###Linking
* [Bibliographic Source (dcterms:source)](http://purl.org/dc/terms/source): Presently, this should be a URI to the Worldcat or JSTOR permalink. The Worldcat permalink is located at the top right of the page and follows the format [http://www.worldcat.org/oclc/1093987](http://www.worldcat.org/oclc/1093987). The JSTOR link is under "Article Stable URL" on the right side of the page, following the format [http://www.jstor.org/stable/3047700](http://www.jstor.org/stable/3047700).
* [Exact Match (skos:exactMatch)](http://www.w3.org/2009/08/skos-reference/skos.html#exactMatch): An exactly matching concept in a different thesaurus system, such as a Getty AAT or Pleiades URI.
* [Related Match (skos:relatedMatch)](http://www.w3.org/2009/08/skos-reference/skos.html#relatedMatch): A vaguely related matching concept.
* [Broader Concept (skos:broader)](http://www.w3.org/2009/08/skos-reference/skos.html#broader): Identifies a broader category of concepts. Broader matches are in the same class as the current ID, except for Person, for which this property does not apply. For example, Squat Lekythos has a broader concept of Lekythos. This dictates that broader categories should be made first to expedite linking.
* [Related Web Page (rdfs:seeAlso)](http://www.w3.org/TR/rdf-schema/#ch_seealso): This is a generic web page (not a concept in another thesaurus) that provides information about the resource. For example, [http://www.beazley.ox.ac.uk/dictionary/Dict/ASP/dictionarybody.asp?name=Red-figure](http://www.beazley.ox.ac.uk/dictionary/Dict/ASP/dictionarybody.asp?name=Red-figure) is a web page about Red-figure pottery on the Beazley Archive site.

##Interlinking
The strength of Kerameikos is that is can serve as a bridge between different thesaurus systems to facilitate interoperability. The following systems have some level of support:

* [DBpedia](http://dbpedia.org/): DBpedia is a linked data representation of Wikipedia. There is no lookup mechanism for DBpedia. The format of the URI is 'http://dbpedia.org/resource/Ephesus', where the portion after resource/ is the wikipedia article ID. If the concept contains a skos:exactMatch for a DBpedia URI, you can import labels by using the right sidebar. **Note:** DBpedia goes down a lot.
* [Getty Art and Architecture Thesaurus](http://vocab.getty.edu/aat/): The Getty AAT lookup mechanism is active for a variety of categories of IDs: material, period, shape, style, technique, and ware. Be certain to evaluate the Getty descriptions carefully and select Exact Match or Related Match where applicable.
* [Getty Thesaurus of Geographic Names](http://vocab.getty.edu/tgn/): The Getty TGN lookup is active for Production Place.
* [Getty Union List of Artist Names]: The Getty ULAN is not available in LOD. Please look names up [here](http://www.getty.edu/research/tools/vocabularies/ulan/) and then insert them with the following format: http://vocab.getty.edu/ulan/{{ID}}
* [Pleiades Gazetteer of Ancient Places](http://pleiades.stoa.org): Pleiades is active for Production Place. A match will be inserted under Exact Match. **Note:** The response time from Pleiades is rather slow, and the place name may conform to the Barrington Atlas (Latinized rather than Anglicized spelling: Athenae rather than Athens).
* [Virtual International Authority File](http://viaf.org): VIAF is a library oriented project to aggregate bibliographic authorities (authors, subjects) from the major international libraries. A number of painters and potters will be in the system due to the BnF, Getty, and DNB. However, there may be duplicate URIs for the same person. The VIAF lookup mechanism allows the selection of multiple checkboxes, and each will be imported into the concept as exact matches. Where applicable, the system will extract DNB, BnF, or DBpedia URIs directly from VIAF. One may have to use VIAF's interface for further context in the event of ambiguity between painters and potters, e.g., a search for Nikosthenes.
* [Lexicon of Greek Personal Names](http://www.lgpn.ox.ac.uk/): Lookups of LGPN are useful for named painters and potters. The query mechanism is somewhat complicated, all in Greek, and so browsing through [names](http://clas-lgpn2.classics.ox.ac.uk/name) by letter is probably easiest. The format of the permanent URI is http://www.lgpn.ox.ac.uk/id/V2-21738. 
* [British Museum](http://collection.britishmuseum.org/): A BM lookup mechanism has been implemented, but not fully tested, for most categories of concepts.



