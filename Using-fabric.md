[Fabric](http://www.fabfile.org) is a python library that allows you to run batches of commands on multiple servers in rapid succession. FREEDM comes bundled with 2 sets of fabric scripts to aid in deploying the DGI instances to your network. The first, freedm.py is a general purpose script for launching the LineClient and DGI Instances.  The second, "supercluster" is considered more advanced and requires editing before it can be used.

Since fabric uses SSH to perform its work, all target machines must have SSH enabled.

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

## Configuring freedm.py

freedm.py uses the file dgi.cfg to configure itself. Here is a sample configuration file:

    [host0]
    host=192.168.56.101
    [host1]
    host=192.168.56.102
    [lineserver]
    enable=false
    host=lineserverhost
    [options]
    path=~/FREEDM
    keyfile=/home/scj7t4/.ssh/id_dgi

freedm.py assumes all broker instances can be found under that same path on their target machines, in this case ~/FREEDM.

### Hosts section
Each node that will start a DGI instance is given a section. The script will look for hosts sequentially, starting with host0,host1,host2 etc. until it cannot find a section. Each host only has one configuration option which is the hostname that the script should SSH into.

### Lineserver Section
When enable is set to true, the script will start the line server on the machine specified by host. After doing so, it will wait for key press before launching DGIs. Note that this will use SSH to launch the LineServer process.

### Options Section
path specifies where the DGI base dir can be found on each machine. keyfile specifies the private key to use to authenticate with the hosts and lineserver.

## Invoking Fabric

From the fabric directory under broker, invoke the following command, assuming python is the command to launch python2 on your system:

    $ python fabric.py

The script will test the connections by querying the endpoints for their uuids. From there, if you have enabled the Line Server, it will invoke that and wait for a key press. Lastly, it will launch all the DGI instances you have configured.

You can terminate the script at any point by pressing CTRL+C. The script will attempt to perform a `killall PosixBroker` on the target machines before exiting.
