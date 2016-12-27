#git

# Bypass authentication in a git repo
To bypass authentication in a git repo, add a file named `.netrc` ,
to the root of the repo, and add the following parameters to it:
~~~sh
machine github.com login <username> password <password>
~~~

**note:** at least with cygwin the .netrc file doesn't work unless it is located in the home folder.

**update:** it appears that the same applies to unix after some updates

# .gitignore
This page has many different samples for how to fill-in your patterns in
a .gitignore file: [VisualStudio.gitignore][vs-ignore]


[vs-ignore]: https://github.com/github/gitignore/blob/master/VisualStudio.gitignore