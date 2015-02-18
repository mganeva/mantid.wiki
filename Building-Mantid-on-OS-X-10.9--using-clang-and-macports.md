1. Install Xcode and macports following the instructions on https://guide.macports.org/chunked/installing.html

2. Install Mantid prerequlistes via `sudo port install package_name `
Mantid prerequlistes can be found in https://github.com/mantidproject/mantid/wiki/Building-Mantid-on-OS-X-10.9-&-10.10-using-clang-and-Xcode

3. Things to take care about:
    * By default, POCO libraries in macports are missing libCrypto and libNetSSL. If you have the POCO libraries already installed, uninstall it: `sudo port uninstall poco`, then install as: `sudo port install poco +ssl`
    * Install OpenCascade libraries as: `sudo port install oce -tbb`
    * libNeXus: macports do not contain libNeXus. 
        1. You should download the source code from the developers website http://download.nexusformat.org/kits/
        2. Build and install it:  
        `% ./configure —prefix=/opt/local`  
        `% make`  
        `% sudo make install`  
        3. Warning: libNeXus must be recompiled after update of the macports. Otherwise it will depend on the non-existent libraries.
    * jsoncpp: mantid/Code/Mantid/Framework/DataObjects/src/NoShape.cpp line 3 contains:  
     `#include <jsoncpp/json/json.h>`  
   but in mac ports there is no ‘jsoncpp’ folder in the `/opt/local/include`, `json.h` is located in `/opt/local/include/json`. As a temporary solution, you may create a symbolic link:  
    `$ sudo mkdir /opt/local/include/jsoncpp`  
    `$ cd /opt/local/include/jsoncpp`  
    `$ sudo ln -s ../json`  



