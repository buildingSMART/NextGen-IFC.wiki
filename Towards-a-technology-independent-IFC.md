

## The future of the IFC schema
Currently, the data model of IFC is very closely related to the STEP modelling techniques. This makes it hard to represent IFC in different formats. The focus on optimization of file-based exchange has resulted in very advanced data modelling solutions. 
Using the STEP standard is the best choice to model the IFC schema when it is focused on file-based exchange.  The use of very advanced methodologies that are available in STEP, provides the opportunity for small file sizes and efficient file storage. 
The consequence of using these highly advanced techniques is that the schema becomes very complex. This complexity has numerous negative side-effects:
* The geometry kernel is too big to fully implement. There are many specific entities that increase the efficiency of storage, but only have a few use-cases.
* The structure has many dependencies in it. The final representation of entities is depending on the attributes of others (for example positioning of objects). The whole file needs to be analysed, with multiple dependencies, before the result of a single object can be derived.
* The use of advanced data modelling structures like ‘linked lists’, and ‘selects’ have little or no comparable equivalents in broadly used languages like UML and linked data standard RDF. Trying to mimic the IFC data types in languages like XML and JSON creates bespoke solutions that cannot be used with out of the box libraries. 
* The many advanced data modelling structures that are available provide a wide range of options for software vendors to build implementations. This creates different implementations in software that are not interoperable. The schema needs to be stricter and eliminate ambiguity.
* Many of the advanced structures in IFC have been proven to be too complex for software vendors to implement. The time that vendors need to implement IFC is too long, and for vendors that have lower commercial interest in supporting IFC the threshold becomes too high. This results in half-baked implementations that cause problems for end-users.

**To guarantee a future proof IFC, the schema needs to:**
1. become predictable and consistent (to become stricter and easier during implementation);
2. be based on methodologies that have an equivalent in multiple, modern computer interpretable languages like XML, RDF/OWL and JSON;
3. remove circular references and possibly add identifiers to entities that don’t have any now;
4. improve modularity to facilitate additional domains and extensions. 


Separating the conceptual schema of IFC from the modelling language and file format, will force the opportunity to eliminate complex modelling heritage. From a more generic base, different serialisations to STEP, XML, RDF, JSON(-LD) and binary formats can be generated efficiently. This will also open the possibilities for data modellers from other domains to contribute to the development of IFC. This creates a broader community that is scalable for future challenges. 
The clean-up needs to be sensible and reasonable. It is of vital importance to involve important stakeholders like the software vendors and other implementors. Depending on how thorough the clean-up of the schema will be, it could also influence the long-standing discussion about round tripping IFC.

## Please help!
This repository is the place to work on the mentioned challenges. 
Please suggest your improvements and fixes by starting an issue on: https://github.com/buildingSMART/NextGen-IFC/issues 
