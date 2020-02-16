Welcome to the Experiment wiki!
## picoammeter

Scripts to control a picoammeter via gpib.

Commands base of a manual (https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&ved=2ahUKEwjLxMDuktbnAhUQa8AKHcvwAN0QFjAAegQIAhAB&url=https%3A%2F%2Fdownload.tek.com%2Fmanual%2F6487-900-01(C-Mar2011)(User).pdf&usg=AOvVaw0Mv-DG6GxKmEc-fqN-XMQ2).

### Preparation to use the scripts
1. Install a proper Linux GPIB Package from https://linux-gpib.sourceforge.io.

   You can check the required version in "Requirements".

   If you don't know kernel version of your Linux, type `uname -r`.

2. Unzip and compile the package.

   `cd [your directory]`

   `tar xvzf [the package]`

   `cd [the package directory]`
  
   `./configure --enable-python-binding --sysconfdir=/etc`

   `make`

   `make install`  (as su)

3. Set PYTHONPATH.

   Add `setenv PYTHONPATH [the package directory]/language/python/build/lib.linux*` to ~/.tcshrc.

   Or add `export PYTHONPATH [the package directory]/language/python/build/lib.linux*` to ~/.bashrc.

   Type `source ~/.tcshrc` or `source ~/.bashrc`

4. Change the setting file for GPIB.

   Edit `/etc/gpib.conf` or `/use/local/etc/gpib.conf`

   Change board_type in interface to the proper name. 

   You can check it in https://linux-gpib.sourceforge.io/doc_html/supported-hardware.html.

   Set pad in interface to 0.

   Add a new device in the last:

   <code>
   device {

        minor = 0

        name = "picoammeter"

        pad = 22

        sad = 0
    }
    </code>.

   The default pad (primary address of device) is 22. You can check it in the device.

## funcgen

     Scripts to control a function generator via ethernet.

     Commands base on a manual (http://literature.cdn.keysight.com/litweb/pdf/81160-91020.pdf).