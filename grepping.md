### Grep
One of the most powerful searching tools is also one of the oldest. `grep` allows 
the user to search line by line.

The following can find lines that contain instances of a bVII chord 
in a text file.

`grep 'bVII' my_text.txt

If we'd like to search through all of the text files in the directory, 
we can use the `*` operator.

`grep 'bVII' *.txt`

### Useful options

- `grep -v`: allows for an inverse search
- `grep -h`: suppresses the filename
- `grep -l`: lists only the filename
