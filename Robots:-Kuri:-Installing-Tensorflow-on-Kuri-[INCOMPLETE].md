Due to space and computation constraints on the Kuri, we must install Tensorflow Lite. We will do this using the Linux x86-64 wheel for Python 3.5 [here](https://www.tensorflow.org/lite/guide/python).

# Base Installation

First, install Python 3.5 on your Kuri with the following commands:

```
sudo apt-get update
sudo apt-get install python3.5 python3-pip
sudo python3.5 -m pip install --upgrade pip
sudo python3.5 -m pip install https://dl.google.com/coral/python/tflite_runtime-2.1.0.post1-cp35-cp35m-linux_x86_64.whl
```

(NOTE: You might have to add the `--ignore-installed` flag on the last command if you installed a lower version of a dependency (e.g. numpy) using apt-get and not pip.)

It should be installed now! Try opening `python3.5` and running `import tflite_runtime.interpreter as tflite`.

# Fixing Errors

## ImportError: No module named 'apt_pkg'

This error is due to inconsistencies with the Python version. Try the following:

```
cd  /usr/lib/python3/dist-packages
sudo cp apt_pkg.cpython-34m-x86_64-linux-gnu.so apt_pkg.so
```

Check if that solves the error. If not, try to set python3.5 to your default python3:

```
sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.5 1
sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.4 2
sudo update-alternatives --config python3
```

The combination of those two steps worked for us.

## ImportError: cannot import name 'multiarray'

Now, when you try to import tflite (or even just numpy) in Python 3.5, you may get an error with multiarray. This is specifically due to the different versions of numpy installed. You an verify this with the following commands:

```
mayfield@cococutkuri:/usr/lib/python3/dist-packages$ pip3 show numpy
Name: numpy
Version: 1.18.5
Summary: NumPy is the fundamental package for array computing with Python.
Home-page: https://www.numpy.org
Author: Travis E. Oliphant et al.
Author-email: None
License: BSD
Location: /usr/local/lib/python3.5/dist-packages
Requires:
Required-by: tflite-runtime
```

```
mayfield@cococutkuri:/usr/lib/python3/dist-packages$ python3.5 -m pip show numpy
---
Name: numpy
Version: 1.8.2
Location: /usr/lib/python3/dist-packages
Requires:
```

Python 3.5 still imports the version of numpy installed by apt-get. However, you cannot uninstall that since it is a dependency for many ros packages. Note that this is not a problem with the PYTHONPATH, given the below output.

```
mayfield@cococutkuri:/usr/lib/python3/dist-packages$ python3
Python 3.5.2 (default, May 23 2018, 00:00:00)
[GCC 4.8.4] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import sys
>>> print('\n'.join(sys.path))

/usr/lib/python35.zip
/usr/lib/python3.5
/usr/lib/python3.5/plat-x86_64-linux-gnu
/usr/lib/python3.5/lib-dynload
/usr/local/lib/python3.5/dist-packages
/usr/lib/python3/dist-packages
```

???????????