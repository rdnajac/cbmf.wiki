# R, RStudio, and RStudio Server

R is a programming language and software environment for statistical computing and graphics.

RStudio is an integrated development environment (IDE) for R.
It includes a console, syntax-highlighting editor that supports direct code
execution, as well as tools for plotting, history, debugging and workspace management.

RStudio Server enables you to provide a browser based interface to a version
of R running on a remote Linux server, AWS, or Docker container. Here, we'll
be installing and connecting to RStudio Server on an AWS EC2 instance.

## Installation

If you have a fresh EC2 instance, you can install RStudio Server by running this installation script
as the `root` user (with `sudo` privileges):

```sh
sudo bash <(curl -L https://raw.githubusercontent.com/rdnajac/cbmf/main/scripts/install_RStudioServer)
```

The `<(curl -L URL)` syntax is a bash process substitution creates a
temporary file descriptor that can be used as an input for commands.

`raw.githubusercontent.com` is a service that serves raw files directly from GitHub,
so we get just the plain text file of the installation commands.

### Installing locally

You can send ssh commands to the EC2 instance from your local terminal:

```sh
ssh -i /path/to/private-key.pem ubuntu@ip-address 'bash -s' < /path/to/install_RStudioServer
```


