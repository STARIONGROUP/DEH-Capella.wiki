The high-level data flow of the Digital Engineering Hub, is based on E-TM-10-25 Annex C2 and C3. The overall architecture foresees a Digital Engineering Hub based on the hub-and-spokes pattern for Domain Specific Tool (DST) integration. A DST is an application used to run some form of analysis or simulation  or do architecting with and exchange input/output with a Site Instance E-TM-10-25 source. The bi-directional exchange between the E-TM-10-25 source and the DST is taken care of by the DST Adapter. Capella is one of the DST's for which this software is an adapter. There are different types of DST Adapters, the Capella Adapter is a bridge adapter. A bridge adapter is a Stand-alone application that interacts with the DST using automation (e.g. COM Interop). 

Common principles of adapters are 
* Make use of an E-TM-10-25 SDK to provide the proper abstraction layer to interact with the E-TM-10-25 source, both in terms of Annex A (the meta-model) and Annex C.2 (the JSON REST API). 

* Make use of the ExternalIdentifierMap and IdCorrespondence classes from E-TM-10-25 Annex A to map and keep track of the mapping between instances in the E-TM-10-25 Source and the DST. 

* Make use of a DST/E-TM-10-25 MappingEngine and MappingRules which maps DST classes/types to E-TM-10-25 Annex A/B classes/types. 

* DST Model and E-TM-10-25 Model, which is part of an E-TM-10-25 SDK, loaders to load the data and have in-memory representations that can be operated and queried on. 

* Advanced UI to allow a user to visualize and navigate/browse the content of the DST and E-TM-10-25 models, view net exchange previews and allow selective transfer. 

Every E-TM-10-25 Iteration can store an ExternalIdentifierMap per DST that it interacts with. Each map contains the reference to the tool, version and the DST model. Furthermore, it has a set of 0 to many IdCorrespondence elements, each creating a link between any E-TM-10-25 Thing in that Iteration and a string reference to the any sort of identification of the externally mapped element. After the first exchange when the mapping was established during operation of the DST adapter, this mapping can be saved to the hub. Upon every consequent exchange, the adapter can check whether previously established mappings exist, and if they do, use them. If any mapping change due to the user’s action, they will be updated. These concepts establish the mechanism of instance mapping. 

Conceptual mapping is established inside the MappingRules component of the adapter itself. This provides the lookup mechanism of which E-TM-10-25 concept maps to the DST concept and vice versa, as well as how their properties are exchanged. 

The actual DST artifacts are only propagated to the hub only in the case of ISO 10303-242 (STEP 3D CAD) though the use of the E-TM-10-25 concept of DomainFileStore. 



Some applications allow for runtime interaction with the host application through some sort of open API.  An example of this would be a running server implementing a RESTful interface. The bridge adapter operates in a standalone fashion, but to some degree it relies on the runtime environment, or at least a running instance of the host DST. 

the UserInterface component houses the business logic to handle the loading, exploration as well as the diff viewpoints and all business logic associated with them. It interacts directly to the MappingEngine which processes the models. Notably, as a difference to other types of adapters, the plugin architecture lacks the CommonUserInterface component for the reasons described above. Externally, they interact with both the DST API as well as the E-TM-10-25 SDK, written in the language that is most appropriate for the type of plugin being implemented. 

