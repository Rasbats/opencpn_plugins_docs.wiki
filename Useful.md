## Useful ##

Windows.centric.

# Git Bash #

git bash was used to edit the files obtained by the siteexport from the OpenCPN dokuwiki.

# Examples #

Replace text using sed:

 `$ find ./ -type f -print -exec sed -i 's/..\/..\/..\/manual/manual/gi' {} \;`

This was used to change paths to allow the adoc files to link with images.