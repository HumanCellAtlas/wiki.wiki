The DCP is primarily composed of four key components:
1. An ingestion component by which data wranglers can upload data to the DCP.
2. A data storage system by which data is stored in multiple cloud-based stores and offers the capability for clients to request for a subset of the data.
3. A "secondary analysis pipeline" system that automatically runs various algorithms on the ingested data and stores it back into the data store in order for clients of the HCA to easily access processed data.
4. A "portal" system by which HCA clients can interact with the data by running even more downstream pipelines, visualizing the data, or simply fetching the required data.

These four components are further broken down into what are called "boxes" in the DCP. Today we have teams that work on Upload, Ingest, Metadata, Data Storage System (DSS), Matrix Service, Query Service, and Secondary Analysis. Check out each of the respective components' wiki to learn more and access their design documents!

## DCP-Wide Documents
The DCP adheres to an RFC process by which features involving the entire system are hashed out and approved for implementation. As of September 2018, all RFCs live in the dcp-community Github repository of the HumanCellAtlas organization [here](https://github.com/HumanCellAtlas/dcp-community/tree/master/rfcs).

Each of the sub-components of the DCP also is associated with charter which designates the scope of the components. These charters are also versioned and stored in the HumanCellAtlas dcp-community repo [here](https://github.com/HumanCellAtlas/dcp-community/tree/master/charters).

### DCP-Wide Design Documents
* [DCP Help Desk](https://docs.google.com/document/d/1aRmjj_cWdb_7boSmNucOX0rm0wszYf7Fn9FOMaXev6M/edit#heading=h.kcfh6rbnp548)
* [DCP Architecture V2](https://docs.google.com/document/d/1HpN82JeJi1bQPGWnm0tkqhrOiW_wHywXX0JO7Oeg2IY/edit#heading=h.pn8cd6i8iyek)

### Component Wikis
Each component is usually associated with a color though the HCA as a whole is moving towards not using the colors to discuss the component.

* [Data Storage System (sometimes known as Blue Box)](https://github.com/HumanCellAtlas/data-store/wiki)
  * Recent (May 2019) DSS Architecture [Presentation](https://docs.google.com/presentation/d/1goMV-1Ux1zuC0fvmvwByLc_pkyg9XtebmW69ANu5J74/edit#slide=id.p)
* [Upload Service (sometimes known as Purple Box)](https://github.com/HumanCellAtlas/upload-service/blob/master/README.md)
* [Matrix Service](https://github.com/HumanCellAtlas/matrix-service)
* Ingestion Service (sometimes known as Purple Box)
  * Recent (May 2019) Ingest Architecture [Presentation](https://docs.google.com/presentation/d/1AG9Bh4_IZVapU4lw8mCnWYtxqXH325qqLPQJZLF1s9A/edit#slide=id.p)