[Fabric](http://www.fabfile.org) is a python library that allows you to run batches of commands on multiple servers in rapid succession. FREEDM comes bundled with 2 sets of fabric scripts to aid in deploying the DGI instances to your network. The first, freedm.py is a general purpose script for launching the LineClient and DGI Instances.  The second, "supercluster" is considered more advanced and requires editing before it can be used.

## Getting Your Key On

freedm.py works best when it is setup to use public key authentication. To do this, you should begin by generating a passwordless SSH key that will only be used for starting your DGI instances. I am using the file id_dgi in this example, but anything other than id_rsa should be fine. This procedure should be performed on the machine you intend to run freedm.py from.

     $ ssh-keygen
     Enter file in which to save the key (/home/scj7t4/.ssh/id_rsa): /home/scj7t4/.ssh/id_dgi
     Enter passphrase (empty for no passphrase): 
     Enter same passphrase again:
     The key fingerprint is:
     5c:61:a8:d4:19:94:19:69:ef:ea:30:0e:5b:54:27:89 scj7t4@SPECTRENIX
     The key's randomart image is:
     +--[ RSA 2048]----+
     |       o+Oo      |
     |      ..Oo .     |
     |     .Eo+.o      |
     |      .o +.      |
     |      . S.       |
     |     .    .      |
     |    . +  .       |
     |     = o.        |
     |    . ...        |
     +-----------------+

This will generate a RSA public/private key pair. Next, you need to append the public key (/home/scj7t4/.ssh/id_dgi.pub in this case) to the .ssh/authorized_keys2 file on your target machines. This can be done easily by scping the key to the target machine:

    $ scp /home/scj7t4/.ssh/id_dgi.pub targetmachine:~/tmp.pub

Then after SSHing into the target machine

    $ cat ~/tmp.pub >> ~/.ssh/authorized_keys2

Then you can confirm it was placed successfully:

    $ cat ~/.ssh/authorized_keys2

And remove the temporary file if you are all finished.

    $ rm ~/tmp.pub

Note that you need to do this on each of the machines. Lastly, to confirm that it worked, from the machine with private key:

    $ ssh targetmachine

Which should login without prompting you for a password.



