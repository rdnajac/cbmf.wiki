# R, RStudio, and RStudio Server

R is a programming language and software environment for statistical computing and graphics.

RStudio is an integrated development environment (IDE) for R.
It includes a console, syntax-highlighting editor that supports direct code
execution, as well as tools for plotting, history, debugging and workspace management.

RStudio Server enables you to provide a browser based interface to a version
of R running on a remote Linux server, AWS, or Docker container. Here, we'll
be installing and connecting to RStudio Server on an AWS EC2 instance.

## Installation

Run this command to download and run code from a script on GitHub:

```bash
bash <(curl -L https://raw.githubusercontent.com/rdnajac/cbmf/main/scripts/helpers/install_RStudioServer)
```

The `<(curl -L URL)` syntax is a bash process substitution creates a
temporary file descriptor that can be used as an input for commands.

`raw.githubusercontent.com` is a service that serves raw files directly from GitHub,
so we get just the plain text file of the installation commands.

## Prerequisites

In order to access RStudio Server, you'll need to know the public IP address of your
EC2 instance. You can find this in the AWS console under the `Description` tab of the
instance (or under `Connect` if you're using the new console).

### AWS EC2 Instance

Make sure the security group for your EC2 instance allows inbound traffic on port 8787.

If there is an ssh key associated with the instance, make sure you have a copy of the
private key with permissions set to `400`:

```sh
chmod 600 /path/to/private-key.pem
```

### RStudio Server login

RStudio Server login is the same login as the underlying Linux system.
The default username `ubuntu` is preconfigured with an empty password, so
we can't use that to login to RStudio Server.

To create a new user, run this command in the EC2 instance terminal:

```sh
sudo adduser wuser
```

Follow the prompts to set a password and other (optional) user information. If all
goes well, a new home directory will be created for the user under `/home/newuser`.
This is also where the user's RStudio Server files will be stored.

```sh

```
