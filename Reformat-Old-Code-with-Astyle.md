Here is a small tool I found on internet that you might find useful in reformatting your old code. [Astyle](http://astyle.sourceforge.net/) is nifty automatic source code reformatter and an indenter. Follow the guide to give a face lift to your old code and help keep the repository code clean and stylish.  

First thing first. You need to install astyle using your default package manager. I use ubuntu, so for me, it's the following:  

     `sudo apt-get install astyle`

Download my version of the astyle configuration file, astylerc, from the repository and copy it to your home folder as a hidden file. Since the style file is being tracked, you can just issue the following command from your local git repository. This is a one time deal, unless someone propose a new change and updates the configuration file.  

    `cp astylerc ~/.astylerc`

I suggest you to read different styling options found under their [website](http://astyle.sourceforge.net) and see if there is anything that needs changes. Just keep me posted. The configuration file lists what I think as a reasonable set of styling options. Issue the following command to reformat your source code.  

    `astyle <source-code-to-format>`

That's pretty much it. Let me know if you have questions or comments.  
