Welcome to the litmus wiki!

Litmus is an automated testing tool for tizen platform on arm devices.

This tool provides python APIs for controlling devices. (Flash binaries to device/ Power up and down device/ run commands on device/ push and pull files/ Take screenshots) And this also provides test project manager and test project launcher.


# Getting Started

###  Step1. Installing Litmus
Litmus supports ubuntu distro only. (Ubuntu 14.04 and Ubuntu 16.04). If someone wants to use this tool and APIs on other linux distro, please contribute sources and packages, dependencies for that distro.
 
First, open the **/etc/apt/sources.list.d/litmus.list** file in your favorite editor. If the file doesn't exist, create it. And add entries for your ubuntu system.

For Ubuntu 14.04

    deb http://download.tizen.org/live/Tools/Ubuntu_14.04/ /

For Ubuntu 16.04

    deb http://download.tizen.org/live/Tools/Ubuntu_16.04/ /

Update apt cache.

    sudo apt-get update

And install a package litmus.

    sudo apt-get install litmus

### Step2. Create a Litmus test project
Litmus project manager helps you to manage your test project with command line interface. 
First, list all of Litmus project on your environment.

    litmus ls

Result:

    =====list of all litmus projects=====

There's no test project. Let's create a new test project.

    litmus mk <new test project name>

Example:

    $ litmus mk 3.0-mobile-tm1
    Enter the device type (u3/xu3/artik5/artik10/standalone_tm1/standalone_tm2/standalone_tw1/standalone_u3/standalone_xu3/empty): standalone_tm1
    Enter descriptions for this project : my first test project for tm1 device
    $ litmus ls
    =====list of all litmus projects=====
    3.0-mobile-tm1 (my first test project for tm1 device : /home/dhsshin/litmus/3.0-mobile-tm1)

You can see that the following project components exist under the project path.

    -rwxrwxr-x 1 dhsshin dhsshin    0 10월 21 14:59 __init__.py
    drwxrwxr-x 2 dhsshin dhsshin 4096 10월 21 15:05 __pycache__
    -rwxrwxr-x 1 dhsshin dhsshin  162 10월 21 14:59 conf_mobile.yaml
    -rwxrwxr-x 1 dhsshin dhsshin  263 10월 21 14:59 conf_tv.yaml
    -rwxrwxr-x 1 dhsshin dhsshin  172 10월 21 14:59 conf_wearable.yaml
    -rwxrwxr-x 1 dhsshin dhsshin 1507 10월 21 14:59 tc_mobile.yaml
    -rwxrwxr-x 1 dhsshin dhsshin  723 10월 21 14:59 tc_tv.yaml
    -rwxrwxr-x 1 dhsshin dhsshin 1519 10월 21 14:59 tc_wearable.yaml
    -rwxrwxr-x 1 dhsshin dhsshin 1545 10월 21 14:59 userscript.py

These are config files and python scripts for your testing. If you run this test project with litmus test launcher then **userscript.py** is the entry point of this project. Please open it.
