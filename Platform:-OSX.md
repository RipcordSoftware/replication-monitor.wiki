On OSX/macOS Replication Monitor can now be installed via `brew`:

`brew install ripcordsoftware/packages/replication-monitor'

The following text is left for those wanting to install by hand.

***

![Replication Monitor running on OSX](http://cdn.ripcordsoftware.com/images/replication-monitor/replication-monitor-osx.png)

To run Replication Monitor on OSX you will need to install `brew`:
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

With `brew` you need to install GTK and Python bits:
```bash
brew install gtk+3
brew install gnome-themes-standard --with-gtk+3
brew install gnome-icon-theme
brew install python3
brew install pygobject3 --with-python3
```

You should now be ready to go:
```
pip3 install replication-monitor
replication-monitor
```