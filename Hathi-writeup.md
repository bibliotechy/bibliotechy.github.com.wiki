Recieved Hathi Trust overalp report based on our heloding sent in 2018. A bit out of date, but still useful.

The file is a five column TSV file, with colums  
* oclc : the oclc number 
* local_id : the item ID that matched (not the mms id)
* item_type : mono(graph), multi(part), or serial
* Access: allow, deny or blank
* rights : many varieties

With the Emergency Temporary access, we will have access to all of the items listed as allow or deny. If the access column was empty, it means hathi does not have a copy of it, so there is nothing to link to.

I decided to split the data into the three data types using the wonderful csvkit

My commands were

```
cat overlap_20200316_temple.tsv | csvgrep -t -c 3 -m serial | csvgrep -c -4 -r ".+"
```
Breaking that down,
* `cat overlap_20200316_temple.tsv` :  we cat the file to allow other tools to treat it as stdin
  * `csvgrep -t -c 3 -m serial` : csvgrep is a tool from the csvkit toolkit. 
  * `-t` indicates it is tab delimted instead of comma delimited
  * `-c 3` indicates which column(s) we should search in
  * `-m serial` indicates the search term to use in the selected columns
* `csvgrep -c -4 -r ".+"` : we pipe it to another csvgrep process for more refinement
  * `-c 4` : column 4 (access) this time 
  * `-r “.+”` saerch with a regex that requires at least one character. Since a lack of value indicates that HT does not have the item, we just want to get items that have some value

This outputs a csv file that only includes the serials we are going to have access to through the ETAS program.

The I do the same for multi part and mono 

```
cat overlap_20200316_temple.tsv | csvgrep -t -c 3 -m multi | csvgrep -c -4 -r ".+"
```

```
cat overlap_20200316_temple.tsv | csvgrep -t -c 3 -m mono | csvgrep -c -4 -r ".+"
```


Next I run a quick csvstat on each output file to ensure the data looks how I expect it.  

```
csvstat  ht_overlap_mono.csv


  1. "oclc"

    Type of data:          Number
    Contains null values:  False
    Unique values:         637894
    Smallest value:        17
    Largest value:         1,019,844,429
    Sum:                   20,814,034,834,803
    Mean:                  27,028,546.319
    Median:                5,750,865.5
    StDev:                 77,658,357.791
    Most common values:    1,175,417 (24x)
                           1,199,723 (20x)
                           250,896 (20x)
                           260,205 (18x)
                           259,219 (16x)

  2. "local_id"

    Type of data:          Number
    Contains null values:  False
    Unique values:         764783
    Smallest value:        23,237,130,010,003,811
    Largest value:         23,427,799,980,003,811
    Sum:                   17,932,810,712,974,114,759,636
    Mean:                  23,287,066,098,637,166.669
    Median:                23,286,117,055,003,811
    StDev:                 29,532,593,582,807.78
    Most common values:    23,318,950,640,003,811 (3x)
                           23,308,001,580,003,811 (3x)
                           23,316,100,060,003,811 (3x)
                           23,323,166,490,003,811 (3x)
                           23,308,952,980,003,811 (3x)

  3. "item_type"

    Type of data:          Text
    Contains null values:  False
    Unique values:         1
    Longest value:         4 characters
    Most common values:    mono (770076x)

  4. "access"

    Type of data:          Text
    Contains null values:  False
    Unique values:         2
    Longest value:         5 characters
    Most common values:    deny (688662x)
                           allow (81414x)

  5. "rights"

    Type of data:          Text
    Contains null values:  False
    Unique values:         21
    Longest value:         15 characters
    Most common values:    ic (660454x)
                           pd (61592x)
                           und (27309x)
                           pdus (18164x)
                           ic-world (854x)
```
Particularly usefaul are the reports for item_type, access, and rights

All have no null values, as expected, indicating we do not have any non-HT items in our list

And the unique values for access, show us that the only two values present are allow and deny. Perfect.

Now that we have these three files, we can move on to the next step in our process.

Connecting the records to items in our solr index during the traject indexing process. 

Bu that’s for next time
Now it’s next time

I have downloaded the tsv of metadat of al of their records from https://www.hathitrust.org/hathifiles

Specifically, I downloaded hathi_full_20200201.txt.gz and hathi_field_list.txt 

I want the final file to have headers, so the first this I did was save `hathi_fieild_list.txt` to a new file called `hathi_with_headers` and then append the full record listing into that. To avoid unzipping the full record file first, I used gzcat

```gzcat hathi_full_20200201.txt.gz >> hathi_with_headers```

This file is about 6GB, so totally unwieldly to work with, so first thing I’m going to want to do is shrink it using some filtering. As this is another tsv file, csvkit to the rescue.

Since we previously split up our overlap files by type (mono, serial, and multi), we’re going to do the same for the full record list, hopefully to get this down to manageable set of chunks to work with. What’s odd though, is that hathis full record file uses a different set of terms of those types. The values are instead BK, SE, MP, which I interpret as Book, Serial, and MultiPart.

So, to get just the books from the hathi full record list I run

``` cat hathi_with_header | csvgrep -t -c 20 -m BK -z=1310720 > hathi_with_header_books.csv ```
Breaking that down
* `-t` : tab delimted
* `-c 20`: search in column 20, which in this case is bib_fmt
* `-m BK`: use BK as the search term in the bib_fmt column
* `-z=1310720`: csvkit has a default field size limit of 131072 characters, which apparently is too small for some Hathi Records. I multiplied the default by 10, just to be safe.

So, now filtered down to just the monographs, the file has shrunk to...3.4GB. :( MORE FILTERING

In truth, we probably only care about a few fields from the Hathi Records.
* Htid (column 1)
* Bib_key_id (column 4)
* Oclc_num (column 8)

So, let’s use csv cut to get limit that to just the data we want 
```
csvcut -z 1310720 -c 1,4,8 hathi_with_header_books.csv > hathi_with_header_books_minimal_columns.csv
```

Which bring us down to a respectable 400M. A 85% reduction in size is pretty good.

So...what to do now. We have 
* a list of all of our overlap items with 
  * oclc_num 
  * mms_id
  * A few more fields that no longer seem as relevant
* A list of all the books from Hathi with
  * htid: the hathi trust ID
  * bib_key_id: another identifier used by HT items
  * oclc_number

What we really want to get to is a list of all of the books from our overlap report with the Hathi Trust identifiers so we can link directly to them from our library catalog. The piece of data connecting these two lists of data is the oclc_num. If this were a SQL database we would join these two tables on oclc_num.

Luckily, csvkit has your back. `csvjoin` was built for exactly this kind of problem.

So I ran:

```
csvjoin -y 0 -c 1,3 ht_overlap_mono.csv hathi_with_header_books_minimal_columns.csv \
  > joined_overlap_hathi.csv
```

Breaking that down:
* `-y 0`: "Limit CSV dialect sniffing to the specified number of bytes." I think this helped with the bigger file
* `-c 1,3`: in csvjoin, the -c flag indicates the columns to join on respective to the files passed as the positional arguments. So in this case, use column 1 from `ht_overlap_mono.csv` and column 3 from hathi_with_header_books_minimal_columns.csv

Now, I'll be honest, `csvjoin` with big old files like this is not totally performant. It took probably 30 minutes for this to run on my five year old mac book pro. Definitely could have been faster, but the results were exaclt what I wanted.

A new file with the headers:
```oclc,local_id,item_type,access,rights,htid,ht_bib_key```
and a limited set of hathis IDs related to items in our overlap report.

Still clocks in at 65MB, so a little bigger than I'd hoped (I'd like to be able to load the full csv into memory). So I used csvcut again to excise the columns we don't need, specifically item_type,access, and rights. Down to 54M.

So now we have our list, but the number of records in the joined file doesn't match the number of records in the overlap report. Uh oh

running csvstat on the join file produces some interesting results

```
  1. "oclc"

	Type of data:          Number
	Contains null values:  False
	Unique values:         614893
	Smallest value:        17
	Largest value:         1,019,844,429
	Sum:                   22,870,059,918,856
	Mean:                  21,870,428.255
	Median:                3,452,022
	StDev:                 68,183,400.685
	Most common values:    1,175,417 (144x)
	                       265,046 (90x)
	                       711,022 (90x)
	                       217,758 (84x)
	                       259,219 (80x)

  2. "local_id"

	Type of data:          Number
	Contains null values:  False
	Unique values:         738527
	Smallest value:        23,237,130,010,003,811
	Largest value:         23,427,799,980,003,811
	Sum:                   24,351,650,953,430,935,189,377
	Mean:                  23,287,260,153,590,762.221
	Median:                23,286,331,370,003,811
	StDev:                 29,537,850,986,749.962
	Most common values:    23,304,874,110,003,811 (26x)
	                       23,251,931,190,003,811 (26x)
	                       23,322,074,210,003,811 (22x)
	                       23,280,098,830,003,811 (22x)
	                       23,293,578,800,003,811 (20x)

  3. "htid"

	Type of data:          Text
	Contains null values:  False
	Unique values:         843988
	Longest value:         25 characters
	Most common values:    mdp.39015072135042 (24x)
	                       mdp.39015000687783 (24x)
	                       mdp.39015005304780 (24x)
	                       mdp.39015066017032 (24x)
	                       mdp.39015064422515 (24x)

  4. "ht_bib_key"

	Type of data:          Number
	Contains null values:  False
	Unique values:         621654
	Smallest value:        9
	Largest value:         102,691,365
	Sum:                   6,990,695,082,524
	Mean:                  6,685,137.503
	Median:                1,503,187
	StDev:                 19,609,975.452
	Most common values:    1,452,934 (144x)
	                       3,838 (90x)
	                       427,209 (84x)
	                       1,109,812 (80x)
	                       1,274,588 (77x)

Row count: 1045707
```
