# Document similarity based on word counts

The most simple metric is the bag of words model, where all words in a document are counted. Here a word vector is created containing all of the words from the starting document and for all other documents. The word counts are then compared for all document and the closest selected.

Normalisation may be required to avoid problems with relatively short documents.

Steps must also be taken to take account of the fact that we want to select documents which are similar in unusual words. Common words are to be avoided. A common algorithm that achieves this is the TF-IDF, Term Frequency - Inverse Document Frequency representation

##TF-IDF

Steps:
1. 

## Key points

