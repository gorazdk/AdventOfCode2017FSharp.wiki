Welcome to the AdventOfCode2017FSharp wiki!

Day 01:
http://adventofcode.com/2017/day/1

Solution is to use input string as a sequence and apply Seq.pairwise. This method already does the job with exception of the circularity. For that we get first char out of the sequence and append it at the end of the sequence.
