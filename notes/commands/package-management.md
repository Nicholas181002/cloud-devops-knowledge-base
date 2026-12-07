# Package Management

## APT - Debian and Ubuntu

sudo apt update
sudo apt upgrade
sudo apt install nginx
sudo apt install nginx -y
sudo apt remove nginx
sudo apt purge nginx
sudo apt autoremove

apt search nginx
apt show nginx
apt list --installed

## Common APT Flags

-y : Automatically answer yes
-s : Simulate operation
--reinstall : Reinstall package

## DPKG - Debian Packages

sudo dpkg -i package.deb
dpkg -l
dpkg -L nginx
sudo dpkg -r nginx

-i : Install package
-l : List packages
-L : List package files
-r : Remove package
-P : Purge package

## DNF - Fedora and RHEL

sudo dnf install nginx
sudo dnf remove nginx
sudo dnf upgrade
dnf search nginx
dnf info nginx

-y : Automatically confirm operations

## RPM

rpm -qa
rpm -qi nginx
rpm -ql nginx
sudo rpm -ivh package.rpm

-q : Query
-a : All installed packages
-i : Install or query information
-v : Verbose
-h : Display installation progress
-l : List package files when querying

## Pacman - Arch Linux

sudo pacman -S nginx
sudo pacman -Syu
sudo pacman -R nginx
pacman -Q

-S : Synchronise/install packages
-y : Refresh package database
-u : Upgrade packages
-R : Remove packages
-Q : Query installed packages

## Important Notes

apt update refreshes package information.
apt upgrade upgrades installed packages.

APT and DNF handle dependencies.
DPKG and RPM do not automatically download
missing dependencies.
