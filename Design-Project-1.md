# Design Project 1


### Introduction
For design project 1, I had a couple of objectives that I wanted to meet, mostly the "building block" pieces - I wanted to establish some foundational knowledge as well as the loose structure of what my Capstone will look like. That way, for future design projects, I would have a clearer goal of what should be completed when. I plan for this to be a robust piece of hardware and software, so I want this sub-project to give clear deliverable.

### Pre-Step - backupbuddy Setup (written 10/12)
For now, the first things to setup were some ground-level things. Primarily, this involved setting up my Raspberry Pi to be remote accessible via SSH. In order to do this, I used PuTTy to create a RSA keypair, and downloaded openssh-server on my Raspberry Pi. I created a new sudo user in my name and disabled login using the root user. Then, I created the .ssh/authorized_keys file and copied my public key in via a remote PuTTy session. I used PuTTy because its open-source and real easy to use. Once this was done, I used Pageant to authorize my use of the private key, since the key I had created using PuTTyGen was passphrase protected. I cloned my way into my github repository, and set about further setup. 

### Pre-Step Part 2: Ubuntu Core (written 10/13)
It turns out that raspbian is not an ideal operating system - its not compatible with many normal packages that we've been trying to install - like powershell, which is kind of important for my project planning to leverage PowerCLI. So, instead I've decided to install a new OS on the Pi - Ubuntu Core. This is a lightweight version of Ubuntu designed specifically for IoT devices, so I figured this would probably be ideal for a small machine. Ubuntu Core doesn't even use users to login - it leverages SSH keys and a service called Canonical to authenticate into the system, which is basically what I had set up already on the Raspbian OS via PuTTy. 