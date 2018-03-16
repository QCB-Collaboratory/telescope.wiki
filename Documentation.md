This is an old-school, grass-fed, hand-written documentation to help people get started with self-hosting Telescope and/or contributing to the project.

## What is Telescope?

...

## Installation process

To install Telescope, you can use either PIP or setup.py.

### PIP

Simply run on your your terminal
```
pip install git+https://github.com/QCB-Collaboratory//telescope
```

### setup.py script

1. Clone Telescope repository. For instance, you can run the following on your terminal:
```
git clone https://github.com/QCB-Collaboratory/telescope
```

2. Go to the telescope directory.
```
cd telescope
```

3. Run the setup.py install script as root or with sudo.
```
sudo python setup.py
```

<br />

## Self-hosting Telescope

To run a self-hosted version of Telescope, you will need the following items.

* Install Telescope
* Configuration file with credentials to connect the server and list of usernames
* Python script that starts the server
* Leave the server running in the background

 Each item is described in details below.

<br />

### Configuration file

You need to create a file name ```config.ini``` with the following format:
```
[CREDENTIALS]
USER   = <USERNAME>
SERVER = <SERVER ADDRESS>

[MONITOR]
NUMUSERS = 1
USER1 = <USERNAME>
```

By using the configuration file above, telescope will attempt to connect to the server by using ssh key pairs. If passwords are necessary, set your password as the second option in the CREDENTIALS group.

