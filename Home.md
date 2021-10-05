Graphish-2 explores the use of Graph DB technology and its application to discovering connections within DFO using public data sources. Graphish-2 project works in cycles, looking at developing the following functionality in order:
1. Load departmental org chart data and show it as a graph.
2. Enrich above information with scientist's published research.
3. Add information about projects and people linked to them.

From logical data point of view, we are trying to link 
`people -> organizational structure -> organizational goals (hierarchy, from high-level to goals of branches/teams) -> goal execution -> results `

To present and link this information in a graph, we need the following data sources:
* People + organizational structure: GEDS
* Organizational goals
* Linking org goals to org structure
* Goal execution
* Linking goals to execution
* Results
* Linking results to execution

# Data sources reference
* GEDS information. Planning to use GC API store to query this public database (have to be logged in to access): https://ssc-spc.api.canada.ca/en/detail?api=GEDS-SAGE 
* DFO CSAS articles: https://www.isdm-gdsi.gc.ca/csas-sccs/applications/Publications/index-eng.asp
* List of funding programs:
* List of projects linked to funding projects:
> * BC Salmon Restoration Fund: 
https://www.dfo-mpo.gc.ca/fisheries-peches/initiatives/fish-fund-bc-fonds-peche-cb/projects-projets-eng.html
> * Ghost Gear Fund:
https://www.dfo-mpo.gc.ca/fisheries-peches/management-gestion/ghostgear-equipementfantome/program-programme/projects-projets-eng.html

* Structure of the department:
* IMTS newsletters

A draft schema (in progress):
https://drive.google.com/file/d/1n1BVScoKk0JQtQ1UVZ6yaDEFZHa-UOM-/view?usp=sharing
