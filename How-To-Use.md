# How to use

RabbitHole is a command line tool, so when you run the application you will see a shell where you can enter commands. For a list of all commands, enter "help" or "?". 

### Create a new archive
    new <path and filename> <archive size in MB>
To create a new archive enter something like this: 
    
    new myArchive 10
This will create a 10Mb archive called myArchive.rabbit in the current folder (the folder RabbitHole is run from). 
To Specify another location, enter something like: 
    
    new c:\MyArchives\myArchive1 10
Upon creating a new archive, the appliation will ask you to type something random on your keyboard to collect entropy to seed the cryptographic random generator. What you type is irrelevant, it's the keystroke timings that is being used to create the entropy. The application will now create the archive file and fill it with random garbage data. You will then be asked how many volumes you would like to create inside the archive. If you don't need hidden volumes for plausible deniability, you can simply create a single volume. You can then use the entire archive for your encrypted files. However, if you want plausible deniablity, you should create 2 or more volumes. Whether to create 2 or more volumes is a matter of preference, but 2 volumes are sufficient for plausible deniability, and more volumes require your to remember more passwords. 



