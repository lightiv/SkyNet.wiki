# Install Akash Suite

We are going to use the binaries, install the latest version via godownloader with:

Maker you are in your home directory:

`cd ~/`

INSTALL TO. ‘/bin’ WITH:

`curl -sSfL https://raw.githubusercontent.com/ovrclk/akash/master/godownloader.sh | sh -s -- v0.6.1`

The final step is to make sure that the akash binaries are available in your shell PATH.  
> This [page](https://stackoverflow.com/questions/14637979/how-to-permanently-set-path-on-linux-unix) contains instructions for setting the PATH on Linux.

`sudo nano ~/.bashrc`

Go to the bottom of the file and add/edit (~/bin might already be there):

`export PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin:~/bin"`

Save the file and type:

`source .bashrc`

To(If) UPGRADE(ING) (current installed version to new release):

`curl -sSfL https://raw.githubusercontent.com/ovrclk/akash/master/godownloader.sh | sh -s -- v0.6.1 to update version`

