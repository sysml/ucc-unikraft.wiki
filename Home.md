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

A Unikraft build is mostly consisting of a combination of multiple repositories. We differentiate them into: (1) Unikraft, (2) external libraries, (3) application.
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

Clone the following repositories with Git (`git clone <URL> <DESTINATION PATH>`):
* Unikraft base repository directly under your workspace root: 
  Use this [fork](https://github.com/sysml/ucc-unikraft) of the [upstream repo](http://xenbits.xen.org/gitweb/?p=unikraft/unikraft.git;a=summary) for this tutorial.
* External libraries into a `libs` subdirectory:
  * newlib: [upstream repo](http://xenbits.xen.org/gitweb/?p=unikraft/libs/newlib.git;a=summary)
  * lwip: Use this [fork](https://github.com/sysml/ucc-lwip) of the [upstream repo](http://xenbits.xen.org/gitweb/?p=unikraft/libs/lwip.git;a=summary)
* Applications into a `apps` subdirectory:
  * helloworld: [upstream repo](http://xenbits.xen.org/gitweb/?p=unikraft/apps/helloworld.git;a=summary)
  * webserver: [GitHub](https://github.com/sysml/ucc-webserver)

Make sure that the directory structure under your workspace is exactly the same as shown in the overview ahead (e.g., call the folder of the cloned Unikraft repository `unikraft`)

## Your first Unikernel

### Configuring
After you cloned the repos, go to the `helloworld` application and run `make menuconfig` for running the configuration. Unikraft uses the same configuration system as the Linux kernel (Kconfig). We will build Unikraft images for Xen, KVM, and Linux, so first step would be to go to `Platform Configuration` menu and make the following changes:
* select `Xen guest image`
* select `KVM guest`
* select `Linux user space`
Under `Library configuration` we also need to choose a scheduler: select `ukschedcoop`.

### Building
Afterwards, save your configuration and build the image with typing `make`. The build system will create three binaries, one for each platform:
```
$> ls -sh build/
 [...]
 88K helloworld_kvm-x86_64
 40K helloworld_linuxu-x86_64
 72K helloworld_xen-x86_64
 [...]
```

### Running