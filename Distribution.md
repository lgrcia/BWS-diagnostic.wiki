## BWS-diagnostic distribution

To distribute the programm we choosed [pyinstaller](http://www.pyinstaller.org)

The procedure to manually create a distribution is very simple.

If you work with anaconda ([simple environment for begineers](Installation_and_usage)) open a new console window in `scripts\main` :(you can use `shift`+`right click` and `Open a terminal window here` on Windows) 

```Python
>>> activate Conda35
>>> pyinstaller -y --paths "E:/root_folder_path" 
--add-data="E:/root_folder_path/data/parameters.cfg;data" 
--add-data="E:/root_folder_path/images/cern_logo.jpg;images"
icon="E:/root_folder_path/images/icon.ico" main.py
```

And your distribution will be created in the folder `scripts\dist`

If you want to distribute on another platform please contact the developper has few simple changes have to be done.