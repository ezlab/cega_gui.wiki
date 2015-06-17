# CEGA gui specs

## Header & footer
Same as odb

# Home page
### Right-side search panel
* 1. Selection of a clade (Vertebrata by default)
* 2. Selection of a Species (Human by default) by dropdown menu. 
Species list depends on clade level selection (based on JSON file with species names by clade)
* 3. Type in gene, position or element
Position must be of the style “XXX:[0-9]+-[0-9]+” such as chr1:21543545-116444217 and is queried directly to CEGA database
Element must be of the style “[0-9]+.[0-9]+” and result is one expanded row with this element
Gene/other text is parsed and queried to Ensembl giving position that is queried to CEGA (example gene hoxa1 )

#Result page
### Right-side search panel
Same as on home page
### Right panel filters
1. Length (slide bar with min and max from table)
2. Conservation score (slide bar with min and max from table)
3. Status: all / noncoding / intronic / intergenic
### Main panel 
Searched terms displayed: Position
Display table with expandable rows
Columns : 
* chrom
* start [sortable]
* end [sortable]
* length  (end - start)[sortable]
* conservation score [sortable]
* Status [sortable]
* Select box, all selected by default (Selection for download)

Rows highlights and expand when clicked on
More than 1 row can be expanded, scrollable table
#### Expanded element
Show element name (block.element)
Small table with
Species name, chrom, start, end
Display of alignment using on-purpose javascript libraries such as http://biojs.io/d/msa
Link to show all elements from the same synteny block, using SyntenyBlockQueryHandler
Image from this region from UCSC per element with link to UCSC

Download button: 
Mouse-over opens menu with drop-down selector: Bed / fasta / alignments 

# Download page
FTP with files.