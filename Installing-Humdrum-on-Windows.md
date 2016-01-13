Steps to installing Humdrum and Humextra on a windows computer

1. Check which version of Windows you are running
	* Click on the Start menu
* Click Computer
* Either click the System Properties button on the top OR right-click and select Properties
* Your version should be listed somewhere on the System Properties window (perhaps under System Type). It should be either 32- or 64-bit

2. Install Cygwin
	- Go to cygwin.com
 	- Click Install Cygwin in the directory on the left
        - **IMPORTANT** Read the instructions listed on this page, make sure you understand them
        - Click and run the setup link for your respective version of Windows (32- or 64-bit)
        - On the Cygwin Installation Setup
		* Click Next, make sure Install from Internet is selected, Click Next
		* Set a directory for Cygwin (I recommend leaving this defaut. I also recommend installing for all users), Click Next.
		* Set a local package directory (I once again recommend leaving this default), Click Next.
		* Make sure Direct Connection is selected (unless you need to install by proxy for some strange reason), Click Next.
		* Select an available Download Site (I recommend choosing a website that has "cygwin" somewhere in the URL), Click Next.
		* **IMPORTANT** Here you need to make sure you understood the instructions for Cygwin installation listed in step 2.c. Cygwin does not come with Git or GCC in its default installation so you will have to manually select those packages to install.
			* Make sure the All category says Default (if it says anything else, you can click the word to make it switch to something else. Do this until it says default), Click Next
			* The Cygwin Setup will then show you a list of packages which will need to be installed to in order to satisy the All default requirements, YOU ARE NOT DONE YET (you still need Git and GCC!), Click BACK
			* Type "git" into the Search bar, DO NOT HIT ENTER, it will search for the term on its own. If you do hit enter, you will need to click BACK and start this step over again
			* Change the Default settings for every catagory that is found EXCEPT FOR ALL to Install, Click Next. 
			* You should notice there are now more packages that need to be installed on this screen, that means you did it right! Click BACK
			* Type "gcc" into the Search bar, DO NOT HIT ENTER, it will search for the term on its own. If you do hit enter, you will need to click BACK and start this step over again
			* Change the Default settings for every catagory that is found EXCEPT FOR ALL to Install, Click Next.
			* You should notice there are even more packages that need to be installed on this screen, you should be ready to install Cygwin now! Click Next and start the download.
		- When setup is finished, you should now have Cygwin on your computer, you will need to test it to make sure git and gcc were installed correctly

3. Check for git and gcc
	* Start Cygwin
	* Type
```shell
		which git
```
	* The terminal should reply with the folder location of git which might be different for you but should be something like "usr/bin/git"
	* If the terminal does not recognize git or cannot find git, you will need to go back to step 2 and reinstall Cygwin with only the git catagories selected as Install (ignore reinstalling All and gcc)
	* Repeat step 3.a-b if necessary
	* In Cygwin, type
		which gcc
	* The terminal should reply with the folder location of gcc which might be different for you but should be something like "usr/bin/gcc"
	* If the terminal does not recognize or cannot find gcc, you will need to go back to step 2 and reinstall Cygwin with only the gcc catagories selected as Install (ignore reinstalling All and git)
        * **IMPORTANT** You will need to cycle through steps 2 and 3 until your Cygwin terminal replies with a folder location for git and gcc. Don't even bother continuing until Cygwin knows where git and gcc are.
	
4. Installing Humdrum
	Here you can just follow the instructions on humdrum.org/install/github/ if you like.
	* Refer to the install page of humdrum.org, follow the list of commands given in the first table.
	* type

```shell 
		cd (wherever you want to install humdrum)
		git clone --recursive https://github.com/humdrum-tools/humdrum-tools/
		cd humdrum-tools
		make update
		make install
		make regression
		make data
		make doc
```
