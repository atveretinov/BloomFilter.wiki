<div class="flex-shrink-0 col-12 col-md-9 mb-4 mb-md-0">
            <div id="wiki-body" class="gollum-markdown-content">
            <div class="markdown-body">
              <p>A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom in his 1970 paper "<a href="http://www.cs.upc.edu/~diaz/p422-bloom.pdf" rel="nofollow">Space/Time Trade-offs in Hash Coding with Allowable Errors </a>", that is used to test whether an element is a member of a set. False positive matches are possible, but false negatives are not – in other words, a query returns either "possibly in set" or "definitely not in set". Elements can be added to the set, but not removed (though this can be addressed with a "counting" filter); the more elements that are added to the set, the larger the probability of false positives. (<a href="https://en.wikipedia.org/wiki/Bloom_filter" rel="nofollow">Wikipedia</a>)</p>
<p>In effect the Bloom Filter tells you where things are not.  Why do you want to know where they are not?  Consider the case where you have lots of items that you place in lots of bins.  Now you want to find and item that was previously placed in a bin.  The bloom filter can tell you which bins do not contain the item, thus reducing the search space significantly.</p>
<p>Bloom filters are defined by 4 interdependent values:</p>
<ul>
<li>n - Number of items in the filter</li>
<li>p - Probability of false positives, float between 0 and 1 or a number indicating 1-in-p</li>
<li>m - Number of bits in the filter</li>
<li>k - Number of hash functions</li>
</ul>
<p>The values are interdependent as shown in the following calculations:</p>
<ul>
<li>m = ceil((n * log(p)) / log(1.0 / (pow(2.0, log(2.0)))));</li>
<li>k = round(log(2.0) * m / n);</li>
</ul>
<p>There are a number of <a href="http://hur.st/bloomfilter?n=4&amp;p=1.0E-20" rel="nofollow">bloom filter calculators</a> available on the web.</p>
<p>I find that when constructing a filter I know the approximate number of items in the filter and an acceptable level of false positives, from this I calculate the number of bits in the filter and the number of hash functions.</p>
<h2>
<a id="user-content-constructing-a-bloom-filter" class="anchor" href="#constructing-a-bloom-filter" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Constructing a Bloom Filter</h2>
<p>As noted above bloom filters are based on a number of hash functions (k).  The most common mechanism for creating the hash functions is to pick a hash function and then seed it the the values from 1 to k (or 0 to k-1) to generate k distinct hash functions.  This works well but is computationally expensive.</p>
<h3>
<a id="user-content-the-combinatorial-approach" class="anchor" href="#the-combinatorial-approach" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>The Combinatorial Approach</h3>
<p>Adam Kirsch and Michael Mitzenmacher in their paper "<a href="https://www.eecs.harvard.edu/~michaelm/postscripts/tr-02-05.pdf" rel="nofollow">Building a Better Bloom Filter</a>" describe a technique for generating multiple hashes from a singe hash function code.  The Cassandra source code file <a href="https://github.com/apache/cassandra/blob/trunk/src/java/org/apache/cassandra/utils/BloomFilter.java">org.apache.cassandra.utils.BloomFilter.java</a> has a comment in it that states the combinatorial generation approach does prove to work in actual tests, and is obviously faster than performing further iterations of hashing.</p>
<p>The combinatorial generation works as follows: For hash functions that return 128 bits,split into two (2) 64-bit integer (long in Java) values.  Lets call them h1 and h2.  Now the calculation is:</p>
<pre><code>long hash = h1;
for (int i=0;i&lt;k;i++) {
    hash += (k*h2);
    // use the hash here
}
</code></pre>
<p>This process yields the necessary number of hash functions without the overhead of calling the hash calculation multiple times.</p>
<p>To build the bloom filter we need a bit vector of size m (as noted above).  We generate k hashes and use each one to turn on one bit in the vector.  This can be achieved using the modulus function.</p>
<pre><code>BitSet bloomFilter = new BitSet(m);
// calculate the 128-bit hash and split into h1 and h2 as noted above
long hash = h1;
for (int i=o;i&lt;k;i++) {
    hash += (k*h2);
    // take the modulus
    int bitToSet = hash % m
    bloomFilter.set( bitToSet );
}
</code></pre>
<p>The bloom filter now contains the value for the item that was hashed.</p>
<h2>
<a id="user-content-accumulating-bloom-filters" class="anchor" href="#accumulating-bloom-filters" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Accumulating Bloom Filters</h2>
<p>In most use cases we want to put the hashed items into some sort of container and be able to quickly determine if an object is not in the container.  To do this simply perform a logical-or for the two filters and use the result for the container filter.</p>
<pre><code>// assume bucket filter is set above
BitSet bucketFilter;
// assume bucket is set above
List&lt;Object&gt; bucket;
// assume itemFilter is generated as noted above
BitSet itemFilter;
// assume item is the object used to  generate itemFilter
Object item;
// add the object to the bucket
bucket.add( item );
bucketFilter.or( itemFilter );
</code></pre>
<p>The result is that the bucket Bloom Filter now contains the hash for the item.</p>
<h2>
<a id="user-content-determining-if-a-bloom-filter-contains-another-bloom-filter" class="anchor" href="#determining-if-a-bloom-filter-contains-another-bloom-filter" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Determining if a Bloom Filter Contains Another Bloom Filter</h2>
<p>To determin if a bucket contains an item we simply perform a logical-and between the bucket Bloom Filter and the item Bloom Filter, if the result is the item bloom filter we have a match.  Using the Java BitSet we have to go a bit roundabout since the BitSet logical methods modify the BitSet itself.</p>
<pre><code>// assume configured above
BitSet bucketFilter
// assume configured above
List&lt;Object&gt; bucket;
// assume to be the filter we want to find.
BitSet itemFilter;
// clone the bucket filter so we can perform the check
BitSet cloneFilter = new BitSet(m);
cloneFilter.or( bucketFilter );
// do the test
cloneFilter.and( itemFilter );
if (itemFilter.equals(cloneFilter)) {
    // the item might be in the bucket 
    // scan the bucket for the object that created the filter or perform
    // operations that are valid if the item is not in the bucket.
} else {
    // the item is not in the bucket
}
</code></pre>
<h2>
<a id="user-content-removing-items-from-a-bloom-filter" class="anchor" href="#removing-items-from-a-bloom-filter" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Removing Items From a Bloom Filter</h2>
<p>The standard Bloom Filter does not have a simple mechanism for removing items.  The only solution is to recalculate the filter from the items in the bucket.  There are extensions to the standard Bloom Filter, like the Counting Bloom Filter, that do have such mechanisms but we are not going to address them here.</p>

            </div>

        </div>

</div>