Sometimes the sequences we receive are in plain text format, for example:

```
aacattatatttcatttttggagcatgagctggaatagta
ggaacatctcttagaattctaattcgaactgaattaggac
atccaggagccttaattggagatgatcaaatttataatgt
aattgtaacagctcacgcatttgtaataattttttttata
```

However, many analysis tools require the input data to be in `FASTA` format. In such cases, we need to convert the plain text above into the `FASTA` format.

Some might say, isn't it simple? Just add `>seq1` at the beginning of the first line. Yes, converting a single file to `FASTA` format is straightforward. But what if you have many such files? This is where `tofa` comes in handy.

`tofa` is a small command-line tool that supports one or multiple files, as well as wildcards:

```
$ tofa seq1.txt
$ tofa seq1.txt seq2.txt
$ tofa *.txt
```

The sequence ID is based on the file name. For example, running `tofa seq1.txt` will generate a file in the same directory as `seq1.txt` (with the same name), and the sequence ID will be `seq1`:

```
>seq1
aacattatatttcatttttggagcatgagctggaatagta
ggaacatctcttagaattctaattcgaactgaattaggac
atccaggagccttaattggagatgatcaaatttataatgt
aattgtaacagctcacgcatttgtaataattttttttata
```