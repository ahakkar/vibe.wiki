# Voikko

Voikko is a free linguistic software for Finnish.

Currently used to finding the baseform of words. 

For example autolla -> auto

For python usage requires from pip libvoikko,

On Linux requires the "libvoikko" package 

and finnish dictionary "voikko-fi" for it installed through package manager.

https://voikko.puimula.org/

# FinnWordNet

FinnWordNet usage was omitted due to time constraints.

FinnWordNet is a lexical database for Finnish.

It can be used to find synonyms for words (works best when first taking baseform with Voikko).

The data can be downloaded as a zip, and the data is in TSV (Tab-separate values) form.

Needs more testing if there is advantage in adding synonyms for RAG retrieval, 

or if the vector embedding is accurate enough without them.

https://www.kielipankki.fi/corpora/finnwordnet/
