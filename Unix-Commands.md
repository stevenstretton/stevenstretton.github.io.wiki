# grep

To search using unix command, enter the following:

`find / -type f -name File.java`
Count occurrences of a specific word (e.g. Build)

`grep -o 'build' pom.xml | wc -l`

Exclude text

` grep --invert-match "total"`


# find

FInd all files with specific type

`find . -name "*.java" -print`

Find all files and show the number of lines each file has:

` $ find . -name "*.java" -exec wc -l {} + `


Find all files and show the number of lines each files has in ascending order:

`find . -name "*.java" -exec wc -l {} + | grep --invert-match "total" | sort -n`

Find all files and show the number of lines each files has in descending order:

`find . -name "*.java" -exec wc -l {} + | grep --invert-match "total" | sort -r`

# Piping

commands can be piped:

`INPUT | OUTPUT (note: piping can taks in two or more outputs e.g. INPUT | OUTPUT | OUTPUT )`


