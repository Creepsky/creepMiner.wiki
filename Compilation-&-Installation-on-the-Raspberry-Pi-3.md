# :::Prerequisites:::
Use the latest version of Raspbian (I only tested this with it).

# :::Compilation of Miner:::
First Install Poco by using the command ./install-poco.sh with the shell-script in the creepMiner-folder.

After this open the Makefile with a Text Editor and change under _CFLAGS -march=native_ to **-march=armv6** or **-march=armv7**

Now you can compile by using **make** command, and the miner should be compiled into the subdirectory _/bin_

Then edit the _run.sh_ file to:

    #!/bin/sh
    export LD_LIBRARY_PATH="/usr/local/lib:$LD_LIBRARY_PATH"
    ./creepMiner

Then use **sudo ldconfig** to update the library cache.

Now you can cd into creepMiner/bin and start the Miner using ./creepMiner.