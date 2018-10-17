# Class Server

The class server provides the Game and the Class Playground Switch

nas.isi.jhu.edu

## Playground Switch

A reliable switch and an unreliable switch operate on the class server:

* Reliable 9900
* Unreliable 9910
* Game 9920

## SSH Tunnel

You cannot connect to these ports over the public internet. Instead, you will need to create an SSH tunnel.

    ssh -LXXXX:nas.isi.jhu.edu:9900 username@somehost.cs.jhu.edu

The XXXX should be replaced with a local port ON YOUR COMPUTER. Username and somehost should be replaced with your username on a CS machine, such as ugrad or masters.

What this tunnel does is create a port on your machine that gets forwarded THROUGH the cs machine to the nas machine's port. This, for example, is what my command looks like:

    ssh -L9900:nas.isi.jhu.edu:9900 sethjn@masters10.cs.jhu.edu

Once you have this done, you can create a new entry in your pnetworking. Your local pnetworking configuration basically needs a "placeholder" that represents remote switches. This placeholder is always "on", regardless of whether pnetworking is on or off, because it isn't a real process. It just represents the remote connection.

    pnetworking add class_reliable_switch switch remote 127.0.0.1 9900

Notice, we're connecting to localhost (127.0.0.1) instead of nas.isi.jhu.edu because we forwarded the port to our own machine.

Now, turn off your VNIC and connect it to class_reliable_switch. Turn it back on and try running echo test.

PLEASE NOTE: VNIC does not yet have good error handling when it cannot connect to the remote switch. If no packets get transmitted, let me know. It might be an error on my side, or you might not have your tunnel running.