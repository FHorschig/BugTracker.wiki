To process images, load OpenCV2 
* Linux: (sudo apt-get install opencv2 && pip install opencv2)
* Windows: [Tutorial](https://opencv-python-tutroals.readthedocs.org/en/latest/py_tutorials/py_setup/py_setup_in_windows/py_setup_in_windows.html#install-opencv-python-in-windows)
    --> use the [Python Wheel](https://pypi.python.org/pypi/numpy) for numpy as pip install won't work

To find QR codes, use zbar, Python Image Library and SciPy
* Linux: pip and apt-get
* Windows: [ZBAR-Install-Binaries](https://github.com/jacobvalenta/zbar-py27-msi/blob/master/zbar-0.10.win32-py2.7_2.msi), [PIL-Install-Binaries](http://www.pythonware.com/products/pil/) and [SciPy-Binaries](http://www.lfd.uci.edu/~gohlke/pythonlibs/#SciPy)


... any further module problems should be solvable with pip.

To have scipy installed on windows, some further dependencies are needed. All you need is already included in those wheel files:
* http://www.lfd.uci.edu/~gohlke/pythonlibs/68tmfkay/scipy-0.15.1-cp27-none-win32.whl
* http://www.lfd.uci.edu/~gohlke/pythonlibs/68tmfkay/numpy-1.9.2+mkl-cp27-none-win32.whl