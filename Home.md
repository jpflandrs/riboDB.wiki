# The riboDB WebSite

## Aims
Ribosomal proteins are conserved proteins that are well suited for sequence comparison on large evolutionary scales (i.e.
from species to phyla).

Since our [initial publication](https://academic.oup.com/mbe/article/33/8/2170/2579323), riboDB is a database gathering high-quality sequences of 93 families of proteins linked to the structure and function of the ribosome of *Bacteria* and *Bacteria*. Note that due to the us1 domain (a conserved domain occurring in a wide range of RNA associated proteins) the us1 protein is absent.

This [ribodb web-site](https://ribodb.univ-lyon1.fr)  is the interface to query this database and get a relevant dataset adapted to specific phylogenomics studies.

## History
This site is a new version of the previous site "*RiboDB : a prokaryotic ribosomal components DataBase*" hosted at the same URL.

Using the new website is less difficult and safer, most choices are obvious. 

## Current status of the database

RiboDB is built two time a year. It contains the ribosomal proteins of Archaea and Bacteria.

For Bacteria the source of the genomes is NCBI RefSeq, except for genomes bearing a "species" level not found in RefSeq. For Archaea we select all the genomes available in NCBI RefSeq and GenBank.

From the [initial approach](https://academic.oup.com/mbe/article/33/8/2170/2579323), there has been evolutions to manage the heavy increase of available genomes. The new version of the riboDB construction program is written in pure [Julia](https://julialang.org) and this led to a 20x speeds-up of the construction process and reduction of the storage needs by 3. Building the DB is done by using our own HMM set. The candidate proteins are then submitted to a quality-control by using a MMSEQS clustering that include reference sequences manually selected. Sequences from a cluster where references are also found are validated. The sequences occuring twice or more in a genome are separated in the "multiples" category.

RiboDB currently contains also the rDNA if available in the genomes. In the common case of multiples operons only one rDNA is retained on the basis of its centrality.

***

** The riboDB DB (June 2026) contains data from 375493 genomes belonging to 204019 species : 180475 GTDB species 23544 NCBI species. 260070 génomes have a GTDB species name versus 115423 classic NCBI species name. There are 28554 Archaea: 19470 GTDB-driven names and 9084 classic NCBI species names. Note that the species name (and taxId) are taken from GTDB because the species are well defined but the taxonomy-hierarchy follows the NCBI because the GTDB hierarchy is often faulty by construction **

***
## Extraction or statistic

### Extraction

Uploading the Fasta sequences for huge queries may be long, very long. If you need 16S/23S/5S for all Bacteria, don't try and ask us via GitHub as the 1,299,286 sequences exceed the amount that the site accept technically.

From a query we will try to extract the ribosomal proteins and/or if needed the SSUrDNA.

#### Choosing the proteins families
R-prots are named according to BAN, BECKMANN, CATE _et al._ A new system for naming ribosomal proteins. Current opinion in structural biology, 2014, vol. 24, p. 165-169 **[Ban Lab website](https://bangroup.ethz.ch/research/nomenclature-of-ribosomal-proteins.html)**

The families are 
``["bTHX", "bl12", "bl17", "bl19", "bl20", "bl21", "bl25", "bl27", "bl28", "bl31", "bl32", "bl33", "bl34", "bl35", "bl36", "bl9", "bs16", "bs18", "bs20", "bs21", "bs6", "cs23", "ul1", "ul10", "ul11", "ul13", "ul14", "ul15", "ul16", "ul18", "ul2", "ul22", "ul23", "ul24", "ul29", "ul3", "ul30", "ul4", "ul5", "ul6", "us10", "us11", "us12", "us13", "us14", "us15", "us17", "us19", "us2", "us3", "us4", "us5", "us7", "us8", "us9", "al45", "al46", "al47", "el13", "el14", "el15", "el18", "el19", "el20", "el21", "el24", "el30", "el31", "el32", "el33", "el34", "el37", "el38", "el39", "el40", "el42", "el43", "el8", "es1", "es17", "es19", "es24", "es25", "es26", "es27", "es28", "es30", "es31", "es32", "es4", "es6", "es8", "p1p2"]``

The "*Universal*" are shared by _Bacteria_ and _Archaea_: 
``["ul1", "ul10", "ul11", "ul13", "ul14", "ul15", "ul16", "ul18", "ul2", "ul22", "ul23", "ul24", "ul29", "ul3", "ul30", "ul4", "ul5", "ul6", "us10", "us11", "us12", "us13", "us14", "us15", "us17", "us19", "us2", "us3", "us4", "us5", "us7", "us8", "us9"]``

_Bacteria_ may have "*Bacterial Specific*" families
``["bTHX", "bl12", "bl17", "bl19", "bl20", "bl21", "bl25", "bl27", "bl28", "bl31", "bl32", "bl33", "bl34", "bl35", "bl36", "bl9", "bs16", "bs18", "bs20", "bs21", "bs6", "cs23"]``

and _Archaea_ have "*Archaeal Specific*" families
``["al45", "al46", "al47", "el13", "el14", "el15", "el18", "el19", "el20", "el21", "el24", "el30", "el31", "el32", "el33", "el34", "el37", "el38", "el39", "el40", "el42", "el43", "el8", "es1", "es17", "es19", "es24", "es25", "es26", "es27", "es28", "es30", "es31", "es32", "es4", "es6", "es8", "p1p2"]``

Note that we applied the renaming of eL41 to eS32 [Ban Lab website](https://bangroup.ethz.ch/research/nomenclature-of-ribosomal-proteins.html). CS23 is a chloroplast small ribosomal subunit protein but also found in _Cyanobacteria_ so we maintain it in the list (this is not mentioned in the Ban's list).

If you are looking for Bacteria only, you need to select "*Universal*" and "*Bacterial Specific*" and if Archaea, "*Universal*" and "*Archaeal Specific*" families.

#### Selecting SSUrDNA (16S, 23S, 5S)

``["16SrDNA", "23SrDNA", "5SrDNA"]``

#### Selecting the quality-driven categories of the genomes

1) Reference or Representative genomes (as defined by the NCBI): high quality of the genomes and said to be a good exemple of the genomes of the species (#R).
2) Genomes corresponding to Type-Strains (#T), this qualification correspond to Type-stains of the species. But Type-stains may not be the best exemple for some species, and the quality of the genome is not guaranteed.
When a genome is said Representative _and_ belonging to a Type-Strain, this is the best we can have.
3) Genomes declared as complete ="#G". This are usually good quality genomes but the major advantage is the coverage of the whole genome.
4) Representative genomes following GTDB (#X)
Note that other quality tags occurs in the Fasta commentaries :
5) "#D" are genomes used in [GTDB](https://gtdb.ecogenomic.org)
5) "#E" are genomes used in [Ensembl! Bacteria](https://debug-eg.ensembl.org/index.html)
6) Scaffold ="S" and Contig = "U"

#### The QUERY

Any word of fragment of word *of equal or more than 4 letters* may be used as a query *followed by a space*
The query must be one-ligned ad separators are spaces (white spaces) like here:
``Esch Staphylococcus_aureus Methanohalo `` 
In this exemple we are looking for a given species ``Staphylococcus_aureus ``(mind the "_" inside the names) or fragments of the nomenclature. This is tricky :`Ènterobacter_ ` is "all the species of" but `Ènterobacter ` is much larger because of `Enterobacteriaceae `...

The query is possible with or within:

1) Species name : ``Methanohalophilus_euhalobius ``
2) NCBI "GCA" or "GCF" identifyer : ``GCF_004340645 ``
3) NCBI TaxId like ``51203``
4) Fragments of the nomenclature hierarchy : ``Archaea-Euryarchaeota-Methanomicrobia-Methanosarcinales-Methanosarcinaceae-Methanohalophilus ``
And ``Methanosarcinales`` is a valid option, but ``Methano `` is also valid.
Note that some research **must** include "-" : ``Burkholderia `` will also return ``Burkholderiaceae``, the solution is to  add the separator: ``Burkholderia- ``.

#### Submit 
The process being launched, the number of remaining family to treat is shown and the table is populating (you can expand it to more than 5 during the extraction). 
A summary appears at the end of the extraction.

#### Download the extracted sequences 
Note that the extracted sequences may not conserved more than 30 minutes.
** The download is done by family, so multiple download events are occurring ! Beware that your browser accept this (or modify the settings accordingly)**
The zipped directory (one for each family) is something like ``_home_gallica_riboDBGH_public_utilisateurs_task_1780611442316_XOW9bN9W_us5.tar.gz`` and when unzipped you get a directory ``us5`` with all the extracted sequences in 4 files 👍 

1) protein sequences like ``us10_prot_uniques.fasta``, ``us10_prot_multiples.fasta``
2) nucleic sequences like ``us10_nuc_uniques.fasta``, ``us10_nuc_multiples.fasta``

##### uniques vs multiples
The explaination is straightforward: when only one protein is found in a genome, it is classified as "unique" and if more than one is is put in the "multiples" category. Multiples may be paralogues, duplicated etc. No check is done.

##### the special case of rDNA
each family sub-directory has only one files (``...nuc_uniques.fasta``) even if there are multiple operons.

##### the riboDB fasta

Typically:
``BEGIN COMMENTARY \n SEQUENCE`` ``BEGIN``is ``>``
``>Escherichia_coli|ATCC11775#D#X#T#G~GCF_003697165.2~EAS44_RS02860~[435949..436770]~562~11=Bacteria~Pseudomonadota~Gammaproteobacteria~Enterobacterales~Enterobacteriaceae~Escherichia~Escherichia_coli
MAVVKCKPTSPGRRHVVKVVNPELHKGKPFAPLLEKNSKSGGRNNNGRITTRHIGGGHKQAYRIVDFKRNKDGIPAVVERLEYDPNRSANIALVLYKDGERRYILAPKGLKAGDQIQSGVDAAIKPGNTLPMRNIPVGSTVHNVEMKPGKGGQLARSAGTYVQIVARDGAYVTLRLRSGEMRKVEADCRATLGEVGNAEHMLRVLGKAGAARWRGVRPTVRGTAMNPVDHPHGGGEGRNFGKHPVTPWGVQTKGKKTRSNKRTDKFIVRRRSK*
``
Here within the COMMENTARY line:

1) ``Escherichia_coli`` : Species name (``Genus_species`` [``_subsp._subspecies`` or ``_pv._pathovar`` or ``_bv._biovar``])
2) ``ATCC11775`` : Strain identifyer (collection...)
3) ``D#X#T#G``: #quality#quality... the declared quality of the genomes are X (GTDBreference), T (type-strain), D (in GTDB), G (complete genome)
4) ``GCF_003697165.2`` : NCBI unique Id for the genome
5) ``EAS44_RS02860`` : Locus and version or contig Id and version.
6) ``[435949..436770]``: Position in the genome (or in contig, C means complementary)
7) ``562``: NCBI taxId (GTDB taxId looks like ``F036227325``)
8) ``11`` :genetic code
9) ``Bacteria~Pseudomonadota~Gammaproteobacteria~Enterobacterales~Enterobacteriaceae~Escherichia~Escherichia_coli``: Lineage_report (simplified) = Domain-Phylum-Class-Order-Family-Genus

### Statistics (temporary suspended)

In fact the use is similar, but instead to extract the sequences the output is a statistics of the number of selected targets for each genome found. The presence-absence matrix as a (potentially _HUGE_) .csv file is available, download it !
But these data may be different of the __biological__ reality: the matrix content is heavily depending on the sequencing/assembly/annotation process and the marginally on the RiboDB construction process despite our efforts. 