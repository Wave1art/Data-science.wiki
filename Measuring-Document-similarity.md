# Document similarity based on word counts

The most simple metric is the bag of words model, where all words in a document are counted. Here a word vector is created containing all of the words from the starting document and for all other documents. The word counts are then compared for all document and the closest selected.

Normalisation may be required to avoid problems with relatively short documents.

Steps must also be taken to take account of the fact that we want to select documents which are similar in unusual words. Common words are to be avoided. A common algorithm that achieves this is the TF-IDF, Term Frequency - Inverse Document Frequency representation

##TF-IDF
The TF-IDF algorithm attempts to down-weight 
The formula for TF


### Term Frequency

### Inverse Document Frequency
Calculated as:
$log documents / (1 + documents)$


##Measuring similarity

##The dis-similarity measure

Example using Nearest Neighbour methods.
To return the set of most similar articles K-nearest neighbours can be used. The difference here is that the top several neighbours are returned.



#Clustering models and algorithms

##What defines a cluster
Centre, Shape, Spread
Spread 


##K-means algorithms
1. Define number of clusters
2. Initialise custer centres 
3. Assign observations to the closest cluster centre
- use voroni tessellation to simplify future classification 
4. Update cluster centre based on observations assigned. Revise to be mean of assigned members
5. Repeat steps 3 & 4 until the results converge.

Post factori, these clusters can be labelled e.g. sports.
