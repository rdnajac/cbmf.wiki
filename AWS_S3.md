# AWS S3

S3 (Simple Storage Service) is a cloud storage service that allows you to store
and retrieve files.

## Upload/Download files to/from S3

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

## Rename objects

You can rename objects with Renaming objects with
[`mv`](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3/mv.html),
but this operation is not atomic and it is not possible to view progress.

Instead, `cp` then `rm`.

```sh
# instead of this
aws s3 mv s3://bucketname/oldkey s3://bucketname/newkey

# do this
aws s3 cp s3://bucketname/oldkey s3://bucketname/newkey \
    && aws s3 rm s3://bucketname/oldkey
```

The `&&` means that the second command will only run if the first one is successful.
