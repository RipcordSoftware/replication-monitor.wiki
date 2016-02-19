Running Replication Monitor on Linux is dead easy assuming you have a desktop distribution and have Python 3 installed.

If you have a headless box and cast the X session back another system then most likely Replication Monitor will still work for you, however this hasn't been tested yet.

The easiest way to get started is to use Python 3's pip installer:
```bash
pip3 install replication-monitor
```

If you want to upgrade an installation just add the `--upgrade` parameter to the command line.

You can now run the Replication Monitor from the command line:
```bash
replication-monitor
```