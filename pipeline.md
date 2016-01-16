### The Pipe

A "pipe" in unix is simply a vertical bar ("|"). It serves as a sort of conjunction
for your script, allowing you to pass the output of one tool into the input of another. 
For example, say I'm given the following two sentences in a file called `autos`:

* This car is green.   
* That van is green.   
* Another van is red.  

If I want to find green, I can simply `grep 'green' autos` and both lines will be returned. If, however, 
I want to limit my search to vans, I can use a pipe: `grep 'green' autos | grep 'van'` and only the second line will be returned.