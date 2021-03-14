## Useful ##

Windows.centric.

# Git Bash #

git bash was used to edit the files obtained by the siteexport from the OpenCPN dokuwiki.

# Powershell #

This windows app was used to build the website pages.

`PS C:\Users\Mike\Documents\GitHub\opencpn_plugins_docs> antora site.yml --stacktrace`


# Examples #

Replace text using sed:

 `$ find ./ -type f -print -exec sed -i 's/..\/..\/..\/manual/manual/gi' {} \;`

This was used to change paths to allow the adoc files to link with images.

[https://stackoverflow.com/questions/525592/find-and-replace-inside-a-text-file-from-a-bash-command](https://stackoverflow.com/questions/525592/find-and-replace-inside-a-text-file-from-a-bash-command)