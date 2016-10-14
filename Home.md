Welcome to the litmus wiki!

Litmus is an automated testing tool for tizen platform on arm devices.

This tool provides python APIs for controlling devices. (Flash binaries/ Power up and down device/ run commands on device/ push and pull files) And this also provides test project manager and test project launcher.


# Getting Started

###  Step1. Installing Litmus
Litmus supports ubuntu distro only. (Ubuntu 14.04 and Ubuntu 16.04). If someone want to use this tool and APIs on other distro, please contribute sources and packages for that distros.
 
First, open the ****/etc/apt/sources.list.d/litmus.list**** file in your favorite editor. If the file doesn't exist, create it. And add entries for your ubuntu system.

For Ubuntu 14.04

    deb http://download.tizen.org/live/Tools/Ubuntu_14.04/ /

For Ubuntu 16.04

    deb http://download.tizen.org/live/Tools/Ubuntu_16.04/ /

Update apt cache.

    sudo apt-get update

And install a package litmus.

    sudo apt-get install litmus

### Step2. Create a Litmus test project
Litmus test manager helps you to manage your test project with command line interface. 
First, list all of Litmus project on your environment.

    litmus ls

Result:

    =====list of all litmus projects=====

There's no test project. Let's create a new test project.

    litmus mk <new test project name>

Example:

    $ litmus mk 3.0-mobile-tm1
    Enter the device type (u3/xu3/artik5/artik10/empty/standalone): standalone
    Enter descriptions for this project : my first test project for tm1 device
    $ litmus ls
    =====list of all litmus projects=====
    3.0-mobile-tm1 (my first test project for tm1 device : /home/dhsshin/litmus/3.0-mobile-tm1)
