# Welcome to the RobotFrameworkBasic wiki!

The Robot Framework is a generic test automation framework for acceptance testing and acceptance test-driven development (ATDD). It is a keyword-driven testing framework that uses tabular test data syntax.

For a detailed information please go to the official page: [Robot Framwork](http://robotframework.org/)

## Setup

Note: the steps are designed to be followed for a Windows users.

1. Download Python2.X, Actually Python 3.X doesn't work well with library Selenium2Library which is used to run the tests.
https://www.python.org/downloads/ ![python2X](https://cloud.githubusercontent.com/assets/9215519/22864647/bd29bbf6-f155-11e6-8e19-8abd2aab6f5a.png)

2. Install it :)

3. Find Python Paths installation. In this example it was installed in the default path so, the paths we need are:
 * C:\Python27
 * C:\Python27\Scripts
 

4. Add to the **PATH variable** `;C:\Python27;C:\Python27\Scripts` to the **Environment variables**
note we put a semicolon at the beginning.

![computer prop](https://cloud.githubusercontent.com/assets/9215519/22864738/11dc0388-f157-11e6-9263-45650fa8dcf9.png)

![env var](https://cloud.githubusercontent.com/assets/9215519/22864808/3f11ccba-f158-11e6-944a-e4334f9b924a.png)

![Path var](https://cloud.githubusercontent.com/assets/9215519/22864929/81ea2e4a-f15a-11e6-9403-19a0a959f35f.png)

### Validate Python installation

Open a terminal (windows + R --> cmd) and type `python --version` and `pip --version`
The output should look similar to this: (maybe not exactly the same version)
![python version](https://cloud.githubusercontent.com/assets/9215519/22864982/42fb6fa4-f15b-11e6-9fec-b9c49539ffd2.png)

### Install RobotFramework

Open a terminal and type:

`pip install robotframework`

`pip install robotframework-selenium2library`

validate the installation typing:

`robot --version`

At this point you have your workmachine ready to code! :smile: 

## Execute tests _(optional)_

Open a terminal inside the path of your project(right click and open command window here for example) and type:

`robot "folder name where are the tests allocated"`

or type: `robot file_test.robot`

## Install RIDE

RIDE is an editor designed to facilitate the work it. Even it doesn't look quite modern, it's very useful.

So, in order to use it, first we have to install the [wxPython](http://wxpython.org/). It is GUI controller cross-platform. we have to install the version: https://sourceforge.net/projects/wxpython/files/wxPython/2.8.12.1/wxPython2.8-win32-unicode-2.8.12.1-py27.exe/download

Then we have to install the ride source.
`pip install roboframework-ride`

The exercices requires the use of requests so:

`pip install -U requests`

`pip install -U robotframework-requests`

Now we can work with RIDE! :smiley: 