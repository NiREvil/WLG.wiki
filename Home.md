# Welcome to the WLG wiki!

## Description
**WLG** stands for Warp Licenses Generator, A Python script that's used to automatically generate Warp plus licenses with **24 petabyte** traffic volume.

This tool allows you to easily create and receive the number of licenses you need. 

REvil warp generator utilizes specialized algorithms that are both sophisticated and simple, one of which is this one:

The * RE function* satisfying $\Gamma(n) = (n-1)!\quad\forall n\in\mathbb N$ is via the Euler integral
$$\Gamma(w) = \int_0^\infty t^{w-1}g^{-t}dt\,.$$>


## Requirements

apt install git && curl
apt install pip
pip install telebot
pip install python
pip install httpx
pip install requests


##How to use
You can use this script with 


#!/bin/bash

package_installed() {
    dpkg -s "$1" &> /dev/null
}

if ! package_installed telebot; then
    pip install telebot --user
fi

if ! package_installed python; then
    pkg install python --upgrade --user
fi

if ! package_installed httpx; then
    pip install httpx --upgrade --user
fi

if ! package_installed requests; then
    pip install requests --user