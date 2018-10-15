This is a wiki for discussing ideas about how to do the hash-breaking program. Basically the problem statement is: given a black box that converts a string of length N to a hash, create a method that will determine the input string given the hash. I'll start off with some ideas.

1. Reverse engineer his hashing function (this would be pretty hard, maybe impossible, but a great learning experience)
2. Use a brute-force approach to hash all the possible input strings until we find one that matches.

The question is, how do we want to parallelize it?