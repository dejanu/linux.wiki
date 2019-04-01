### File Descriptors 

* STDIN 0  <   
`$ sort < file_content`

* STDOUT 1 > >>
```bash
%Redirect STOUT to file
$ cat > inputfile.txt
$echo 'write_to_file1 >> inputfile.txt
```
* STDERR 2  `$ find / -name "*coda" 2> /dev/null`

```bash
$ find / -name "*go*" > search_results 2> /dev/null

%Redirect the content of unsorted to STDIN for sort and to STDOUT
$ sort < ~/unsorted.content > sorted.content
```