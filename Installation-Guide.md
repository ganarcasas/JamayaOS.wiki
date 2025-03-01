# Installation Guide
This guide will help you to install JamayaOS correctly

## Step 1: Install termux

You can download termux in [GitHub](https://github.com/termux/termux-app/releases) or [F-Droid](https://f-droid.org/en/packages/com.termux/)

## Step 2: Install Git
In Termux execute the following command:

``` sh
apt update && apt install git
```

## Step 3: Install JamayaOS
In Termux execute the following commands:

``` sh
cd $home
```

``` sh
git clone https://github.com/ganarcasas/JamayaOS.git
```

## Step 4: Create Startup Script
In Termux execute the following commands:

``` sh
nano /data/data/com.termux/files/usr/bin/Jamaya
```

Inside nano (editor) type this:

``` sh
#!/bin/bash

cd $home
cd JamayaOS
./start.sh

```
Type ctrl x, y and finnaly enter

``` sh
chmod +x /data/data/com.termux/files/usr/bin/Jamaya
```

## Installation Finished
JamayaOS is installed!!

Every time you want to enter JamayaOS just type: 
``` sh
Jamaya 
```

