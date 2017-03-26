**A Design to Return All Local Sequence Alignments by Ed Wachtel**


Copyright © 2017 Ed Wachtel
Content on this site is licensed under a [Creative Commons Attribution
4.0 International License](http://creativecommons.org/licenses/by/4.0/)


*In loving memory of my father Dr. Herbert L. Wachtel, an exceptional
physician, a person of deep spirit and a dear friend*

*\
*

[Abstract](#abstract)

[Introduction](#introduction)

[The All Local Alignments Query
problem](#the-all-local-alignments-query-problem)

[Two phase algorithm solution](#two-phase-algorithm-solution)

[Two phase algorithm examples](#two-phase-algorithm-examples)

[Phase 1, all local alignments](#phase-1-all-local-alignments)

[Phase 1, method 1, Non zero edit
distance](#phase-1-method-1-non-zero-edit-distance)

[Phase 1, method 2, zero edit
distance](#phase-1-method-2-zero-edit-distance)

[Phase 2, potential local alignment
expansion](#phase-2-potential-local-alignment-expansion)

[Separate Alignments within large
alignments](#separate-alignments-within-large-alignments)

[Phase 2 expansion by units](#phase-2-expansion-by-units)

[O(n) Time Validation and Parameter
Analysis](#on-time-validation-and-parameter-analysis)

[Validation for Strings with Low
Alignment](#validation-for-strings-with-low-alignment)

[Validation for Strings with High
Alignment](#validation-for-strings-with-high-alignment)

[Validation for Strings with Embedded Single
Alignment](#validation-for-strings-with-embedded-single-alignment)

[References](#references)



Abstract
========

Sequence alignment is used in bioinformatics with DNA, RNA and proteins
to identify similarities between two sequences that may be due to
functional, structural or evolutionary similarities between the
sequences.<sup>1</sup> To find all subsequences that are similar within two
sequences, for example two DNA genes, we will call the All Local
Alignments problem. This paper describes a technique to find all
similarities between two sequences, for example two protozoan genomes or
two mammal genomes.<sup>2</sup> The query finds all local alignments in time O(n)
with respect to string size and total alignments found.

Introduction
============

A local alignment finds a pair of similar sequences in a larger
sequence. Similar can be quantified with a chosen edit distance. We will
use the Levenshtein distance, which is the number of replacement,
insertion or deletion of characters needed to make the two sequences
align exactly.

For example, we may want to know the longest similar letter alignment
between the lines of this poem.

I once loved a girl called Jane, who decided she preferred to abstain.  
In a letter she professed her love for athletics and determined that she
would refrain.

The most similar letter alignment is,  
ed she preferred  
er she professed  
_d___e______rr

By replacing four characters, the approximate local alignment is exact.
The Levenshtein distance is therefore 4.

The all local alignment problem finds all the local alignments in two
sequences for a particular criteria.

For example, we may want to find all local alignments between the two
lines in the poem that have a Levenshtein distance less than or equal to
40% of the local alignment and have an alignment length greater than or
equal to 6.

We end up with the following local alignments,  
ed she preferred  
er she professed  
_d___e______rr

_r  
e  love  
er love  

_rm_n___t  
ec ided sh  
ermined th

The first local alignment has an edit distance of 4, alignment length of
16 and edit distance percent of 25%. The second alignment has an edit
distance of 1, alignment length of 7 and an edit distance percent of
17%. The third alignment has an edit distance of 4, alignment length of
10 and an edit distance percent of 40%.

The All Local Alignments Query problem
======================================

We will express the All Local Alignments Query problem as:

Description: Given two strings with the n-letter alphabet A, find all
local alignments of length m &gt;= k, with an edit distance percent
&lt;= p

Input: Strings v and w, minimum local alignment length k and maximum
edit distance percent p

Output: All substring pairs s, of v and w with local alignment length m
&gt;= k and edit distance percent &lt;= p

There are two challenges to solving the problem.

aligning two strings in less than O(n<sup>2</sup>)

Finding all potential local alignments

With dynamic programming we can align the two strings in O(n<sup>2</sup>) time
and determine if they meet the edit distance criteria. However, this
becomes unsustainable as strings v and w are increased in size.

To find potential local alignments we could loop through each location
in string v against all locations in string w. But again, this is O(n<sup>2</sup>) time and not sustainable as strings v and w are increased in size.

To find all potential local alignments and align two strings in O(n)
time, we bind the edit distance percent p by a required edit distance
density ρ with variation σ of ρ. Thus, with ρ and σ, we define the edit
distance range that must be maintained while comparing the two strings.

The variation σ of density ρ is defined by function f. Function f is
designed to allow for meaningful local alignments between strings, in
particular biological sequences such as DNA, RNA and proteins.

We add density ρ with variation σ to the All Local Alignments Query
problem:

Description: Given two strings with the n-letter alphabet A, find all
local alignments of length m &gt;= k, with an edit distance percent
&lt;≈ p, p bounded by edit distance density &lt;= ρ with variation σ of
ρ.

Input: Strings v and w, minimum local alignment length k, maximum edit
distance percent p, edit distance density ρ and σ variation parameters
for function f.

Output: All substring pairs s, of v and w with alignment length m &gt;=
k, edit distance percent &lt;≈ p and edit density &lt;= ρ with variation
σ of ρ

The edit distance percent is &lt;≈ p rather than &lt;= p to give
latitude to σ of ρ.

Two phase algorithm solution
============================

The solution defines the edit distance percent p as a non-reduced ratio
composed of e/d, where e is the maximum Levenshtein edit distance for d
characters.

There are two phases to the algorithm.

1\) Phase 1 finds all local alignments with edit distance percent p1
&lt;= e1/d1 over length k1. Alignment is processed across d1 length
segments of k1. A lower edit distance across a d1 segment passes unused
edit distance to subsequent d1 segment comparisons creating density
variation σ1.

2\) Phase 2 expands each phase 1 local alignment of length k1 forward and
backward. Expansion has maximum edit distance percent p2=e2/d2 over
length k2. A lower edit distance across a d2 segment passes unused edit
distance to subsequent d2 segments as part of density variation σ2.

For a final local alignment, minimum total alignment length is f2, where
f2 &gt;= k1 + k2. If the minimum total alignment length f2 is reached in
either the forward or backward direction, the local alignment is
recorded. From an associative array data type perspective, phase 1 k1
local alignments can be thought of as keys for phase 2 k2 comparisons.

The total alignment f2 edit distance percent is less then or
approximately equal to phase 2 edit distance percent p2. The reason for
approximately equal will be described subsequently. Unused edit distance
in phase 1 is passed onto phase 2.

Two phase algorithm examples
----------------------------

For the below examples, the result term 'wt' is the edit distance of the
found local alignment.

In this example p1=1/6, p2=1/3, d1=6, d2=3, k1=6, f2&gt;=20. The local
alignment result has wt=7 vLen=21 wLen=18.

**k1 p1=1/6** p2=1/3

v=**bddaac**cdabcaaadabadab

w=**bddac**daccccaadbaab

In this example p1=0/4, p2=1/3, d1=4, d2=3, k1=4, f2&gt;=20. The local
alignment result has wt=10 vLen=30 wLen=27

p2=1/3 **k1 p1=0/4**

v=bcadadccccbadddabdcaacdbca**bcdc**

w=baadcdccbcbcddcacadcdcc**bcdc**

Phase 1, all local alignments 
==============================

Phase 1 captures all substring pairs of strings v and w that may be
local alignments. Two methods are used,

Method 1: If p &gt; 0, that is edit distance e1&gt;0 for length d1, a
position indexed suffix tree is created for each of strings v, w.
k1=c\*d1. An approximate local alignment search to depth k1 is completed
between v and w suffix trees to find potential local alignments. The
phase 1 local alignment always starts and stops on a matched character,
so the search depth may extend beyond k1.

Method 2: If p = 0, that is edit distance e1=0, a newly defined
structure, which we will call a suffix map, is used to find potential
local alignments. A suffix map is used rather than a suffix tree,
because a suffix map is a faster O(n) search and uses less memory for
large v, w strings then a suffix tree.

Method 2, with edit distance e1=0, is considerably faster than method 1.
Given a distance k1 with an edit distance e1&gt;0, if there will always
be 3 or more matched characters in a row, it makes sense for speed to
use a shorter distance k1’ with an edit distance e1=0. For example, for
distance k1=6 with an edit distance e1=1, there will always be 3
identically matched characters in a row, so use of method 2, k1’=3 with
edit distance e1=0 is a good choice for speed.

Phase 1, method 1, Non zero edit distance 
------------------------------------------

For non-zero edit distance, v and w are placed in position indexed
suffix trees. The suffix tree is initially built with a depth of k1. A
cache structure at depth k1 identifies the subsequent set of characters
in case an alignment search runs beyond the depth of k1 due to
mismatched characters.

As query strings v,w are doubled in size, the defined depth of the
suffix tree, k1, can be incremented to reduce the number of potential
local alignments. Measurements of doubled strings show the time to find
all potential local alignments is approximately O(n). A theoretical
analysis is needed for a full understanding of the time complexity.

For example, we will create a suffix tree for the below v, w strings for
e1=1, d1=3, k1=3. The cacheStructure contains the next index into the
string, in case the suffix tree needs to be expanded beyond length k1.

v=abcdacdbadb  
01234567890  
w=aadcbcd  
0123456  

v:  
h-&gt;a-&gt;b-&gt;c startOffset=0, cacheStructure=3  
____-&gt;c-&gt;d startOffset=4, cacheStructure=7  
____-&gt;d-&gt;b startOffset=8  
_-&gt;b-&gt;c-&gt;d startOffset=1, cacheStructure=4  
____-&gt;a-&gt;d startOffset=7, cacheStructure=10  
_-&gt;c-&gt;d-&gt;a startOffset=2, cacheStructure=5  
____-&gt;d-&gt;b startOffset=5, cacheStructure=8  
_-&gt;d-&gt;a-&gt;c startOffset=3, cacheStructure=6  
____-&gt;b-&gt;a startOffset=6, cacheStructure=9  

w:  
h-&gt;a-&gt;a-&gt;d startOffset=0, cacheStructure=3  
____-&gt;d-&gt;c startOffset=1, cacheStructure=4  
_-&gt;d-&gt;c-&gt;b startOffset=2, cacheStructure=5  
_-&gt;c-&gt;b-&gt;c startOffset=3, cacheStructure=6  
_-&gt;b-&gt;c-&gt;d startOffset=4  

We traverse w against v for a maximum edit distance of 1 and distance of
k1=3. We can search in any order so long as all paths are crossed. As an
example, w\[1\] substring a-&gt;d is equivalent to v\[8\] substring
a-&gt;d (ad,ad). However, c does not match b, so both v and w are
expanded. We find w substring adcb aligns with v substring adb with
wt=1.

Figure 1 has pseudocode to search one suffix tree against another.
findMatches(…) is called with each child of h of w and the equivalent
character child of h of v. After the call, all alignments between v, w
strings will have been found that start with the child character.

The algorithm does a breadth first search. Each node comparison pass
completes a Levenshtein edit distance comparison. The node names for
strings v, w are baseNd and searchNd. \_cacheLen is k1.

To avoid comparison of the same nodes with an equal or greater edit
distance (wt.misses), we check for an equivalent previous node pair and
check the edit distance before pushing it on the queue for a future
comparison ( WtQ::insert(…) method of Figure 1).
```C++
   Wt wtWI(0,searchNd); //e.g. searchNd contains w[0] for char a
   _wtQ.insert(wtWI,baseNd);  //e.g. baseNd contains v[0] for char a
   findMatches(_wtQ);
  
   void findMatches(Queue& _wtQ)
   {
      Wt wtNd;
      NodePtr baseNd;
      NodePtr searchNd;

      while( _wtQ.popFront(weight,baseNd) ) {
         int wt=weight._misses; //wt includes comparison to baseNd
         searchNd=weight._searchNd;

         //get max misses allowed for current _offset into suffix tree
         //_maxWt is edit distance e for _minHitSz (d) chars
         int maxWtMult=_maxWt; 
         if( baseNd->_offset+1 >= _minHitSz || searchNd->_offset+1 >= _minHitSz) {
            int size=max(baseNd->_offset + 1, searchNd->_offset+1);
            int mult=size/_minHitSz;
            mult+=1; //next char one more even if size%_minHitSz=0
            maxWtMult=_maxWt*mult;
         }

         if( baseNd->_offset + 1 >= _cacheLen && searchNd->_offset + 1 >= _cacheLen ) {
            if(searchNd->getEndChar(_search) == baseNd->getEndChar(_base)) {
               int size =(baseNd->_offset + 1 + searchNd->_offset + 1 )/2;
               //phase 1 complete for this alignment
               _cache.add(wt,searchNd,baseNd,size); 
               continue; 
            }
         }

        Node::Edges_v &edges=baseNd->getEdges(); 
        size_t eSize=edges.size();
         //check all edges on base=v
         for(size_t i=0; i<eSize; i++) {
            NodePtr nextBaseNd = edges[i];
            //increment baseNd only
            if(wt < maxWtMult) {
               Wt wtWI(wt+1,searchNd);
               logDebug( "extra base letter, next base node, no change to search node " );
               _wtQ.insert(wtWI,nextBaseNd); //try missing letter e.g. in patternthing thng
            }

            //increment baseNd and searchNd
            if( searchNd->hasEdges() ) {
               //e.g. for w startOffset=0 has 2 edges a,d
               Node::Edges_v &edges=searchNd->getEdges(); 
               size_t eSize=edges.size();
               //check all edges on searchNd
               for(size_t i=0; i<eSize; i++) {
                  NodePtr nextSearchNd=edges[i];
                  int passWt=wt;
                  if(nextSearchNd->getEndChar(_search) != 
                    nextBaseNd->getEndChar(_base)) {                    
                     passWt++;  //char mismatch
                  }
                  if( passWt <= maxWtMult ) {
                     Wt wtWI(passWt,nextSearchNd)
                     _wtQ.insert(wtWI,nextBaseNd); //try mismatch for e.g. thing theng
                  }
               }
            }
         }

         //increment search and not base
         if( searchNd->hasEdges() && wt < maxWtMult ) {
            Node::Edges_v &edges=searchNd->getEdges();
            size_t eSize=edges.size();
            //check all edges on searchNd
            for(size_t i=0; i<eSize; i++) {
               NodePtr nextSearchNd=edges[i];
               Wt wtWI(wt+1,nextSearchNd);
               logDebug( "extra letter in search pattern");
               //nextSearchNd,baseNd
               _wtQ.insert(wtWI,baseNd); //try extra letter e.g. in pattern thing thinng
            }
         }
         //"next _wtQ"
      }
      //"done"
   }
}

//To avoid duplicate nodes on the _wtQ, we check for duplication in call from _wtQ.insert()
void WtQ::insert( Wt &wt, NodePtr baseNd )
{
   Key_p  proc(baseNd,wt.getSearchNd_p()); //form unique key
   if(_onQ.find(proc) != _onQ.end()) {
      if(_onQ[proc] <= wt._misses) {
         return;
      } 
   }
   _q->push_back(wt, baseNd);
   _onQ[proc]=wt._misses;
}

```
Figure 1 Pseudocode to search one suffix tree against another

Phase 1, method 2, zero edit distance
-------------------------------------

With zero edit distance the length d1 substrings within v, w must match
identically to identify potential local alignments. We use what we will
call a suffix map to find these matches, as it is faster and uses less
memory then a suffix tree.

All k1 distance substrings of string v are converted to one or more 64
bit integers. Within the suffix map, each integer is mapped to a list of
offsets within string v.

The number of distinct characters in the string determines the base of
the integer. Each character is assigned a numeric character from 0 to
base-1. For C++, the function strol(…) can be used to convert a k1
substring with a base to an integer.

For example, if the set of characters are CGAT, a converter map is
created for the characters C-&gt;0, G-&gt;1, A-&gt;2, T-&gt;3. If the
string is AGGTAGACCG, it is converted to 2113211001. If k1=3, the suffix
map becomes 211<sub>4</sub>-&gt;0,4 113<sub>4</sub>-&gt;1 132<sub>4</sub>-&gt;2 321<sub>4</sub>-&gt;3 …

All k1 units of string w are converted through use of the converter map
and string to integer utility function into integers. A query for each
k1 integer of string w within the v suffix map determines if there are
zero, one or more matches between each k1 integer and w.

For example, if the w string is AGTAGACG, substring AGT is converted to
213. It is not found in the map. GTA becomes 132. It is found, vI=2 wI=1
is saved as a potential local alignment. substring TAG is not queried
within the suffix map, since this substring is a part of the identified
GTA potential local alignment.

The suffix map is unordered and therefore has constant access time. Each
string v, w is traversed once. Thus, processing time is O(n).

Phase 2, potential local alignment expansion
============================================

A set of potential local alignments is passed from phase 1 to phase 2
for expansion in a forward and backward direction. The set is ordered by
the index to v, followed by the index to w.

The expansion density is defined by the non-reduced edit ratio p2
consisting of the edit distance e2 over the unit distance d2, p2=e2/d2.
For example, if we allow for e2=1 miss over a distance of d2=3, the
expansion edit ratio is 1/3 or 33%. If we allow for e2=3 misses over a
distance of d2=9, the expansion edit ratio is 3/9 or 33%. For k2=9, an
expansion edit ratio of 3/9 has a better chance of finding k2 distance
matches then an expansion edit ratio of 1/3, but trades off speed for
accuracy.

A local alignment is identified when expansion in the forward direction
or in the backward direction reaches distance f2. For example, given the
following parameters and two strings,

p1=0/6  
p2=1/3  
f2=12  
v=AGTAGGTAAGTGA**AGGAAG**CGGCATGAATATA    
w=AGTGATCATATGC**AGGAAG**CATCAGGCATACG  

We see the phase 1 potential local alignment AGGAAG. Because phase 2
p2=1/3, we have a carry of c=2 from phase 1, since the total alignment
percent equals p2.

The forward alignment is:  
**AGGAAG**CGGCATGAATA (v)  
**AGGAAG**CATCAGGCATA (w)  
&gt;&gt;&gt;1&gt;&gt;2&gt;&gt;1&gt;&gt;1&gt;&gt;0 (carry)  

The backward alignment is:  
AGTAGGTAAGTGA**AGGAAG** (v)  
AGTGATCATATGC**AGGAAG** (w)  
&lt;&lt;&lt;0&lt;&lt;1&lt;&lt;2&lt;&lt;2&lt;&lt;1 (carry)  

Total alignment is the union of forward and backward alignments:  
AGTAGGTAAGTGA**AGGAAG**CGGCATGAATA  
AGCGATCATATGC**AGGAAG**CATCAGGCATA  

We see that the phase 1 carry is used twice. This means that the total
density may be somewhat above the p2 limit for some alignments. Thus,
alignments will be less then or approximately equal to the p2 limit.

A concern may be large carry accumulation if two strings are long and p2
is less than the actual average alignment. For example, if two strings
have an average alignment of 9/10, if p2=1/3 the comparison alignment
may overrun the actual alignment for a significant length due to carry
during the comparison. This overrun can be limited by mandating that
each f2 substring alignment between the two strings have a minimum
percent match, for example 50% of f2. This addition to function f
further defines variation σ of density ρ.

We avoid processing and returning subsets of found alignments by
ordering the vector of potential matches by the index to v, followed by
the index to w. If a subsequent potential local alignment is within the
previous found local alignment, it is not processed through the phase 2
expansion.

The phase 2 d2 distance is constant and unrelated to the length of the
string. Thus, comparison time is (d2)^2^ \* n , which is O(n).

Separate Alignments within large alignments
-------------------------------------------

Separate alignments within large alignments are returned in the All
Local Alignment query. For example, the following string comparison
returns relevant local alignments within a larger local alignment.

p1=1/3  
p2=1/3  
f2=10  
v=PSHLQYHERTHTGEKPYECHQCGQAFKKCSLLQRHKRTHTGEKPYE-CNQCGKAFAQ  
w=HSHLQCHKRTHTGEKPYECNQCGKFSQHGLLQRHKRTHTGEKPYMNVINMVKPLHNS  

local alignments:  

(startI,endI)

(1,52)  
SHLQYHERTHTGEKPYECHQCGQAFKKCSLLQRHKRTHTGEKPYE-CNQCGK  
SHLQCHKRTHTGEKPYECNQCGKFSQHGLLQRHKRTHTGEKPYMNVINMVK  
(1,51)

(29,56)  
SLLQRHKRTHTGEKPYE-CNQCGKAFAQ  
SHLQCHKRTHTGEKPYECNQCGKFSQ  
(1,26)

(3,16)  
LQYHERTHTGEKPY  
LQRHKRTHTGEKPY  
(30,43)

This is accomplished by tracking the f2 units within the previous local
alignment. If subsequent potential local alignments are not within one
of the f2 units of the previous match, they are considered as not being
within the previous alignment and are run through phase 2 expansion.

In the above example the full local alignment is divided into f2
sections. We see that (vi,wi) of (29,1) and (3,30) do not lie within any
of the f2 sections and are therefore expanded.

f2 segments of v, w:  
(startfI,endfI)

(1,10) (11,20) (21,30) (31,40) (41,52)  
v=SHLQYHERTHTGEKPYECHQCGQAFKKCSLLQRHKRTHTGEKPYE-CNQCGK  
w=SHLQCHKRTHTGEKPYECNQCGKFSQHGLLQRHKRTHTGEKPYMNVINMVK  

In addition to comparison between two strings, alignments within a
larger alignment allow a researcher to compare a sequence against itself
to identify functional, structural or evolutionary use of subsequence
patterns. Below is a comparison of the above v sequence against itself.

v=PSHLQYHERTHTGEKPYECHQCGQAFKKCSLLQRHKRTHTGEKPYE-CNQCGKAFAQ  
v’=PSHLQYHERTHTGEKPYECHQCGQAFKKCSLLQRHKRTHTGEKPYE-CNQCGKAFAQ

local alignment:  
(startI,endI)

(1,25)  
SLLQRHKRTHTGEKPYE-CNQCGKAF  
SHLQYHERTHTGEKPYECHQCGQAF  
(29,54)

Phase 2 expansion by units
--------------------------

Expansion forward or backward from the potential local alignment is done
in units of length d2. The end of a unit alignment must be a matched
character. However, the end of a unit alignment does not have to be at
the end of the unit. For example for d2=3 v=abcdefgh w=abdefkg:

unit to check -&gt; alignment  
v=abc w=abd -&gt; v=ab w=ab  
v=cde w=def -&gt; v=cde w=de  
v=fgh w=fkg -&gt; v=fg w=fkg

To end on a character match, the algorithm saves the best end character
match during the comparison algorithm. To do this, a modification of the
Levenshtein algorithm is used where endPt contains the best matching end
character if any:

```C++

   void align(const string& v,const string& w,const int maxWt,Point& endPt )
   {
      _d[0][0] = 0;
      for(int i=1; i <= v.size(); ++i) _d[i][0] = i;
      for(int i=1; i <= w.size(); ++i) _d[0][i] = i;

      for(int i=1; i <= v.size(); ++i) {
         for(int j=1; j <= w.size(); ++j) {
            bool prevEq=v[i-1] == w[j-1];
            unsigned int eqWt = _d[i - 1][j - 1] + (prevEq ? 0 : 1);
            _d[i][j] = min(min( _d[i - 1][j] + 1, _d[i][j - 1] + 1), eqWt );
            if( prevEq && _d[i][j] == eqWt && eqWt <= maxWt) {
                  //endPt.update(Ö) maximizes comparison depth and minimizes wt  
                  endPt.update(i-1,j-1,eqWt);
            }
         }
      }
   }

   //The best point is saved in _offSetV, _offsetW and _wt:
   bool Point::update(const int offsetV,const int offsetW,const int wt)
   {
      if(offsetV <= _offsetV && offsetW <= _offsetW )
         errorExit("new update can not be behind old point");

      //allow string comparison to go as far out as possible
      if(offsetV > _offsetV && offsetW > _offsetW)
         ;
      //One of these must be true: 
      //(offsetV > _offsetV && offsetW <= _offsetW ) || (offsetW > _offsetW && offsetV <= _offsetV)
      else if(wt < _wt)
         ;
      else if(_wt < wt)
         return false;
      //wt =, so take longest pair of strings
      else if(offsetV >= _offsetV && offsetW >= _offsetW)
         ;
      else if( abs(_offsetV-_offsetW) < abs(offsetV-offsetW) )
         return false;

      _offsetV=offsetV;
      _offsetW=offsetW;
      _wt=wt;
      return true;
   }

```

Figure 2 Levenshtein algorithm with best matching end character

As an added refinement to σ variation of density ρ, if the weight has
not exceeded the maximum for the full alignment at the end of an
align(…) call, then if the weight returned from the align(…) call is
more than the edit distance for the unit d2, the d2 size will be doubled
to find a better weight match. For example for p2=1/3 v=aabcde1234564
w=aabcdexx14564, if the unit test is at v=123 w=xx1,

- carry is 2 from v=aabcde w=aabcde so max weight for the comparison is
3

- the alignment will be v=1 w=xx1 with wt=2

since 2 &gt; edit distance e2=1, the unit comparison is expanded to
v=123456 w=xx1456 making a better alignment of v=123456 w=xx1456 wt=3

O(n) Time Validation and Parameter Analysis
===========================================

O(n) time validation results are presented for low alignment strings,
high alignment strings and embedded single match strings.

For the results presented, e1 and e2 specify the phase 1, phase 2 edit
distances for the associated unit lengths d1 and d2. cacheSz is the
number of phase 1 potential local alignments. matchesSz is the number of
local alignments found &gt;= length f2. processMs is the number of ms to
process the query.

Validation for Strings with Low Alignment
-----------------------------------------

In this set of tests a pair of pseudorandom strings v, w are generated
to a specific length. The random strings are queried for all local
alignments.

Table 1 shows the results for phase 1 edit distance e1=0. Phase 1 uses a
suffix map, as described earlier. We can see that by increasing the
minimum length required for a potential local alignment (d1), the number
of phase 1 potential alignments (cacheSz), is controlled. v, w strings
are expanded with O(n) time in relation to v, w size and cacheSz.

  | v        | w        | charSz   | e1   | e2   | d1   | d2   | f2   | cacheSz   | matchesSz   | processMs |
  | -------- | -------- | -------- | ---- | ---- | ---- | ---- | ---- | --------- | ----------- | --------- |
  | 3.2Kb    | 3.2KB    | 4        | 0    | 1    | 3    | 3    | 12   | 119612    | 29069       | 806       |
  | 6.4Kb    | 6.4Kb    | 4        | 0    | 1    | 3    | 3    | 12   | 478599    | 118000      | 3757      |
  | 10Kb     | 10Kb     | 4        | 0    | 1    | 4    | 3    | 24   | 292927    | 18199       | 2473      |
  | 40Kb     | 40Kb     | 4        | 0    | 1    | 6    | 3    | 24   | 293565    | 79208       | 4264      |
  | 160Kb    | 160Kb    | 4        | 0    | 1    | 8    | 3    | 24   | 291879    | 180681      | 7966      |
  | 640Kb    | 640Kb    | 4        | 0    | 1    | 10   | 3    | 24   | 293413    | 265892      | 13086     |
  | 1Mb      | 1Mb      | 4        | 0    | 1    | 12   | 3    | 24   | 44405     | 44020       | 4834      |
  | 4Mb      | 4Mb      | 4        | 0    | 1    | 14   | 3    | 28   | 44704     | 44305       | 13888     |
  | 16Mb     | 16Mb     | 4        | 0    | 1    | 16   | 3    | 32   | 44879     | 44683       | 49267     |
  | 64Mb     | 64Mb     | 4        | 0    | 1    | 18   | 3    | 36   | 44840     | 44734       | 200312    |
  | 100Mb    | 100Mb    | 4        | 0    | 1    | 20   | 3    | 40   | 6942      | 6934        | 312600    |
  | 400Mb    | 400Mb    | 4        | 0    | 1    | 20   | 3    | 40   | 108490    | 108355      | 1453171   |
  | 1600Mb   | 1600Mb   | 4        | 0    | 1    | 20   | 3    | 40   | 1744935   | 1742740     | 5916841   |

Table 1 Low Alignment, phase 1 edit distance e1=0

Table 2 shows the results for phase 1 edit distance e1=1. Phase 1
crosses the v and w suffix trees, as described earlier. ndsSrch is the
number of nodes searched in the suffix tree for the given e1 depth.
ph1Ms is the time to complete phase1 of the query. ph2Ms is the time to
complete phase 2.

We see that ndsSrch appears to increase at less than O(n) for a constant
d1 as the strings v, w are doubled. However, the number of potential
alignments found (cacheSz) appears to increase by O(n) and therefore
processMs also increases by O(n).

| v     | w     | charSz | d1 | d2 | f2 | e1 | e2 | cacheSz | matchesSz | ndsSrch | ph1ms  | ph2ms  | processMs
| ----- | ----- | ------ | -- | -- | -- | -- | -- | ------- | --------- | ------- | ------ | ------ | ---------
| 200   | 200   | 4      | 3  | 3  | 12 | 1  | 1  | 5420    | 203       | 5681    | 36     | 9      | 46
| 400   | 400   | 4      | 3  | 3  | 12 | 1  | 1  | 20530   | 782       | 9773    | 96     | 35     | 135
| 800   | 800   | 4      | 3  | 3  | 12 | 1  | 1  | 78072   | 3161      | 12869   | 256    | 144    | 420
| 1600  | 1600  | 4      | 4  | 3  | 12 | 1  | 1  | 148810  | 10840     | 54578   | 660    | 394    | 1073
| 3200  | 3200  | 4      | 4  | 3  | 12 | 1  | 1  | 576562  | 43711     | 71374   | 2193   | 1437   | 3987
| 6400  | 6400  | 4      | 4  | 3  | 12 | 1  | 1  | 2208389 | 168230    | 76245   | 8593   | 7057   | 16247
| 10000 | 10000 | 4      | 5  | 3  | 20 | 1  | 1  | 2095526 | 81011     | 346609  | 9714   | 8772   | 19875
| 20000 | 20000 | 4      | 5  | 3  | 20 | 1  | 1  | 8092269 | 315465    | 387789  | 33934  | 39622  | 74866
| 40000 | 40000 | 4      | 5  | 3  | 20 | 1  | 1  | 31637238| 1237517   | 392620  | 158631 | 173858 | 338886

Table 2 Low Alignment, phase 1 edit distance e1=1

Validation for Strings with High Alignment
------------------------------------------

In this test approximately aligned string pairs are generated with
parameters to specify the local alignments. 90% of v, w are aligned with
an edit distance percent of 33%. 10% of v, w is pseudorandom string
segments. Aligned segments are approximately 360 bytes each.
Pseudorandom segments are approximately 40 bytes each. Alignments are
scattered independently within each string.

For 200Mb to 1600Mb the e1/d1 ratio was reduced and the string
generation altered. Further, v<sub>n+1</sub> = v<sub>n</sub> + v<sub>n</sub> and w<sub>n+1</sub> = w<sub>n</sub> +
w<sub>n</sub>. 90% of v, w are aligned with an edit distance percent of 33%. 10%
of v, w is pseudorandom string segments. In Table 3, we see O(n) time.

| v        | w        | charSz   | e1   | e2   | d1   | d2   | f2    | cacheSz   | matchesSz   | processMs
| -------- | -------- | -------- | ---- | ---- | ---- | ---- | ----- | --------- | ----------- | -----------
| 32Mb     | 32Mb     | 4        | 0    | 5    | 20   | 15   | 200   | 67745     | 60029       | 179543
| 64Mb     | 64Mb     | 4        | 0    | 5    | 21   | 15   | 200   | 131309    | 119954      | 377449
| 100Mb    | 100Mb    | 4        | 0    | 5    | 21   | 15   | 200   | 206204    | 187113      | 569124
| 200Mb    | 200Mb    | 4        | 0    | 1    | 22   | 3    | 44    | 135370    | 132768      | 715000
| 400Mb    | 400Mb    | 4        | 0    | 1    | 23   | 3    | 46    | 515080    | 511412      | 1458000
| 800Mb    | 800Mb    | 4        | 0    | 1    | 24   | 3    | 48    | 2004192   | 1994208     | 2714000
| 1600Mb   | 1600Mb   | 4        | 0    | 1    | 25   | 3    | 50    | 6100736   | 6078784     | 5428000

Table 3 High Alignment All local Alignments

Validation for Strings with Embedded Single Alignment
-----------------------------------------------------

In this test a 3000 byte aligned string pair with p1=33% is generated.
Each string segment within the alignment is independently offset into v,
w.

In Table 4 we keep phase 1 d1 length constant as strings v, w are
doubled. The number of potential local alignments (cacheSz) increases by
about 4 times each time v and w are doubled. Pseudorandom aligned
strings climb from 1 at v, w of 200Mb to 22 at v, w of 1600Mb. We see
O(n) time in relation to v, w string size and cacheSz.

| v        | w        | charSz   | e1   | e2   | d1   | d2   | f2    | cacheSz   | matchesSz   | processMs
| -------- | -------- | -------- | ---- | ---- | ---- | ---- | ----- | --------- | ----------- | -----------
| 32Mb     | 32Mb     | 4        | 0    | 5    | 20   | 15   | 200   | 67745     | 60029       | 179543
| 64Mb     | 64Mb     | 4        | 0    | 5    | 21   | 15   | 200   | 131309    | 119954      | 377449
| 100Mb    | 100Mb    | 4        | 0    | 5    | 21   | 15   | 200   | 206204    | 187113      | 569124
| 200Mb    | 200Mb    | 4        | 0    | 1    | 22   | 3    | 44    | 135370    | 132768      | 715000
| 400Mb    | 400Mb    | 4        | 0    | 1    | 23   | 3    | 46    | 515080    | 511412      | 1458000
| 800Mb    | 800Mb    | 4        | 0    | 1    | 24   | 3    | 48    | 2004192   | 1994208     | 2714000
| 1600Mb   | 1600Mb   | 4        | 0    | 1    | 25   | 3    | 50    | 6100736   | 6078784     | 5428000

Table 4 Embedded 3000 byte alignment with segment length (d1) constant

In Table 5 we increase d1 starting at 100Mb. The number of potential
local alignments (cacheSz) remains about constant. There is one
pseudorandom aligned string at 1600Mb. We see O(n) time in relation to
v, w string size.

| v        | w        | charSz   | e1   | e2   | d1   | d2   | f2    | cacheSz   | matchesSz   | processMs
| -------- | -------- | -------- | ---- | ---- | ---- | ---- | ----- | --------- | ----------- | -----------
| 32Mb     | 32Mb     | 4        | 0    | 5    | 20   | 15   | 250   | 703       | 1           | 120225
| 64Mb     | 64Mb     | 4        | 0    | 5    | 20   | 15   | 250   | 2845      | 1           | 221976
| 100Mb    | 100Mb    | 4        | 0    | 5    | 20   | 15   | 250   | 6800      | 1           | 362808
| 200Mb    | 200Mb    | 4        | 0    | 5    | 21   | 15   | 250   | 6869      | 1           | 740767
| 400Mb    | 400Mb    | 4        | 0    | 5    | 22   | 15   | 250   | 6791      | 1           | 1498402
| 800Mb    | 800Mb    | 4        | 0    | 5    | 23   | 15   | 250   | 6922      | 1           | 3022544
| 1600Mb   | 1600Mb   | 4        | 0    | 5    | 24   | 15   | 250   | 6794      | 2           | 6267459

Table 5 Embedded 3000 byte Local Alignment with incremented segment
length (d1)

References
==========

\[1\] “Sequence alignment,” last modified December 18, 2016, accessed
March 2, 2017,
[*https://en.wikipedia.org/wiki/Sequence\_alignment*](https://en.wikipedia.org/wiki/Sequence_alignment)

\[2\] Jones N, Pevzner P. 2004. An Introduction to Bioinformatics
Algorithms (Computational Molecular Biology). Cambridge (MA): The MIT
Press. 325