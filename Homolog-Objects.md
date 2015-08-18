# Homolog Object

Homolog objects are the base object for this lightweight phylogenetics package. These objects are created, updated, or removed at each step in a `phylogenetics` project. These objects are handy, because they are highly adaptable to any style of sequence data necessary for doing phylogenetics -- and they can be converted into various useful formats (i.e. fasta, xml, json, pickle).

An metadata inside a homolog (__dict__ attribute) might look might look like this:

```python
>>> print(homolog.__dict__)

{
    "id" : "XX00000000", 
    "species" : "S100A5",
    "organism" : "human",
    "length" : 180,
    "sequence" : "ASKFAFELGSKADGKASEKA...",
    "latest_align" : "----ASK---F-AFELG--SKA---DGKASEK-A---...",
    "align_1" : "--------------ASK-------F-AFELG-----SKA--DFLASEK--A--...",
    
    .
    .
    .
}

>>> homolog.fasta()

>XX00000000
ASKFAFELGSKADGKASEKA...


>>> homolog.write("homolog.fasta", format="fasta")  # writes to file "homolog.fasta"
```

