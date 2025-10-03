Have you ever encountered this situation—the data given to you by the neighboring team is always a complete mess. The folders are nested several layers deep, with thousands of data files, and you have no idea whether all of these files are actually data or if there are other irrelevant files mixed in.

In such cases, I usually check the file extensions. For example, if specimen photos have `.txt` or `.xlsx` files, that’s definitely not acceptable. Let me introduce a small command-line tool I developed called `extensions`. When you run this command in any directory, it recursively scans all files in that folder, identifies the file extensions, and prints them out.

```
$ cd plants
$ extensions
.JPG
.asd
.jpg
.ply
.rar
.raw
.tif
.txt
```