# Solanum lycopersicum (tomato)

ENA assembly accession: [GCA_000188115.2](http://www.ebi.ac.uk/ena/data/view/GCA_000188115.2)

Name: SL2.50

Title: Solyc2.50

Chromosomes: CM001064.2 - CM001075.2

DDBJ/EMBL/GenBank accession: [AEKE00000000.2](http://www.ncbi.nlm.nih.gov/nuccore/AEKE00000000.2)

[EnsemblPlants](http://plants.ensembl.org/Solanum_lycopersicum/Info/Annotation) Assembly: SL2.50, INSDC Assembly GCA_000188115.2 Oct 2014

Database version: 84.250

Data source: ITGSP (International Tomato Genome Sequencing Project)

Genebuild version: 2014-10-EnsemblPlants

Genebuild method: Generated from ENA annotation

Coding genes: 33837

SGN tomato choromosomes

`grep "##sequence-region" ITAG2.4_gene_models.gff3`

`##sequence-region SL2.50ch00 1 21805821`

`##sequence-region SL2.50ch01 1 98543444`

`##sequence-region SL2.50ch02 1 55340444`

`##sequence-region SL2.50ch03 1 70787664`

`##sequence-region SL2.50ch04 1 66470942`

`##sequence-region SL2.50ch05 1 65875088`

`##sequence-region SL2.50ch06 1 49751636`

`##sequence-region SL2.50ch07 1 68045021`

`##sequence-region SL2.50ch08 1 65866657`

`##sequence-region SL2.50ch09 1 72389422`

`##sequence-region SL2.50ch10 1 65509773`

`##sequence-region SL2.50ch11 1 56302525`

`##sequence-region SL2.50ch12 1 67145203`

SL2.50ch00	None (unmapped scaffolds or pseudomolecule)

SL2.50ch01	http://www.ebi.ac.uk/ena/data/view/CM001064.2

SL2.50ch02	http://www.ebi.ac.uk/ena/data/view/CM001065.2

SL2.50ch03	http://www.ebi.ac.uk/ena/data/view/CM001066.2

SL2.50ch04	http://www.ebi.ac.uk/ena/data/view/CM001067.2

SL2.50ch05	http://www.ebi.ac.uk/ena/data/view/CM001068.2

SL2.50ch06	http://www.ebi.ac.uk/ena/data/view/CM001069.2

SL2.50ch07	http://www.ebi.ac.uk/ena/data/view/CM001070.2

SL2.50ch08	http://www.ebi.ac.uk/ena/data/view/CM001071.2

SL2.50ch09	http://www.ebi.ac.uk/ena/data/view/CM001072.2 !!! 72482091

SL2.50ch10	http://www.ebi.ac.uk/ena/data/view/CM001073.2 !!! 65527505

SL2.50ch11	http://www.ebi.ac.uk/ena/data/view/CM001074.2

SL2.50ch12	http://www.ebi.ac.uk/ena/data/view/CM001075.2

Missing pragmas (metadata) from SGN tomato genome annotation GFF files:
`##species NCBI_Taxonomy_URI`, `##genome-build`


INSDC (GenBank): [12 tomato chromosomes](http://www.ncbi.nlm.nih.gov/nuccore?term=CM001064:CM001075[PACC])

[The Tomato Genome Consortium, 2012](http://www.nature.com/nature/journal/v485/n7400/full/nature11119.html)
([Suppl.](http://www.nature.com/nature/journal/v485/n7400/extref/nature11119-s1.pdf))

Primary accessions from Sequence Read Archive ([SRA](http://www.ncbi.nlm.nih.gov/sra/)) not found:

RNA-Seq transcriptome data: [SRA049915](http://www.ncbi.nlm.nih.gov/nuccore/?term=SRA049915), [SRA050797](http://www.ncbi.nlm.nih.gov/nuccore/?term=SRA050797), [SRA048144](http://www.ncbi.nlm.nih.gov/nuccore/?term=SRA048144)

[BOGAS/ORCAE](http://bioinformatics.psb.ugent.be/webtools/bogas/) system was set up to host the tomato genome and allow the community-based curation of the automatic gene predictions and function descriptions. The _from_BOGAS=1_ in the GFF _attribute_ field means that the genes came from the original annotation (previous to SL2.5 assembly) whereas _from_BOGAS=0_ means that the annotation has been added by manual curation.

GFF file with ITAG2.4 genome annotations
* attributes field contains references to a.o. UniProt IDs rather than ACC
* mRNA:Solyc01g079620.2.1..."Note=...**-- D2EBC3_9SOLN" -> refers to MYB12 gene
* genome locations e.g., for [MYB12](http://www.ncbi.nlm.nih.gov/gene/100191123) gene, differ between SGN and NCBI's Gene!
* _sifter_term_ refers to the [SIFTER](http://sifter.berkeley.edu/help/) phylogeny-based protein function prediction program (e.g. sifter_term=GO:0005515)

**Sequence Ontology**

SO properties do not resolve (same way as SO classes): [#367](https://github.com/The-Sequence-Ontology/SO-Ontologies/issues/367). Moreover, SO properties do not have restricted/constrained domain and range: [#371](https://github.com/The-Sequence-Ontology/SO-Ontologies/issues/371). For example, `genome_of` should have the domain and range restricted to SO:0001026 (genome) and NCBITaxon classes, respectively.

**SGN/UniProt/EnsemblPlants**

There seems to be a discrepancy in the number of tomato protein-coding genes among databases (UniProt, EnsemblPlants and SGN). In fact, UniProt claims to import the tomato data from Ensembl; however, the numbers differ despite using the same data source.

SGN (ITAG2.40, genome assembly SL2.50): 34725

UniProt Reference Proteome: 33952

EnsemblPlants: 33837

# Solanum tuberosum (potato)

There are many duplicate (non-unique) feature IDs found in the potato genome annotation files (PGSC [v4.03](http://solanaceae.plantbiology.msu.edu/data/PGSC_DM_V403_representative_genes.gff.zip) or [v3.4](https://solgenomics.net/metadata/file/15/download)). For example, `ID=PGSC0003DMC400044550` refers to CDS feature type but is referenced 57 times in the attribute field of this file! These "duplicate" features seem to differ in start/end genomic positions, which means there are alternative CDS per gene due to alternative start/stop codons. Please note that feature IDs MUST be unique within GFF file.

`ST4.03ch01	BestORF	CDS	83378891	83379001 	.	+	0	ID=PGSC0003DMC400044550;Parent=PGSC0003DMT400066098;name="PTOR"
ST4.03ch01	BestORF	CDS	83380124	83380462	        .	+	0	ID=PGSC0003DMC400044550;Parent=PGSC0003DMT400066098;name="PTOR"`

Another issue with the GFF file is that it does not conform to GFF3 (as claimed using the `###gff-version 3` pragma in the header). Specifically, it's using a dialect with a few attributes in (non-standard) lower case (e.g. `name` and `note`, which, by convention, should start with upper case). Moreover, the values of the `name` attributes are enclosed by double quotes (which is GFF2).

`ST4.03ch06	BGI	gene	40015235	40016538	        .	.	.	ID=PGSC0003DMG400016317;name="LEAUX=ARABIDOPSIS auxin-regulated protein homolog"`

The equals sign '=' is a reserved character and should be escaped, encoded or removed (see `LEUX=ARABIDOPSIS` in the attribute field).

# Solanum pennellii (wild tomato)

Example marker data in [GFF](ftp://ftp.solgenomics.net/genomes/Solanum_pennellii/sgnMarkersSpenn.gff3):

`Spenn-ch12      sgn_markers     match   2621812 2622049 .       +       .       Alias=SGN-M1347;ID=T0028;Note=marker name(s): T0028 SGN-M1347 |identity=99.58|escore=2e-126`

This line triggers a _gffutils_ `AssertionError`(see issue [#82](https://github.com/daler/gffutils/issues/82)). The equals sign '=' is a reserved character and should be escaped/encoded (see `identity=...` in the attribute field).

Consider using transform function(s) to pre-proceess attributes fields (issue [#65](https://github.com/daler/gffutils/issues/65)).

Duplicates found with feature ID 'P1' in `sgnMarkersSpenn.gff3` file:

<pre><code>Spenn-ch08	sgn_markers	match	60369685	60369838	.	+	.	Alias=SGN-M1313;ID=P1;Note=marker name(s): P1 SGN-M1313 |identity=85.06|escore=4e-26
...
Spenn-ch08	sgn_markers	match	60369685	60369838	.	+	.	Alias=SGN-M1313-2;ID=P1;Note=marker name(s): P1 SGN-M1313-2 |identity=85.06|escore=6e-26
</code></pre>

Note: Use the -u option for SIGA.py.