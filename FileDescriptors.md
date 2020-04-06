### File Descriptors 

* Every process has a file descriptor associated with it, a process can open all sort of files like
/dev files , UNIX Sockets, Network sockets, Library files /lib /lib64 etc
 
```
lsof -p PID
lsof -a -p PID
```
OR
```
 cd /proc/PID/fd
```


* STDIN **0<**   

Redirect the SDTIN (instead of keyboard use file):
`$ sort < file`
`$ sort 0< file`


* STDOUT **1>**

Redirect STDOUT (instead of screen output to file)
`$ ls -ltr 1> list_file`. 


Redirect STDIN to `cat` until EOF is reached and then STDOUT to file
```bash
$ cat << EOF > inputfile.txt
```

* STDERR **2>**  

`$ find / -name "*coda" 2> /dev/null`

```bash
$ find / -name "*go*" > search_results 2> /dev/null

%Redirect the content of unsorted to STDIN for sort and to STDOUT
$ sort < ~/unsorted.content > sorted.content
```

* Joining `&`
