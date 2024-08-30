# Amazon Web Services

Command Line Interface References:

- [AWS S3 CLI](https://docs.aws.amazon.com/cli/latest/reference/s3/index.html)
- [AWS EC2 CLI](https://docs.aws.amazon.com/cli/latest/reference/ec2/index.html)
- [AWS IAM CLI](https://docs.aws.amazon.com/cli/latest/reference/iam/index.html)
- [AWS Glacier CLI](https://docs.aws.amazon.com/cli/latest/reference/glacier/index.html)

## Installation

Fresh Ubuntu instances require [installation](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html):

```sh
#!/bin/bash
#
## Install AWS CLI v2
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip && sudo ./aws/install

# cleanup
rm -rf awscliv2.zip ./aws

# add completion to your shell
complete -C '/usr/local/bin/aws_completer' aws
# on macOS, add the following to your .zshrc:
# autoload bashcompinit && bashcompinit
# autoload -Uz compinit && compinit

# configure credentials; use the ones from the IAM user you created
# AWS Access Key ID [None]: <YOUR_ACCESS_KEY_ID>
# AWS Secret Access Key [None]: <YOUR_SECRET_ACCESS_KEY>
# Default region name [None]: us-east-1
# Default output format [None]: [json|text|table]
aws configure
```

## EC2

EC2 (Elastic Compute Cloud) instances are virtual servers that you can spin up
and down as needed. They are billed by the hour and you can choose from a
variety of instance [types](https://aws.amazon.com/ec2/instance-types/).

## `ssh`

If there is an ssh key associated with the instance, make sure you have a copy of the
private key with permissions set to `400`:

```sh
chmod 400 /path/to/private-key.pem
```

### Connect to EC2 instance through serial console

Go to the [EC2 Console](https://us-east-1.console.aws.amazon.com/ec2/home?region=us-east-1#Instances:instanceState=running)
and select the instance you want to connect to.
Click on the `Connect`, then `EC2 serial console` tab, and `Connect` again.

> [!NOTE]
> Make sure the type of instance is supported by the serial console.
> Look for ones that run on AWS Nitro System.

Once connected, you can interact with the instance as if you were using a terminal.

If a login prompt does not appear, try pressing `Enter`.

## AWS S3

S3 (Simple Storage Service) is a cloud storage service that allows you to store
and retrieve files.

### Upload/Download files to/from S3

> The s3 [sync](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3/sync.html)
> command synchronizes the contents of a bucket and a directory,
> or the contents of two buckets. Typically, s3 sync copies missing or outdated
> files or objects between the source and target.

use [`sync`](https://docs.aws.amazon.com/cli/latest/userguide/cli-services-s3-commands.html#using-s3-commands-managing-objects-sync)
like `cp --recursive`

```sh
aws s3 sync <source> <target> [--options]
```

Where `<source>` and `<target>` are either local directories or S3 URIs
and options include:

| Option      | Description                                           |
| ----------- | ----------------------------------------------------- |
| `--exclude` | Exclude files that match the specified pattern        |
| `--include` | Include files that match the specified pattern        |
| `--dryrun`  | Perform a trial run with no changes made              |
| `--delete`  | Delete files in the target that are not in the source |
| `--quiet`   | Suppress output except for errors                     |

> [!TIP]
> Click the "Copy S3 URI" button in the S3 console to copy the URI of a file or directory.
> S3 directories are in the form `s3://bucketname/uri`

### Rename objects

You can rename objects with Renaming objects with
[`mv`](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3/mv.html),
but this operation is not atomic and it is not possible to view progress.

```sh
# instead of this
aws s3 mv s3://bucketname/oldkey s3://bucketname/newkey

# do this
aws s3 cp s3://bucketname/oldkey s3://bucketname/newkey \
    && aws s3 rm s3://bucketname/oldkey
```

The command following the `&&` will only run if the first command is successful.

### Glacier storage

[Amazon S3 Glacier storage classes](https://aws.amazon.com/s3/storage-classes/glacier/)

Files uploaded to s3 are converted to Glacier storage class after a certain
amount of time. This means that the files are not immediately accessible and
must be restored to their original form before they can be downloaded.

```sh
# restore all objects in a bucket to their original form
aws s3api restore-object --bucket bucketname --key uri --restore-request '{"Days":25,"GlacierJobParameters":{"Tier":"Standard"}}'
```

If you encounter the following warning when trying to download files from s3:

> [!WARNING]
> Object is of storage class GLACIER. Unable to perform download operations on GLACIER objects. You must restore the object to be able to the perform operation.

First, ensure that the object has been restored by running the following command:

```sh
aws s3api head-object --bucket "${bucketname}" --key "${uri}"
```

If you see the above warning when trying to make recursive calls to aws objects that have already been restored, rerun the command using the `--force-glacier-transfer` flag. There is no real error, this is just the way the aws cli handles the situation.

```sh
aws s3 cp s3://bucketname/uri/ . --recursive --force-glacier-transfer
```

Check out this [issue](https://github.com/aws/aws-cli/issues/1699) for more info.

```sh
# copy files to/from s3 bucket
aws s3 sync <source> <destination>

# copy all files of a certain type to local
aws s3 cp s3://bucketname/uri/*.fastq.gz .
```

## Extra

### Mount S3 bucket as a filesystem

Installation:

```sh
wget https://s3.amazonaws.com/mountpoint-s3-release/latest/x86_64/mount-s3.deb
sudo apt-get install ./mount-s3.deb -y && rm mount-s3.deb
```

To mount

## Other CLI Tools

### `ssh`

edit `~/.ssh/config`

- add the location of the private key file so you don't have to specify it with `-i` each time you connect
- add the `User` and `Hostname` fields so you don't have to specify them each time

```sh
# example ~/.ssh/config
Host aws
    Hostname ec2-1-234-5-6.compute-1.amazonaws.com
    User ubuntu
    IdentityFile ~/.ssh/aws.pem
```

### `scp`

- "secure copy" files between computers using `ssh`
- this means the config from `~/.ssh/config` is used

```sh
# copy file to home dir of remote aws instance
scp localfile.txt aws:~

# copy remote file to pwd
scp aws:~/remotefile.txt .
```

### `rsync`

- useful for keeping all files in a directory up-to-date

```sh
# copy all files in a directory to a remote server
rsync -avz --progress /path/to/local/dir/ aws:/path/to/remote/dir/
```

### `tmux`

Weird stuff can happen with "nested" sessions over `ssh`.
If you want to attach to a tmux session on a remote server,
you need to use the `-t` flag since `tmux` is not a login shell.

```sh
ssh aws             # works
ssh aws tmux a      # huh?
ssh aws -t tmux a   # ok
```

### `vim`

Once you have ssh configured, you can use vim to edit files remotely thanks to
the `netrw` plugin that comes shipped with `vim`.

```sh
vim scp://aws/remote/path/to/file
```

Copy current vim buffer to remote server

```vim
:!scp % aws:~/path/to/remote/file
```

Inside vim, you can use the `:Explore` command to browse the remote server.
Read more about it with `:h netrw` from inside vim.
