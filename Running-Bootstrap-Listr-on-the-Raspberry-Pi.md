*This article is work-in-progress*

This guide will show you the steps to setup a Raspberry Pi to run Bootstrap-Listr. For this guide I'll be using a Raspberry Pi 2 with Raspian “Jessie” (2016-02-26) installed, but it should work the same for other models

# Pre-requisites

## Node and npm

By default, Raspian ships with Node 0.10 and no `npm`, so we need to update using the [steps provided](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions) on the Node website:

```bash
# Upgrade Node to 4.x
curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -
sudo apt-get install -y nodejs

# Install npm
sudo apt-get npm
```

## Server/PHP

In this example, we're going to use [nginx](http://nginx.org/) as our web-server and [php-fpm](http://php-fpm.org/) as our FastCGI Process Manager for PHP.

```bash
# Install nginx
sudo apt-get nginx php5-fpm
```