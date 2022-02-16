This page will break down the `results.csv`. This file is created after Chameleon finds successful credentials.

results.csv example:
```
Server,Protocol,Port,Username,Password
192.168.80.130,FTP,21,admin,supersecretpassword
192.168.80.130,FTP,21,alice,password123
192.168.80.130,SSH,22,admin,supersecretpassword
192.168.80.132,SSH,22,charlie,admin123
192.168.80.131,SSH,22,bob,p@ssword
192.168.80.130,SSH,22,alice,password123
```
If you have a spreadsheet program on your computer you may want to open this file in there instead. The results will be displayed in a cleaner format than in a text editor.

results.csv is broken into five different columns. Every time you run `chameleon.py` the results will continue to append to the results.csv file as long as it exists. After you are finished with Chameleon and the results, it's recommended you remove the file or if you want to save the results, rename the file and/or store it somewhere else.

Chameleon-Enum is the second part to Chameleon. After password spraying, you now have a list of credentials to use. The goal of Chameleon-Enum is to take this a step further. It currently only supports FTP, however it will attempt to log into those credentials found, using `results.csv`, and find information that is stored on the FTP server. You can read more about Chameleon-Enum [here](https://github.com/parkerswierzewski/Chameleon/wiki/Chameleon-Enumeration).