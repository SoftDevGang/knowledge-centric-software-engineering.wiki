One (simple) way to harvest some knowledge from code is to look at the words used in the code. These are the names of classes, methods and fields. 

Here is a static example of usual words in large C# code base/libraries: [Words used in Source Code](http://source-code-wordle.de/).

## SourceCodeWordCloud 1.0.0.5
A tool I have been using is [Source Code Word Cloud Generator @ CodePlex](https://archive.codeplex.com/?p=sourcecodecloud). The overview page (previous link has good explainations).

### Most interesting - Reading the Tag Cloud of your Code Base
So if you take your code remove comments, literals, block some very common words (like company name) and generate a word cloud of it, you will get an interesting picture to discuss with your colleagues in a coffee corner.

* If words "if", "then", "else", "switch", "case" are first what you see - your code is sprinkled with conditionals!
* Is "string" in your words top 10 ? - Congratulations if you write text processing software, otherwise in might be a bad smell.
* Are you writing API or a library so you should see word "public" in front rows. If you are not working on a library or API, the word public might be a signal to think on better protection.
* Do you see your classes at first glance or are they far away in background? Behind "int", "byte", "array" etc.? Is your code in your domain language?

## Word list (Work in progress)

(Alex) I played a little with command line tools to get a list of words. Needs a bit more work, but this works on a C++ code sample:

~~~~

#!/usr/bin/env bash 
FOLDER=PATH_TO_SOURCE_CODE_FILES
FILE=./temp.txt
KEYWORDS=../word_cloud/keywords.txt
# Remove comments from C++ code
g++ -fpreprocessed -dD -E -P -w $FOLDER/* > $FILE

# Get all words and sort them
grep -o -E '\w+' $FILE |  sort -u -f -o all_words.txt

# Eliminate keywords
grep -v -f $KEYWORDS all_words.txt > words.txt

~~~~