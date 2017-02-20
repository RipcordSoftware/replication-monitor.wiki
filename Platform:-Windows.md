You can download installers for Windows from the releases page:
https://github.com/RipcordSoftware/replication-monitor/releases

The information below is out of date but is left here for those wanting to run from `pypi`.

***

![Replication Monitor running on Windows](http://cdn.ripcordsoftware.com/images/replication-monitor/replication-monitor-ms-windows.png)

The Replication Monitor will run on Windows with some encouragement. In fact it runs rather well. Follow these steps:
* Install Python 3.4: https://www.python.org/ftp/python/3.4.4/python-3.4.4.amd64.msi
* Install PyGObject: http://ufpr.dl.sourceforge.net/project/pygobjectwin32/pygi-aio-3.18.2_rev6-setup.exe

During installation you'll need to tell PyGObject which directory you installed Python in, this is most likely `c:\Python34`. 

Make sure that `Python34` and `Python34\Scripts` are in your path:
```dos
c:\>python --version
Python 3.4.4
```
and:
```dos
c:\>pip --version
pip 7.1.2 from c:\python34\lib\site-packages (python 3.4)
```

Check that GTK+ is installed correctly:
```dos
c:\>python
Python 3.4.4 (v3.4.4:737efcadf5a6, Dec 20 2015, 20:20:57) [MSC v.1600 64 bit (AMD64)] on win32
Type "help", "copyright", "credits" or "license" for more information.
>>> import gi
>>> gi
<module 'gi' from 'C:\\Python34\\lib\\site-packages\\gi\\__init__.py'>
```

Install Replication Monitor with pip:
```dos
c:\>pip install replication-monitor
```

The Replication Monitor installer writes a startup script to `c:\Python34\Scripts`, assuming this directory is already on your PATH you can run the Replication Monitor as follows:
```dos
c:\>replication-monitor
```