Here is a small tool that is helpful in reformatting old code. [Astyle](http://astyle.sourceforge.net/) is nifty automatic source code reformatter and an indenter. Follow the guide to give a face lift to your old code and help keep the repository code clean and stylish.  

First thing first. Install astyle using the default package manager for your operating system. Here is an example for ubuntu:   

     sudo apt-get install astyle

Download the version of the astyle configuration file, astylerc, from the repository and copy it to your home folder as a hidden file. Since the style file is being tracked, you can just issue the following command from your local git repository. This is a one time deal, unless someone proposes a new change and updates the configuration file.  

     cp astylerc ~/.astylerc

It is suggested that you to read different styling options found under their [website](http://astyle.sourceforge.net) and see if there is anything that needs changes. The configuration file lists a set of reasonable styling options for this code base. Issue the following command to reformat your source code.  

    astyle <source-code-to-reformat>

That's pretty much it. Shoot an email to Thoshitha if you have questions or comments.  
