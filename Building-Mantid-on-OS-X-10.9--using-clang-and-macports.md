1. Install Xcode and macports following the instructions on https://guide.macports.org/chunked/installing.html

2. Install Mantid prerequlistes via `sudo port install package_name `
Mantid prerequlistes can be found in https://github.com/mantidproject/mantid/wiki/Building-Mantid-on-OS-X-10.9-&-10.10-using-clang-and-Xcode

3. Things to take care about:
* By default, POCO libraries in macports are missing libCrypto and libNetSSL. If you have the POCO libraries already installed, uninstall it: `sudo port uninstall poco`, then install as: `sudo port install poco +ssl`
* 

