The primary file storage service is the La Trobe [research data storage](http://www.latrobe.edu.au/eresearch/services/storage) \(rdfs\) system.
Backups of all file changes are made daily on rdfs, and stored as daily, weekly, monthly and then yearly versions as time elapses.
If data is lost you can contact ICT or [submit a form](https://intranet.latrobe.edu.au/myict/form_file_restoration.php) to retrieve lost data (requires access to the staff intranet).

## Connecting to the Plummer drive

You can connect to the server via your operating system graphical filesystem \(see [here](http://www.latrobe.edu.au/research-infrastructure/eresearch/eresearch-downloads/How-to-Map-my-Research-Project-or-Lab-Drive.pdf) for instructions for Windows and MacOS\).
Linux users can also connect using a similar procedure as MacOS.

The address to the server is:

    //rdfs.ltu.edu.au/labs/Botany/Kim_Plummer  # for Unix or:
    \\rdfs\LABS\Botany\Kim_Plummer  # for Windows


To connect to the server from the command line use:

    net use x: \\rdfs\LABS\Botany\Kim_Plummer  # for windows

where `x` is the name of the drive that you want to map to.
In unix you can mount by running:

    id -u <your computer username>  # finds your user id
    sudo mount -t cifs //rdfs.ltu.edu.au/labs/Botany/Kim_Plummer <where to mount> -o rw,uid=<your user id>,user=<latrobe username>,password=<latrobe password>,domain=<STUDENTS or STAFF>

Just replace `<...>` with something appropriate without the brackets.
Make sure that your mount path is an absolute path.


## Connecting from home

If you are not connected to the eduroam network or a La Trobe wired internet connection you will need to use a [VPN](http://en.wikipedia.org/wiki/Virtual_private_network) connection.
Go to the [La Trobe VPN](http://www.latrobe.edu.au/students/it/connecting/vpn) page for instructions on how to setup the VPN.
For linux users, the GNOME 3+ VPN works fine, otherwise any openvpn client works well (not just the cisco clients).

## Connecting from LIMS HPC

If you want to connect from an HPC resource you'll need to go through a few hoops because you don't have root access.
You can transfer files and look at directories using [smbclient](https://www.samba.org/samba/docs/man/manpages/smbclient.1.html).

To connect to the RDFS filesystem type:

```
$ smbclient //rdfs/LABS/ -U <username>%<password> -W <domain>
```
Where `<username>` is your La Trobe username, `<password>` is your latrobe password, and `<domain>` is the domain that your username is under and should either be `STUDENTS` or `STAFF`.

You'll meet a prompt next that looks like `smb: \>`.
The commands that you can use will be familiar to most command line users.
Type `help` to see a list of available commands (Note that `ls` and `cd` works as you would expect).
To move to the Plummer drive type:

```
smb: \> cd Botany/Kim_Plummer
```

To copy a single file from the drive to a local file type:

```
smb: \Botany\Kim_Plummer\> get example.pdf  #  Would copy to the directory that you started the client in.
smb: \Botany\Kim_Plummer\> get example.pdf some_dir/example_moved.pdf  # Copies the file to a new directory and renames the file.
smb: \Botany\Kim_Plummer\> get example.pdf /home/user/example.pdf  # Move the file to an absolute path
```

Note that if you specify a directory to move a file to you _must_ specify the filename for the destination.
Also if you are specifying a relative destination directory don't use the `./` prefix (ie. `some_dir` not `./some_dir`).


Copying a directory is a bit more difficult, you need to set some parameters.

```
smb: \Botany\Kim_Plummer\> tarmode
tarmode is now full, system, hidden, noreset, verbose
smb: \Botany\Kim_Plummer\> recurse
smb: \Botany\Kim_Plummer\> prompt
```
This allows you to copy whole directories.
Note that while recurse is set to on `ls` will list all files in all directories beneath the one that you're in. So avoid this unless you want to wait 20 mins while lots of text fills your screen.

To copy a directory we use a similar command as before:

```
smb: \Botany\Kim_Plummer\> mget folder_to_copy
```

This will copy the directory `folder_to_copy` to the directory that you started the smb client from.
Note that it doesn't appear to be possible to copy to a specific destination directory.
If you add a trailing forward slash to the directory (e.g. `folder_to_copy/`) this would copy the folder content to the current directory rather than into a new directory.
You filter the folder contents to copy by using the `mask` command before running `mget`.

Copying files from the local computer to the RDFS is similar but using `put` and `mput` instead of `get` and `mget`.

```
smb: \Botany\Kim_Plummer\> put example_local_file.pdf remote_path_for_copied_file.pdf
smb: \Botany\Kim_Plummer\> mput local_directory
```

## Adding users to the research group

Instructions for adding new users to the research group can be found [here](http://www.latrobe.edu.au/research-infrastructure/eresearch/eresearch-downloads/How-to-Add-People-to-my-Research-Lab-or-Project.pdf). 