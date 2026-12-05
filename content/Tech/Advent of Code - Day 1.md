#advent-of-code

So today I completed [advent of code's day1](https://adventofcode.com/2026/day/1) puzzle, I am really happy I got to learn and revise  few concepts like lists, counter, math etc.
I solved it in python language, as mostly these days I am revising python so this puzzles would help me ig.
I'm trying to document learnings of each day I will post here as I solve the challenges. and the solution will be available in my github [repo](https://github.com/chandrakantb000/advent-of-code-2026)

### A bit about me
I've not dived much in coding and solving problems. Initially during engineering I've tried with C++ but lost interest but I always wanted to solve it. So I am starting with this advent of code, I've known just the syntax regarding python so will be starting with python only. I'm pretty beginner btw :lol.

### Process
#### Part 1-  Find the most common ids
 
The fundamental thing of it is breaking down the problem, the same is mentioned in advent of code's about section, so I started in that way. I read the question broke it down like *So here I will make use of lists , 1)arranging the numbers in list format, 2)listing down the common ids, 3)multiplying those ids*

Here few things were straightforward like storing the numbers in a list but first storing them as a string in a variable and converting that to list. And then converting that numbers with string type to int type. And then count them using `count = Counter(list)`

This were fine but the main challenge I faced was how do I access the first 3 elements of dict type view. Fortunately there is a method called most_common so `count.most_common(3)`

And in next step it was a list of tuples and I needed to access the first element from each tuple.
and then using math.prod(list) gave the multiplication.

#### Part 2-  Find the least common ids

Here half of the process was same just that the counter organizes the dict in decreasing number of occurrences so here we need the last three elements of the dict. How to do it? Using the slicing operator.

I will try to continue this blog series for every day I solve.