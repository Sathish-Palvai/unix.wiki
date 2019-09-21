**The “-c” flag provides a grand total usage disk space at the last line. If your directory taken 674MB space, then the last last two line of the output would be.**

`[root@tecmint]# du -ch /home/tecmint`

`40K     /home/tecmint/downloads`
`4.0K    /home/tecmint/.mozilla/plugins`
`4.0K    /home/tecmint/.mozilla/extensions`
`12K     /home/tecmint/.mozilla`
`12K     /home/tecmint/.ssh`
`673M    /home/tecmint/Ubuntu-12.10`
`674M    /home/tecmint`
`674M    total`

**The below command calculates and displays the disk usage of all files and directories, but excludes the files that match given a pattern. The below command excludes the “.txt” files while calculating the total size of diretory. So, this way you can exclude any file formats by using the flag “-–exclude“. See the output there is no txt files entry.**

`[root@tecmint]# du -ah --exclude="*.txt" /home/tecmint`


**Display the disk usage based on a modification of time, use the flag “–time” as shown below.**

`[root@tecmint]# du -ha --time /home/tecmint`

NAME
       du - estimate file space usage

SYNOPSIS
       du [OPTION]... [FILE]...
       du [OPTION]... --files0-from=F

DESCRIPTION
       Summarize disk usage of each FILE, recursively for directories.

       Mandatory arguments to long options are mandatory for short options too.

       -0, --null
              end each output line with 0 byte rather than newline

       -a, --all
              write counts for all files, not just directories

       --apparent-size
              print apparent sizes, rather than disk usage; although the apparent size is usually smaller, it may be larger due to holes in ('sparse') files, internal fragmentation, indirect blocks, and the like

       -B, --block-size=SIZE
              scale sizes by SIZE before printing them; e.g., '-BM' prints sizes in units of 1,048,576 bytes; see SIZE format below

       -b, --bytes
              equivalent to '--apparent-size --block-size=1'

       -c, --total
              produce a grand total

       -D, --dereference-args
              dereference only symlinks that are listed on the command line

       -d, --max-depth=N
              print the total for a directory (or file, with --all) only if it is N or fewer levels below the command line argument;  --max-depth=0 is the same as --summarize

       --files0-from=F
              summarize disk usage of the NUL-terminated file names specified in file F; if F is -, then read names from standard input

       -H     equivalent to --dereference-args (-D)

       -h, --human-readable
              print sizes in human readable format (e.g., 1K 234M 2G)

       --inodes
              list inode usage information instead of block usage

       -k     like --block-size=1K

       -L, --dereference
              dereference all symbolic links

       -l, --count-links
              count sizes many times if hard linked

       -m     like --block-size=1M

       -P, --no-dereference
              don't follow any symbolic links (this is the default)