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
In unix you can mount by running run:

    id -u <your computer username>  # finds your user id
    sudo mount -t cifs //rdfs.ltu.edu.au/labs/Botany/Kim_Plummer <where to mount> -o rw,uid=<your user id>,user=<latrobe username>,password=<latrobe password>,domain=<STUDENTS or STAFF>

Just replace `<...>` with something appropriate without the brackets.
Make sure that your mount path is an absolute path.


## Connecting from home

If you are not connected to the eduroam network or a La Trobe wired internet connection you will need to use a [VPN](http://en.wikipedia.org/wiki/Virtual_private_network) connection.
Go to the [La Trobe VPN](http://www.latrobe.edu.au/students/it/connecting/vpn) page for instructions on how to setup the VPN.
For linux users, the GNOME 3+ VPN works fine, otherwise any openvpn client works well (not just the cisco clients).


## Adding users to the research group

Instructions for adding new users to the research group can be found [here](http://www.latrobe.edu.au/research-infrastructure/eresearch/eresearch-downloads/How-to-Add-People-to-my-Research-Lab-or-Project.pdf). 