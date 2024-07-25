# ☁️ Amazon Web Services 

[Install the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).
Optionally, [set up command completion](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-completion.html).

References:

- [AWS CLI Command Reference](https://docs.aws.amazon.com/cli/latest/index.html)
- [IAM CLI Command Reference](https://docs.aws.amazon.com/cli/latest/reference/iam/index.html)
- [EC2 CLI Command Reference](https://docs.aws.amazon.com/cli/latest/reference/ec2/index.html)
- [S3 CLI Command Reference](https://docs.aws.amazon.com/cli/latest/reference/s3/index.html)

## IAM

Make users, groups, and policies.

### Users

### Groups

### Policies

## EC2

EC2 (Elastic Compute Cloud) instances are virtual servers that you can spin up 
and down as needed. They are billed by the hour and you can choose from a
variety of instance [types](https://aws.amazon.com/ec2/instance-types/).


## S3

S3 (Simple Storage Service) is a cloud storage service that allows you to store
and retrieve files. It is a good place to store large files that you want to
keep around for a while.

### Rename objects

You can rename objects with Renaming objects with
[`mv`](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3/mv.html).

```sh
aws s3 mv s3://bucketname/oldkey s3://bucketname/newkey
```

This unfortunately does not make it easy to view progress.

Instead, `cp` then `rm`.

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

## Additional CLI Tools

### `ssh`

edit `~/.ssh/config`

- add the location of the private key file so you don't have to specify it with `-i` each time you connect
- add the `User` and `Hostname` fields so you don't have to specify them each time

```sh
# example ~/.ssh/config
Host aws
    Hostname ec2-3-235-0-0.compute-1.amazonaws.com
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

``` vim
:!scp % aws:~/path/to/remote/file
```

Inide vim, you can use the `:Explore` command to browse the remote server.
Read more about it with `:h netrw` from inside vim.
