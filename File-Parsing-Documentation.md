As mentioned in the **Homolog Object** section, the core of this phylogenetics module is maintaining a set of homolog objects for all sequences in each step of a project. This enables easy tracking of changes make to the set of sequences through the phylogenetics building. 

A phylogenetics project requires you to use many different computational tools (i.e. NCBI Blast, PhyML, Figtree, etc.) that each have their own required format for sequence data. The purpose of this module is to simply this formatting. As a result, this package is comprised mostly of parsing modules that allow us to switch between formats seamlessly. The homolog objects/set aid in simplifying this. 

This documentation page describes each of these external computational tools file formats and the `phylogenetics` methods for handling them. 

# Formats

## Blast Fasta

XML formated, with details for writing a fasta file. This is the output when querying BLAST servers for a "fasta" formatted output. 

```xml
<?xml version="1.0"?>
 <!DOCTYPE TSeqSet PUBLIC "-//NCBI//NCBI TSeq/EN" "http://www.ncbi.nlm.nih.gov/dtd/NCBI_TSeq.dtd">
 <TSeqSet>
<TSeq>
  <TSeq_seqtype value="protein"/>
  <TSeq_gi>######</TSeq_gi>
  <TSeq_accver>######</TSeq_accver>
  <TSeq_taxid>#####</TSeq_taxid>
  <TSeq_orgname>Organism's name 1</TSeq_orgname>
  <TSeq_defline>Species name 1 [Organism name 1]</TSeq_defline>
  <TSeq_length>###</TSeq_length>
  <TSeq_sequence>MSVSKKSKSWMEMGGAADWEW ... </TSeq_sequence>
</TSeq>

<TSeq>
  <TSeq_seqtype value="protein"/>
  <TSeq_gi>######</TSeq_gi>
  <TSeq_accver>######</TSeq_accver>
  <TSeq_taxid>#####</TSeq_taxid>
  <TSeq_orgname>Organism's name 2</TSeq_orgname>
  <TSeq_defline>Species name 2 [Organism name 2]</TSeq_defline>
  <TSeq_length>###</TSeq_length>
  <TSeq_sequence>KVGWAMDASDWEW ... </TSeq_sequence>
</TSeq>
.
.
.
</TSeqSet>
```

**Parsing Method**

```python
>>> parse_blast_fasta(filename)
```

Returns a python list of dictionaries with all XML tags as keys and data as values. 

## Blast XML 

XML formatted sequence data from BLAST hits. This is the returned format when BLASTing a sequence against a database and retrieving the hits.

```xml
<?xml version="1.0"?>
<!DOCTYPE BlastOutput PUBLIC "-//NCBI//NCBI BlastOutput/EN" "http://www.ncbi.nlm.nih.gov/dtd/NCBI_BlastOutput.dtd">
<BlastOutput>
  <BlastOutput_program>blastp</BlastOutput_program>
  <BlastOutput_version>BLASTP 2.2.28+</BlastOutput_version>
  <BlastOutput_reference>Stephen F. Altschul, Thomas L. Madden, Alejandro A. Sch&amp;auml;ffer, Jinghui Zhang, Zheng Zhang, Webb Miller, and David J. Lipman (1997), &quot;Gapped BLAST and PSI-BLAST: a new generation of protein database search programs&quot;, Nucleic Acids Res. 25:3389-3402.</BlastOutput_reference>
  <BlastOutput_db>04_master.fasta</BlastOutput_db>
  <BlastOutput_query-ID>Query_1</BlastOutput_query-ID>
  <BlastOutput_query-def>alp_pro_region</BlastOutput_query-def>
  <BlastOutput_query-len>160</BlastOutput_query-len>
  <BlastOutput_param>
    <Parameters>
      <Parameters_matrix>BLOSUM62</Parameters_matrix>
      <Parameters_expect>10</Parameters_expect>
      <Parameters_gap-open>11</Parameters_gap-open>
      <Parameters_gap-extend>1</Parameters_gap-extend>
      <Parameters_filter>F</Parameters_filter>
    </Parameters>
  </BlastOutput_param>
<BlastOutput_iterations>
<Iteration>
  <Iteration_iter-num>1</Iteration_iter-num>
  <Iteration_query-ID>Query_1</Iteration_query-ID>
  <Iteration_query-def>alp_pro_region</Iteration_query-def>
  <Iteration_query-len>160</Iteration_query-len>
<Iteration_hits>
<Hit>
  <Hit_num>1</Hit_num>
  <Hit_id>gnl|BL_ORD_ID|1</Hit_id>
  <Hit_def>XX00000002</Hit_def>
  <Hit_accession>1</Hit_accession>
  <Hit_len>397</Hit_len>
  <Hit_hsps>
    <Hsp>
      <Hsp_num>1</Hsp_num>
      <Hsp_bit-score>326.635</Hsp_bit-score>
      <Hsp_score>836</Hsp_score>
      <Hsp_evalue>1.74465e-113</Hsp_evalue>
      <Hsp_query-from>1</Hsp_query-from>
      <Hsp_query-to>160</Hsp_query-to>
      <Hsp_hit-from>39</Hsp_hit-from>
      <Hsp_hit-to>198</Hsp_hit-to>
      <Hsp_query-frame>0</Hsp_query-frame>
      <Hsp_hit-frame>0</Hsp_hit-frame>
      <Hsp_identity>159</Hsp_identity>
      <Hsp_positive>160</Hsp_positive>
      <Hsp_gaps>0</Hsp_gaps>
      <Hsp_align-len>160</Hsp_align-len>
      <Hsp_qseq>PQLKFAMQRDLGIFPTQLPQYLQTEKLARTQAAAIEREFGAQFAGSWIERNEDGSFKLVAATSGARKSSTLGGVEVRNVRYSLKQLQSAMEQLDAGANARVKGVSKPLDGVQSWYVDPRSNAVVVKVDDGATEAGVDFVALSGADSAQVRIESSPGKLQT</Hsp_qseq>
      <Hsp_hseq>PQLKFAMQRDLGIFPTQLPQYLQTEKLARTQAAAIEREFGAQFAGSWIERNEDGSFKLVAATSGARKSSTLGGVEVRNVRYSLKQLQSAMEQLDAGANARVKGVSKPLDGVQSWYVDPRSNAVVVKVDDGATDAGVDFVALSGADSAQVRIESSPGKLQT</Hsp_hseq>
      <Hsp_midline>PQLKFAMQRDLGIFPTQLPQYLQTEKLARTQAAAIEREFGAQFAGSWIERNEDGSFKLVAATSGARKSSTLGGVEVRNVRYSLKQLQSAMEQLDAGANARVKGVSKPLDGVQSWYVDPRSNAVVVKVDDGAT+AGVDFVALSGADSAQVRIESSPGKLQT</Hsp_midline>
    </Hsp>
  </Hit_hsps>
</Hit>
.
.
.
</Iteration_hits>
  <Iteration_stat>
    <Statistics>
      <Statistics_db-num>366</Statistics_db-num>
      <Statistics_db-len>153460</Statistics_db-len>
      <Statistics_hsp-len>63</Statistics_hsp-len>
      <Statistics_eff-space>12648994</Statistics_eff-space>
      <Statistics_kappa>0.041</Statistics_kappa>
      <Statistics_lambda>0.267</Statistics_lambda>
      <Statistics_entropy>0.14</Statistics_entropy>
    </Statistics>
  </Iteration_stat>
</Iteration>
</BlastOutput_iterations>
</BlastOutput>

```

**Parsing Method** 

```python
>>> parse_blast_XML(filename,tag_list=("Hit_def","Hit_id"))
```

Parses the hit list from BLASTing results. `tag_list` can include any keys XML tags found in a hit.