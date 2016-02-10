The Replication Monitor will run on Windows with some encouragement. In fact it runs rather well. Follow these steps:
* Install Python 3.4: https://www.python.org/ftp/python/3.4.4/python-3.4.4.amd64.msi
* Install PyGObject: https://sourceforge.net/projects/pygobjectwin32/files/pygi-aio-3.18.2_rev4-setup.exe/download

You'll need to tell PyGObject which directory you installed Python in, this is most likely `c:\Python34`. 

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