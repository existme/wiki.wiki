# Sed
Sed is a stream editor.

Tutorial pages:

- [Sed - An Introduction and Tutorial by Bruce Barnett][sed-t1]

Command  |   Description    | Sample
---------|------------------|---------------------------------------------
S        | Replace          | `echo day | sed s/day/night/`
         |                  | 

# Commands
There are four parts to this substitute command in for example `sed s/day/night/:

Command  |   Description    
---------|------------------
`s`      | Replace command          
`/../../`| Delimiter
`day`    | Regular Expression Pattern Search Pattern          
`night`  | Replacement string          


## Replace
Samples:
~~~bash
$ echo Sunday | sed s/day/night/
Sunnight

$ echo day | sed 's/day/night/'
Sunnight

# Search pattern is regular expression so it will replace it only once per line
$ echo "one-One-one-One" | sed s/one/two/
two-One-one-One

~~~


[sed-t1]: http://www.grymoire.com/Unix/Sed.html#uh-0