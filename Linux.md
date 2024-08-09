# Linux Command Line

Linux stuff I keep forgetting and having to look up.

## users

### `passwd`

By default, ubuntu instances do not have a password set for the `ubuntu` user.
You can read about why here: [Why does the default Ubuntu account have a blank password?](https://askubuntu.com/questions/101367/why-does-the-default-ubuntu-account-have-a-blank-password)

To set a password for the `ubuntu` user, run:

```sh
sudo passwd ubuntu
```

From within a running instance that you have console (`ssh`) access to.

### add a user sudoers

```sh
sudo adduser username sudo
```

### no-password sudo

Open the sudoers file as root and uncomment these lines

```sudoers
# Members of the admin group may gain root privileges
%admin ALL=(ALL) ALL

# Allow members of group sudo to execute any command
%sudo   ALL=(ALL:ALL) ALL
```

```sh
sudo visudo
# username ALL=(ALL) NOPASSWD: ALL
```

## Update and upgrade everything on Ubuntu

```sh
sudo apt-get update && sudo apt-get upgrade -y
```

Alternatively;

```sh
ys | sudo sh -c 'apt update && apt upgrade && apt dist-upgrade \
                 && apt autoremove && apt autoclean && apt clean'
```

## Checksums

Generate a txt file containing the md5sums of all files in a directory

```sh
md5sum ./*.fastq.gz > md5sums.txt
```

Generate a txt file containing the md5sums of all files in all subdirs

```sh
md5sum ./*/*.fastq.gz > checksums.md5
```

Check the files against the md5sums in the txt file

```sh
md5sum -c md5sums.txt
```

## Diagnostics

Check the total size of each folder in the current directory

```sh:
du -ha --max-depth=1
```

Check current memory usage

```sh
free -h
```
