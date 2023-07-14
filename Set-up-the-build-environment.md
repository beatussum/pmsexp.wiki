# Global view

**PMSExp** is tested and supported on the following operating systems:

- Windows 10 and 11
- GNU/Linux

It needs the following (**runtime** and **build time**) dependencies to work correctly:

- [_Qt_](https://www.qt.io/) for the user interface (_QtCore_, _QtConcurrent_, _QtGui_, _QtWidgets_ and _Qt Tools_);
- [_OpenCV_](https://opencv.org/) for the video processing;
- [_QCustomPlot_](https://www.qcustomplot.com/) for displaying data in graphs (see below for details).

If the built-in _QCustomPlot_ is used, the following dependencies have to be added:
- _Qt_ with _QtPrintSupport_.

Otherwise, _QCustomPlot_ has to be directly installed.

# Installing the depedencies

## Windows

Install the following programs:
- [_Visual Studio 2022_](https://visualstudio.microsoft.com/downloads/) for the build toolset;
- [_CMake_](https://cmake.org/download/) for the solution generation;
- [_Git_](https://git-scm.com/downloads) for getting the sources;
- [_OpenCV_](https://opencv.org/releases/);
- [_Qt_](https://www.qt.io/download-open-source);
- [_WiX Toolset_](https://wixtoolset.org/docs/intro/) only necessary for packaging.

During the installation of _OpenCV_ and _Qt_, please take care of their respective installation path: they will be used later.
