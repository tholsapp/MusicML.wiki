## View csv file from command line
```
cat file.csv | sed -e 's/,,/, ,/g' | column -s, -t | less -#5 -N -S
```
taken from: https://chrisjean.com/view-csv-data-from-the-command-line/