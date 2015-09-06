Alignment algorithms
A first step in any alignment algorithm is to create a _**data structure**_ of either the reference, the reads or both. The three most commonly used data structures are _**hash tables**_, _**prefix trees**_ and _**FM-index**_.

## Hash table
* desc for hash table

## Prefix trees
* Trie
* ![Trie](http://www.programcreek.com/wp-content/uploads/2014/05/implement-trie.png)
* An implementation of prefix tree can be found in [https://github.com/cutemelon/DataStructure/blob/master/myTrie.java](Trie).

## FM-index
* desc

## Hash table index v.s. FM-index
* FM-index based data structure has smaller memory requirement, and the run-time is linearly proportional to query length.
* The search time of a hash table is independent of query length, but suffers from the problem of size growing linearly with the number of samples

## Problem size:
* The reference genome has 2.8 billion (2.8 x 1,000,000,000) unique sub-sequences, meanwhile, we needs 4 bytes to store the first 4 bytes of a reference genome as index to be used later in the hash table. 2.8 billion * 4 bytes = 11.2 GB.  The size of hash table will be 11.2 GB.
* There are four bases, A,T,G,C in total, so we need 2 bits to encode them as 00,01,10,11. Since the bases are pairing as A-T, G-C. Therefore, one byte which is 8 bits can represent 4 bases, which can be interpreted into 4 base pairs. E.g CGTT, we know automatically that its complementary pair is GCAA. Therefore we got a sub-sequence of base pairs: C-G, G-C, T-A, T-A.
