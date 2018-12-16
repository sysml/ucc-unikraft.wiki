# UCC2018 Unikraft Tutorial

## Testing Infrastructure

For this tutorial you need a KVM and a Xen host in order to run Unikraft. We have prepared a pair of hosts for you to play with. Get login data from the tutorial staff.

* When using Linux, you can simply login to your machine pair with:
```
ssh root@ucc-unikraft.nlehd.de -p <PORT>
```
* Windows users can use [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) to do a login. Set the hostname to `ucc-unikraft.nlehd.de` and the port according to your coupon. You should get asked for the username (type `root`) and password when opening the connection.

## Cloning Repositories

You can easily build Unikraft Unikernels on your Linux host. If you have all tools and libraries installed to compile a Linux kernel you are ready to do this with Unikraft, too. Alternatively, you can directly compile Unikraft on the testing infrastructure that you got access too. It has compiler, tools, and necessary libraries pre-installed.

A Unikraft build is most of the time consisting of a combination of multiple repositories. We differentiate them into: (1) Unikraft, (2) external libraries, (3) application.
The build system assumes them organized in the following structure as default:

```
my-workspace/
├── apps/
│   └── helloworld/
│   └── webserver/
├── libs/
│   ├── lwip/
│   └── newlib/
└── unikraft/
```

Clone the following repositories with Git (`git clone <URL>`):
* Unikraft base repository directly under your workspace root: 
  Use this [fork](https://github.com/sysml/ucc-unikraft) of the [upstream repo](http://xenbits.xen.org/gitweb/?p=unikraft/unikraft.git;a=summary) for this tutorial.
* External libraries into a `libs` subdirectory:
  * newlib: [upstream repo](http://xenbits.xen.org/gitweb/?p=unikraft/libs/newlib.git;a=summary)
  * lwip: Use this [fork](https://github.com/sysml/ucc-lwip) of the [upstream repo](http://xenbits.xen.org/gitweb/?p=unikraft/libs/lwip.git;a=summary)
* Applications into a `apps` subdirectory:
  * helloworld example: [upstream repo](http://xenbits.xen.org/gitweb/?p=unikraft/apps/helloworld.git;a=summary)
  * webserver example: [GitHub](https://github.com/sysml/ucc-webserver)