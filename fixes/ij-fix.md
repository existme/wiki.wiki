#Intellij Fixes

## Using Cygwin's bash terminal in a JetBrains IDE

Go to the `settings->tools->terminal` in the "Shell Path" field write: `C:\cygwin64\bin\zsh.exe`.
Then open your `.zshrc` file and add the following line:

~~~bash
cd $OLDPWD
~~~
 
