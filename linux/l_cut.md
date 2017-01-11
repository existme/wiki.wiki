# Cut
Remove or "cut out" sections of each line of a file or files.

## Syntax

```bash
cut OPTION... [FILE]...

echo "123,2323" | cut OPTION...
```

## Cut the field using a separator

cuts the second field using `,` separator

```bash
➜ echo "123,reza,125"|cut -f 2 -d ','
reza
```

Cuts the second and the third field using `,` separator

```bash
➜ echo "123,reza,125,126"|cut -f 2-3 -d ','
reza,125
```

Cuts the second and the 4th field using `,` separator

```bash
➜   echo "123,reza,125,126"|cut -f 2,4 -d ','
reza,126
```

Cuts the second field and every field after that using `,` separator

```bash
➜  echo "123,reza,125,126"|cut -f 2- -d ','
reza,125
```
## Cut the field from a character index

Cuts from the 2nd character to the 10th character

```bash
➜   echo "123,reza,125,126"|cut -c 2-10
23,reza,1
```

## Using a special output delimiter

```bash
➜   echo "123,reza,125,126"|cut -f 2,4 -d ',' --output-delimiter='*'
reza*126
```
To specify it on the command line, you must "protect" it from the shell. This is done differently depending on which shell you're using, but in the Linux default shell (bash), you can specify the tab character with `$'\t'`.

```bash
➜   echo "123,reza,125,126"|cut -f 2,4 -d ',' --output-delimiter=$'\t'
reza    126

➜   echo "123,reza,125,126"|cut -f 2,4 -d ',' --output-delimiter=$'\n'
reza
126

➜   cut -f 1,3 -d ':' --output-delimiter=$'\t\t\t' /etc/passwd
SYSTEM                  18
LOCAL SERVICE                   19
NETWORK SERVICE                 20
Administrators                  544
NT SERVICE+TrustedInstaller                     328384
```

## Using complement pattern
To cut by complement us the `--complement` option. Note this option is not available on the BSD version of cut. The `--complement` option selects the inverse of the options passed to sort.

```bash
echo 'foo' | cut --complement -c 1
oo
```

## Chain examples

### Number of directories
~~~bash
ls -la | cut -c 1 | grep d | wc -l
~~~

### 