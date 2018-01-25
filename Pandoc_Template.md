# Note  
You can get the template from your environment and then save it to your command folder ("md2html"). Then, modify the command to take --data-dir option. For details see [here](https://github.com/personium/personium_md2html/pull/1). 

# Sample  
1. Execute the following command to find out where is the data directory for user.  

        Z:\K5\Personium Docs\md2html\src>pandoc --version
        pandoc 1.19.2.1
        Compiled with pandoc-types 1.17.0.4, texmath 0.9, skylighting 0.1.1.4
        Default user data directory: C:\Users\siu.dixon\AppData\Roaming\pandoc
        Copyright (C) 2006-2016 John MacFarlane
        Web:  http://pandoc.org
        This is free software; see the source for copying conditions.
        There is no warranty, not even for merchantability or fitness
        for a particular purpose.

1. Move to "C:\Users\siu.dixon\AppData\Roaming\pandoc" and create a folder ("templates")

1. Execute the following command to save the default to a file.  

        Z:\K5\Personium Docs\md2html\src>pandoc -D html > C:\Users\siu.dixon\AppData\Roaming\pandoc\templates\default.html

1. Edit the file.  

1. Execute Pandoc command as usual.  

1. Result.  
![image](images/diff.png)  

> [Reference](https://pandoc.org/MANUAL.html#templates)  

