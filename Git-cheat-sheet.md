```
mkdir demo && cd demo
mkdir libs apps
git clone https://xenbits.xen.org/git-http/unikraft/unikraft.git
cd unikraft && git checkout staging && cd ..
cd libs
git clone https://xenbits.xen.org/git-http/unikraft/libs/newlib.git
cd newlib && git checkout staging && cd ..
git clone https://xenbits.xen.org/git-http/unikraft/libs/lwip.git
cd newlib && git checkout staging && cd ..
cd ../apps
git clone https://xenbits.xen.org/git-http/unikraft/apps/helloworld.git
cd helloworld && git checkout staging && cd ..
git clone https://xenbits.xen.org/git-http/unikraft/apps/httpreply.git
```