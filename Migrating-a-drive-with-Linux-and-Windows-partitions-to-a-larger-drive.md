**[This is a document in progress, it's not finished.]**

These notes describe replacing the SSD on my [Dell XPS 15 with Linux and Windows](https://github.com/rcasero/doc/wiki/Ubuntu-linux-on-Dell-XPS-15-(9560)) by a bigger one, but they could apply to other systems with a Windows/Linux dual boot.

**Use at your own risk!**

# What do we want to do?

I have a Dell XPS 15 with a 512 GB SSD, and would like to upgrade it to a 1TB Samsung SSD.

I have the original Windows 10 Pro install that came with the laptop. I shrunk the Windows partition to make space for Ubuntu. Now the laptop has `grub2` dual boot with Windows or Linux. I sometimes launch the native Windows from Linux using a VirtualBox raw disk configuration, as described in ["Ubuntu linux on Dell XPS 15 (9560)"](https://github.com/rcasero/doc/wiki/Ubuntu-linux-on-Dell-XPS-15-(9560)).

There are two main steps:
1. Clone the old SSD to the new SSD
1. Expand the Windows and Linux partitions without breaking the boot system

# Warranty considerations

(This is only of interest for people who own a Dell XPS, the rest can skip this section).

I cannot give legal advice, so check with Dell for your particular machine. I had heard that opening the laptop would break some internal seals, and then the warranty would be void. But I asked Dell specifically about that, and a representative told me that replacing the SSD would not void the laptop's warranty. Only the new SSD would not be covered by Dell's warranty. 

However, I got the laptop via the University, and work in Government research now, so maybe we have some special arrangement. I don't know. 
