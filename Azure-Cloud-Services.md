# Overview

Microsoft Azure provides ability to group Virtual Machines (VMs) into logically associated service so-called *cloud services*. VMs may have different [size and performance](https://msdn.microsoft.com/en-us/library/azure/dn197896.aspx).

Within cloud service may be deployed as application package and manually created set of VMs. In case of application package set of VMs defined in [service configuration file](https://msdn.microsoft.com/en-us/library/ee758710.aspx).

# Portal

Following table describes typical instances within Portal cloud service deployed as *application package*.

Type | Front-end | Middle-end | Back-end
:--- | :--- | :--- | :---
Production | 2 x A3 | 1 x A1 | 2 x A2
Testing | 1 x A3 | 1 x A1 | 1 x A2

# Link Tracker

Following table describes typical instances within Link Tracker cloud service deployed as *application package*.

Type | Front-end | Middle-end
:--- | :--- | :---
Production | 2 x A2 | 1 x A1
Testing | 1 x A2 | 1 x A1

# MongoDB

Following table describes typical instances within MongoDB cloud service with manually deployed VMs.

For production used replica set with two nodes and an arbiter, for testing purposes used one node deployment.

Type | Nodes | Arbiter
:--- | :--- | :---
Production | 2 x A2 | 1 x A1
Testing | 1 x A2 | -

# ASP.NET vNext on Linux

ASP.NET vNext installation on Ubuntu Linux.

## Infrastructure installation

Install mono & curl:

    wget http://download.mono-project.com/repo/xamarin.gpg
    sudo apt-key add xamarin.gpg
    echo "deb http://download.mono-project.com/repo/debian wheezy main" | sudo tee --append /etc/apt/sources.list.d/mono-xamarin.list
    sudo apt-get update
    sudo apt-get -y install mono-complete
    sudo apt-get -y install curl

Install K Version Manager (KVM) & latest K Runtime Environment (KRE):

    curl -sSL https://raw.githubusercontent.com/aspnet/Home/master/kvminstall.sh | sh && source ~/.kre/kvm/kvm.sh
    kvm upgrade

Allow KVM download data from MS KRE repositories:

    sudo certmgr -ssl -m https://go.microsoft.com
    sudo certmgr -ssl -m https://nugetgallery.blob.core.windows.net
    sudo certmgr -ssl -m https://nuget.org
    mozroots --import --sync

Fix libuv links for Linux (run as su):

    sudo apt-get -qqy install \
        autoconf \
        automake \
        build-essential \
        libtool
    LIBUV_VERSION=1.0.0-rc2 \
        && curl -sSL https://github.com/joyent/libuv/archive/v${LIBUV_VERSION}.tar.gz | tar zxfv - -C /usr/local/src \
        && cd /usr/local/src/libuv-$LIBUV_VERSION \
        && sh autogen.sh && ./configure && make && make install \
        && rm -rf /usr/local/src/libuv-$LIBUV_VERSION \
        && ldconfig