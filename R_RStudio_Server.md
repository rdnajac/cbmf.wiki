# RStudio Server

RStudio Server enables you to provide a browser based interface to a version
of R running on a remote Linux server, AWS, or Docker container. Here, we'll
be Installing and connecting to RStudio Server on an AWS EC2 instance.

## Installation

Refer to the [RStudio Server installation](https://posit.co/download/rstudio-server/) page.

## Connection 
To connect to a running RStudio Server, you'll need to know the public IP address of your
EC2 instance. You can find this in the AWS console under the `Description` tab of the
instance (or under `Connect` if you're using the new console).

> [!NOTE]
> Make sure the security group for your EC2 instance allows inbound traffic on port 8787.
> For more details, click [here](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/authorizing-access-to-an-instance.html).

## RStudio Server login

RStudio Server login is the same login as the underlying Linux system.
The default username `ubuntu` is preconfigured with an empty password, so
we can't use that to login to RStudio Server.

## Adding users

To create a new user that can login to RStudio Server, we need to add a new user
to the underlying Linux system. To do this run this command in the EC2 instance terminal:

```sh
sudo adduser newuser
```

> [!NOTE]
> The console in RStudio Server is a valid alternative to the terminal.
> It should be set up with root privileges, so you can run the `adduser` command there.

Follow the prompts to set a password and other (optional) user information. If all
goes well, a new home directory will be created for the user under `/home/newuser`.
This is also where the user's RStudio Server files will be stored.

