The Replication Monitor will run on Windows with some encouragement. In fact it runs rather well. Follow these steps:
* Install Python 3.4: https://www.python.org/ftp/python/3.4.4/python-3.4.4.amd64.msi
* Install PyGObject: https://sourceforge.net/projects/pygobjectwin32/files/pygi-aio-3.18.2_rev4-setup.exe/download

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

The Python startup script for Linux does not work on Windows, so to run Replication Monitor enter:
```dos
python -c "from replication_monitor.replication_monitor import main; main()"
```