# Packages

[Bioconda](https://bioconda.github.io/index.html) lets you install thousands
of software packages related to biomedical research using the
[conda](https://docs.conda.io/en/latest/) package manager.[^1]

So to use Bioconda to handle dependencies, you need to install `conda` first.
Here is the first of many potential pitfalls of streamlining the installation
process; there are multiple ways to install the package manager that is suppsoed
to resolve the issue of having multiple package managers. Bioconda recommends
installing conda via the [Miniconda installer](https://docs.anaconda.com/miniconda/),
among other [installers](https://docs.conda.io/projects/conda/en/stable/user-guide/install/index.html).

Installing packages as a non-root user is complicated and often leads to broken
packages with conflicting dependencies. [^2] Virtual environments are a solution,
but they can be cumbersome to manage. Tools that aim to streamline and simplify
the setup of virtual environments, like [`conda-env-mod`](https://github.com/amaji/conda-env-mod)
can help, but they come with their own sets of issues. For example,
`conda-env-mod` allows users to use either `conda` or `pip` to install packages,
and macOS users will be familiar with warnings like this one:

```console
error: externally-managed-environment

× This environment is externally managed
╰─> To install Python packages system-wide, try brew install
    xyz, where xyz is the package you are trying to
    install.
...
```

For these reasons, we'll use `micromamba` instead of `conda` to install packages
**AND** to create and manage virtual environments. `micromamba` is a tiny version
of the mamba package manager; both of which are drop-in replacements for `conda`,
with all the same functionality.

## Mamba and Micromamba

[Read the docs!](https://mamba.readthedocs.io/en/latest/index.html)

Hooray for cross-platform installation scripts!

```sh
"${SHELL}" <(curl -L micro.mamba.pm/install.sh)
```

optionally, enable shell completion

```sh
micromamba shell completion
exec $SHELL # restart the shell
```

> [!NOTE]
> If you encounter this:
>
> ```console
> critical libmamba The given prefix does not exist: "/home/ubuntu/micromamba/envs/completion"
> ```
>
> run:
>
> ```sh
> mkdir -p /home/ubuntu/micromamba/envs/completion
> ```

We can alias `conda` to `micromamba` since it is a drop-in replacement:

```sh
alias conda=micromamba
#alias mm=micromamba
```

#### Example commands

```sh
micromamba self-update
micromamba create -n /path/to/env
```

Creating a new environment places it in the `envs` directory
the _root prefix_ set by `$MAMBA_ROOT_PREFIX` environment variable.

`$ micromamba create -n RNAseq` gives us:

```console
Empty environment created at prefix: /home/ubuntu/micromamba/envs/RNAseq
```

Now we can add our packages:

```sh
micromamba install -n RNAseq -c bioconda -c conda-forge fastqc
```

> micromamba .
> It is a statically linked C++ executable with a separate command line interface.
> It does not need a base environment and does not come with a default version of Python.

## Bioconda

Bioconda is a [`channel`](https://mamba.readthedocs.io/en/latest/advanced_usage/more_concepts.html#channel),
and its documentation recommends the following configuration:

```sh
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
conda config --set channel_priority strict
```

A .condarc file is created in the user's home directory with the following contents:

```.condarc
channels:
  - defaults
  - bioconda
  - conda-forge
channel_priority: strict
```

However, Mamba documentation recommends against using any of the
[Anaconda default channels](https://docs.anaconda.com/working-with-conda/reference/default-repositories/).
by deactivating them, rather than deprioritizing them...

Instead of fighting against defaults, write spec files:

```yaml
name: RNAseq
channels:
  - bioconda
  - conda-forge
dependencies:
  - fastqc
  - hisat2
  - bwa
  - bowtie2
  - samtools
  - htslib
  - bcftools
  - stringtie
  - bowtie
  - subread
```

Then create the environment:

```sh
# it doesn't matter if you use .yml or .yaml, but be consistent!
micromamba env create -f RNAseq.yaml
```

When you correctly activate the environment, the usual prompt
will be prefixed with the name of the environment in parentheses:

```console
(RNAseq) ubuntu@ip-172-31-70-15:~/micromamba/envs$
```
