# Oh Brother!
Oh Brother! is a simple cross-platform utility written in Python which can
update Brother printer firmwares.  It was born out of frustration with Brother
for not providing a tool which works in Linux.  This tool should work on any
platform that has Python 3 with ``python-pysnmp4`` and ``python-pyasn1``.

I found information on how to do this
[here](https://cbompart.wordpress.com/2014/02/05/printer-update/) and
[here](http://pschla.blogspot.com/2013/08/resurrecting-brother-hl-2250dn-after.html).

# Disclaimer
I hope people find this project useful but I am not getting paid for it.  If you want to support this project, please [![donate](https://www.paypalobjects.com/en_US/i/btn/btn_donate_SM.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=J23DKKKYZRTA4).  If you think Brother should support this project [please tell them so](https://support.brother.com/g/b/contacttop.aspx).  Read the license for the full disclaimer.

# Install prerequisites

The `requirements.txt` file contains the required dependency versioning for
the PySNMP dependency. It can be installed with:

```
pip install -r requirements.txt
```

## On Debian-based distributions (e.g. Debian/Mint/Ubuntu)

```
sudo apt-get install -y python3-pysnmp4
```

## On RedHat-based distributions (e.g. Fedora/CentOS)

```
sudo yum install python-pysnmp
```

## On OSX or Windows with Python installer (PIP)

```
pip install pysnmp
```

# What it does
Currently the script does the following:

  * Query the printer's information via the SNMP protocol.
  * Print SNMP info to screen.
  * For each firmware type:
    * Query Brother servers for the latest firmware.
    * Download the firmware from Brother.
    * Display firmware info, then ask user whether to proceed with updating.
    * Upload the firmware to the printer via either TCP port 9100 (passwordless) or FTP (with admin password).
    * Wait for user to signal that the update is done.

# How to use it
You need to know both the IP address of your printer, and the *admin* password
if uploading firmware via FTP.
Run the script and press ```Enter``` after each
firmware has completed updating.


```
./oh-brother.py <ip address of printer>
```

## Run with Docker

Build the image once:

```sh
docker compose build
```

To inspect a printer and run the interactive firmware update workflow:

```sh
docker compose run --rm oh-brother <printer IP>
```

The container keeps stdin and a terminal open for the script's prompts. Firmware
files are saved in the local `downloads/` directory. To download firmware
without connecting to a printer, provide the model, SPEC, category, and version:

```sh
docker compose run --rm oh-brother --download-only \
  --model "Brother HL-L2375DW series" --spec <SPEC> \
  --category MAIN --version 1.77
```

The container needs network access to the printer for SNMP discovery and
firmware upload. See [How to use it](#how-to-use-it) and
[If it doesn't work for you](#if-it-doesnt-work-for-you) for printer setup
requirements.

# If it doesn't work for you
YMMV.

In order to send firmware updates via TCP port 9100, "Raw Port" must be
enabled in the printer's management interface. In order to send firmware
updates via FTP, you must have first set an admin password on the
printer via the web interface.

## Use ``--category``
Try specifying ``--category`` on the command line.  E.g.:

    ./oh-brother.py --category MAIN <printer IP>

This will force the script to update a specific firmware regardless of the
version you currently have.

## Download firmware without the printer

The vendor's update server resolves the firmware image from model and SPEC
alone, so the tool can download the image without a printer being present
on the network:

    ./oh-brother.py --download-only -m "Brother HL-L2375DW series" -S <SPEC> -c MAIN -f 1.77

``--model``, ``--spec`` and ``--category`` are required in this mode.  SPEC is a per
model/region code; if you do have the printer reachable, read it via
SNMP instead:

    snmpget -v1 -c public <printer-ip> 1.3.6.1.4.1.2435.2.4.3.99.3.1.6.1.2

Note that the version passed with ``-f`` should be a real lower version
currently installed (e.g. ``1.77``); placeholder values such as ``0`` or
``1.0`` are rejected by the vendor server with a ``VERSIONCHECK=2``
response.

If the server rejects the model/SPEC combination, the tool now prints a
clear error instead of exiting silently.  On models with an NC-9300h
network card, the SNMP agent lives on the network card and expects the
community ``public``; unknown communities are silently dropped, which
looks like a timeout.

## Submit a PR
Please feel free to submit a pull-request.

## Other options
An alternate bash script for firmware download can be found
[here](https://cbompart.wordpress.com/2014/05/26/brother-printer-firmware-part-2/).
