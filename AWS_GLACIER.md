# Glacier storage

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
