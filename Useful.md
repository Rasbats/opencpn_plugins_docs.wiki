Windows.centric.

# Git Bash #

git bash was used to edit the files obtained by the siteexport from the OpenCPN dokuwiki.

# Powershell #

This windows app was used to build the website pages.

`PS C:\Users\Mike\Documents\GitHub\opencpn_plugins_docs> antora site.yml --stacktrace`


# Examples: #

# Replace text using sed:

 `$ find ./ -type f -print -exec sed -i 's/..\/..\/..\/manual/manual/gi' {} \;`

This was used to change paths to allow the adoc files to link with images.

[https://stackoverflow.com/questions/525592/find-and-replace-inside-a-text-file-from-a-bash-command](https://stackoverflow.com/questions/525592/find-and-replace-inside-a-text-file-from-a-bash-command)

Search and replace text.

[https://unix.stackexchange.com/questions/78625/using-sed-to-find-and-replace-complex-string-preferrably-with-regex](https://unix.stackexchange.com/questions/78625/using-sed-to-find-and-replace-complex-string-preferrably-with-regex)

# Deleting files recursively

[https://askubuntu.com/questions/377438/how-can-i-recursively-delete-all-files-of-a-specific-extension-in-the-current-di](https://askubuntu.com/questions/377438/how-can-i-recursively-delete-all-files-of-a-specific-extension-in-the-current-di)

# Pandoc

Used for conversion of html to adoc.

[https://pandoc.org/MANUAL.html](https://pandoc.org/MANUAL.html)

`$ find ./ -iname "*.html" -type f -exec sh -c 'pandoc "${0}" -o "./$(basename $`
`{0%.md}.html)"' {} \;`

[https://stackoverflow.com/questions/26126362/converting-all-files-in-a-folder-to-md-using-pandoc-on-mac](https://stackoverflow.com/questions/26126362/converting-all-files-in-a-folder-to-md-using-pandoc-on-mac)

### Convert html to dokuwiki text:

One file:

`$ pandoc -s -r html https://www.dokuwiki.org/tips:htmltowiki -t dokuwiki > tips
.txt`

Many files:

`$ find ./ -iname "*.html" -type f -exec sh -c 'pandoc -t dokuwiki "${0}" -o  ".`
`/$(basename ${0%.html}.txt)"' {} \;`

### Convert GitHub markdown to asciidoc:

`$ find ./ -iname "*.md" -type f -exec sh -c 'pandoc -t asciidoc  "${0}" -o  "./`
`$(basename ${0%.md}.adoc)"' {} \;`