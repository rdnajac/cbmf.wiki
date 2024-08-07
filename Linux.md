# Linux Command Line

Linux stuff I keep forgetting and having to look up.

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
