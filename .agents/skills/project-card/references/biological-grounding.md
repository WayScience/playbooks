# Biological grounding: links and identifiers

Every biological or material entity the card names gets a verified link, inline in the cell that names it.
The aim is grounding: a reader (or a tool) can tell exactly which disease, cell type, tissue, phenotype, process, reagent, instrument and plate the project means.
This is about the card's structure, not any one project: walk the card section by section and ground each field.

## Field to identifier map

| Card field                                                   | What to link                                                            | Resource (ID prefix)                                        |
| ------------------------------------------------------------ | ----------------------------------------------------------------------- | ----------------------------------------------------------- |
| Disease / condition (1, 2, 3.3)                              | the disease or disease subtype the project claims                       | MONDO (`MONDO:`)                                            |
| Phenotype / clinical or tissue finding (3.3 relevance notes) | a finding the project actually studies, such as fibrosis or hypertrophy | Human Phenotype Ontology (`HP:`)                            |
| Biological process or cell state (relevance notes, aims)     | the process the assay probes, such as activation or differentiation     | Gene Ontology biological process (`GO:`)                    |
| Cell type                                                    | the cell type                                                           | Cell Ontology (`CL:`)                                       |
| Cell line                                                    | the line, for lines (not primary cells)                                 | Cellosaurus (`RRID:CVCL_`)                                  |
| Tissue / organ / region                                      | where cells come from                                                   | UBERON (`UBERON:`)                                          |
| Species                                                      | the organism                                                            | NCBI Taxonomy (`NCBITaxon:`)                                |
| Marker genes / proteins                                      | markers named in the design                                             | HGNC or UniProt                                             |
| Stains, dyes, compounds, treatments                          | the chemical or the dye class                                           | ChEBI (`CHEBI:`), or MeSH for biologics and lectins         |
| Kit / reagent product                                        | the product                                                             | vendor part number plus datasheet PDF                       |
| Instrument                                                   | the instrument model                                                    | RRID (`RRID:SCR_`) plus a technique class from OBI (`OBI:`) |
| Plate / labware                                              | the plate class                                                         | OBI class plus the vendor datasheet                         |
| Assay / method                                               | the method paper                                                        | PubMed or DOI link                                          |
| Software / tools                                             | the tool                                                                | repository URL or RRID                                      |
| Related publications, funder                                 | the paper, the funder                                                   | PubMed or DOI; funder website                               |

One ontology per kind of thing: MONDO is diseases only, so a cell type is CL, a process is GO, a finding is HP.
Do not force an entity into the wrong ontology to have a link.

## Choosing the term

- Link the most specific term the project actually claims.
  Do not link a phenotype, process or disease the project does not study just because it is nearby.
- When the project's disease is a subtype with no term, link the parent term and say so in the cell.
- Proprietary reagents (named stains, kits) usually have no public identifier.
  Link the dye class (ChEBI/MeSH) where one exists, say that the class link is not the product, and give the vendor part number; otherwise state that there is no public identifier.
- Generic terms that recur across imaging cards: human `NCBITaxon:9606`, confocal microscope `OBI:0001079`, microtiter plate `OBI:0000192`.
  Cell Painting stain classes: Hoechst 33342 `CHEBI:51232`, phalloidin `CHEBI:8040`, concanavalin A `CHEBI:232423`, wheat germ agglutinin MeSH `D014909`.
  Re-verify before reuse.

## Looking a term up

Never write an ID from memory.

1. Search the EBI Ontology Lookup Service: `https://www.ebi.ac.uk/ols4/api/search?q=<term>&ontology=<mondo|hp|go|cl|uberon|chebi|obi>&rows=6&fieldList=obo_id,label,ontology_name` (add `&exact=true` for exact labels).
1. Confirm the label and definition match what the project means: `https://www.ebi.ac.uk/ols4/api/ontologies/<ont>/terms?iri=<url-encoded PURL>` and read `label` and `description`.
   Search hits are often near-misses (a drug-exposure term for a disease query, a gene-specific syndrome for a generic one).
1. Check the link returns 200 with `curl -sL -o /dev/null -w "%{http_code}" -A "Mozilla/5.0" <url>`.
1. Instruments: find the RRID by web search (`<instrument name> RRID`), then verify with `https://scicrunch.org/resolver/RRID:SCR_xxxxxx.json` (the JSON shows the resource name).
   Check the model: a vendor's base and Plus models usually have different RRIDs, so match the model the protocol names and raise a mismatch with the acquisition metadata as an open question.
1. Papers: PubMed or DOI; for a preprint verify the PMID with `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esummary.fcgi?db=pubmed&id=<pmid>&retmode=json`.

## Link form

- Write `[label (PREFIX:id)](url)` inline in the cell; keep it to one sentence or clause per cell.
- Do not link `purl.obolibrary.org` or OLS pages in the card.
  The PURLs redirect to OLS, and OLS has outages (HTTP 500 on every page) that break every link at once; HP, GO and BAO PURLs also return 403 or 404.
  Link Ontobee instead: `https://ontobee.org/ontology/<PREFIX>?iri=http://purl.obolibrary.org/obo/<PREFIX>_<id>`.
  Ontobee returns 200 for unknown IDs too, so check that the page body contains the expected label.
  Use OLS only for lookups while writing, and re-run the link check on the finished card.
- Vendor product pages often return 403 to scripts (bot blocking) even when valid: prefer a datasheet PDF that returns 200, and tell the user which links could not be checked.

## Checking the card

After writing, list every `PREFIX:id` in the card, confirm each appears in a verified lookup from this session, and grep for entities named without a link (disease, cell type, tissue, species, stains, instrument, plate, kit, assay paper).
When a term is not found, leave the entity unlinked and add a short TBD instead of guessing.
