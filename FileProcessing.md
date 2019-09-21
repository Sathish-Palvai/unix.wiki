### USING COMM Command
Use `comm -12 file1 file2` to get common lines in both files.

You may also need your file to be sorted to `comm `to work as expected.

`comm -12 <(sort file1) <(sort file2)`
From man comm:

`-1     suppress column 1 (lines unique to FILE1)`
`-2     suppress column 2 (lines unique to FILE2)`

### USING GREP Command
grep command you need to add -x option to match the whole line as a matching pattern. The F option is telling grep that match pattern as a string not a regex match.

`grep -Fxf file1 file2`

### USING AWK Command

`awk 'NR==FNR{seen[]=1; next} seen[]' file1 file2`

This is reading the whole line of file1 into an array called seen with the key as the whole line (in awk the $0 represent the whole current line).

We used NR==FNR as a condition to run its followed block only for first input fle1, not file2 because NR in awk refers to the current processing line number and FNR is referring to the current line number in all inputs. so NR is unique for each input file but FNR is unique for all inputs.

The next is there telling awk do not continue rest code and start again until NR wan not equal with FNR that means all lines of file1 read by awk.

Then next seen[$0] will only run for the second file2 and for each line in file2 will look into the array and will print that line where it does exist in array.

### USING SORT AND UNIQ Command

`sort file1 file2|uniq -d`
This will print both files sorted then uniq -d will print only duplicated lines. BUT this is granted when there is NO duplicated lines in both files themselves, else below is always granted even if there is a lines duplicated within both files.

`uniq -d <(sort <(sort -u file1) <(sort -u file2))`