Generally the supported minimal specs that we try to ensure here are:

For the Utility type software:

- RISC OS 3.10 with 8MB RAM and ARM 3 CPU with at least 8MB free disk space

For the Applications type software:

- RISC OS 3.60 with 16MB RAM and ARM 610 CPU with at least 16MB free disk space

**Please Note:** These minimal specs are suggested, but some repository may have much higher minimal specs, so make sure you always read in full the README.md provided with each and every repository!

Also please note that the specs above are to run software, not to build it. To build software the minimal specs are the ones provided with your chosen compiler/interpreter and the building system.

We encourage however the adoption of RISC OS 5 as a modern incarnation of the original Acorn RISC OS Operating system, also because it supports much higher spec hardware which is also way cheaper (Raspberry Pi 1, 2, 3 and 4/400) than trying to purchase an old Archimedes or a RiscPC on ebay these days!

Also, RISC OS 5 has been going through a lot more debugging and bug-fixing than previous releases of RISC OS, and so it results to be more stable and therefore is highly recommended for new users.

## For Users

### What if I wish to use a given tool/app/repository on an unsupported system?

All our software is provided as is, we only can help with the supported environments and, due the small size of this community, we may not be "the Flash" at responding to your request for help. So, while you are free to try and use the software wherever you want, please make sure to request for help only for the supported environments for each repository.

In many cases, repositories offer a forum feature (called Discussions), you can post for your issues there when using the software in a non supported environment, as long as, such environment is running RISC OS operating system. There might be other users doing the same as you and they may have found a solution for your issue. The official Issues forms are only for the supported environments for each repository, thanks.

## For Developers

### What if I own only a Raspberry Pi with RISC OS 5?

That is not a problem at all, just please ensure the minimal specs for your code/repository are clearly stated on the README.md file of your repository and they report: 

- Which OS release 
- Which hardware specs 

your software has been tested for.
