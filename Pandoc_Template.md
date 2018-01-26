# Procedures    
## Personium MD2HTML Command  
This command is already modified to take the "--data-dir" option internally. Get the proper template ([default.html](https://github.com/dixonsiu/personium_md2html/blob/master/src/templates/default.html)) for your server's OS and customize it.  

        Z:.
        │  Issues_and_Solutions.md
        │  LICENSE
        │  README.md
        │
        └─src
            │  convert_link.py
            │  convert_link.py.sample
            │  personium_md2html.py
            │
            └─templates
                    default.html    * Customize this file

## Using default data directory (Windows example)  
Overwriting Pandoc's default template by having your template in the default data directory.  

1. Execute the following command to find out where is the data directory for user.  
"Default user data directory: C:\Users\siu.dixon\AppData\Roaming\pandoc"  

        Z:\K5\Personium Docs\md2html\src>pandoc --version
        pandoc 1.19.2.1
        Compiled with pandoc-types 1.17.0.4, texmath 0.9, skylighting 0.1.1.4
        Default user data directory: C:\Users\siu.dixon\AppData\Roaming\pandoc
        Copyright (C) 2006-2016 John MacFarlane
        Web:  http://pandoc.org
        This is free software; see the source for copying conditions.
        There is no warranty, not even for merchantability or fitness
        for a particular purpose.

1. Move to the target directory and create a directory ("templates")  

1. Execute the following command to save the default template to a file.  
Following is Windows example.  

        Z:\K5\Personium Docs\md2html\src>pandoc -D html > C:\Users\siu.dixon\AppData\Roaming\pandoc\templates\default.html

1. Customize the template.  

1. Execute Pandoc command as usual.  

1. Result.  
![image](images/diff.png)  

> [Reference](https://pandoc.org/MANUAL.html#templates)  



