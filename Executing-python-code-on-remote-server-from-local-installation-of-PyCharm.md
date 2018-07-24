[PyCharm's professional edition](https://www.jetbrains.com/pycharm/download/) allows you to write python code on a local machine (e.g. laptop), and execute it on a remote machine (e.g. a server with several GPUs) via ssh.

Erik Hallström wrote a post (["Work remotely with PyCharm, TensorFlow and SSH"](https://medium.com/@erikhallstrm/work-remotely-with-pycharm-tensorflow-and-ssh-c60564be862d)) about this in Nov 2016.

This document is a small update on some aspects of that post, as well as explaining how to create a tunnel if the server is behind another server. 

*Note:* I'm going to explain what to do in the following particular cases, although I think it'd be easy to adapt my instructions to other cases: 
 * Ubuntu Linux locally, and some form of Linux in the servers.
 * You need to go through a login server before you can connect to the server with the GPUs.
 * [Conda local environments](https://conda.io/docs/user-guide/tasks/manage-environments.html) to install python packages.

In the instructions below, I'm going to use the notation:

* `little:`: name of your local machine, e.g. laptop (this name doesn't matter).
* `login_server.com`: name of a remote login server. This server has no GPUs, and is only used for logins. In this example, you need to ssh to this server before you can ssh to the server with the GPUs.
* `gpu_server`: name of a remote server with GPUs. This server sits behind `login_server.com`, and you cannot ssh directly to it. Instead, you need to ssh to `login_server.com`, and from there you can ssh to `gpu_server`
* `person`: username (for simplicity, we assume the same in both servers).

## Installing PyCharm

1. Buy the professional version of PyCharm, or [download the trial version for free](https://www.jetbrains.com/pycharm/download). If your machine has the program `snap` installed, you can do this with
```
sudo snap install pycharm-professional --classic
```

2. If you don't have `snap`, download the tarball e.g. `pycharm-professional-2018.1.4.tar.gz` to some local directory, e.g. `~/Software`, and untar it
```
tar xvzf pycharm-professional-2018.1.4.tar.gz
```

3. You need to install PyCharm both in your local machine (e.g. laptop), and in the server where you want to run your code. If the server doesn't have a browser, you can copy the tarball from your local machine to the server using `scp`.

4. Run PyCharm in both the local machine and the server, so that configuration files are created. If you installed PyCharm with `snap`, you can launch `pycharm-professional` from the command line. If you installed it with the tarball,
```
cd Software/pycharm-2018.1.4/bin/
./pycharm.sh
```

## Setting up an ssh tunnel

Because `gpu_server` is behind `login_server`, and PyCharm doesn't let you specify jumps from server to server, we need to set up an ssh tunnel, that transparently sends traffic from your local machine to `gpu_server` via `login_server`.

1. Open a terminal on your local machine, and run (don't kill the terminal or the tunnel will die!)
```
ssh -fN -L 5000:gpu_server:22 person@login_server.com
```

This will start a background process that directs the traffic sent to port 5000 of `localhost` to port 22 (default ssh port) of `gpu_server` via your credentials in `login_server`. You don't need to worry about the password now.

