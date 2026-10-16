# Introduction <!-- omit in toc -->
The following installation instructions are suitable for **Linux** based operating systems.

In theory, BeEF should work on any operating system which can run Ruby 3.0+ and NodeJS. However, only MacOS and Linux are officially supported.

You will not find MacOS installation instructions in this guide. For community-contributed (unmaintained) macOS/RVM instructions, see [[MAC OSX installation using RVM|MAC-OSX-installation-using-RVM]].

Alternatively, running BeEF through Docker alleviates any host setup pains. Refer to the [[Docker Setup|Docker-Setup]] instructions.

#### Table of Contents <!-- omit in toc -->
- [Prerequisites](#prerequisites)
- [Start BeEF](#start-beef)
- [Testing](#testing)
- [Updating](#updating)

## Prerequisites

### Ruby

BeEF requires Ruby 3.0 (or newer). Refer to your operating system documentation
for instructions to install the latest stable version of Ruby and Ruby Developer Tools.

If your operating system package manager does not support Ruby version 3.0 (or newer),
you can add the brightbox ppa repository for the latest version of Ruby:

```bash
$ sudo apt-add-repository -y ppa:brightbox/ruby-ng
```

Alternatively, consider using a Ruby environment manager such as
[rbenv](https://github.com/rbenv/rbenv) or
[rvm](https://rvm.io/rvm/install).

These are command line tools that allow for simple management of different Ruby environments.

### Bundler

Bundler is essential for tracking and installing the correct gems in ruby projects.

```bash
$ gem install bundler
```

### Source

Obtain application source code either by downloading the latest archive:

```bash
$ wget https://github.com/beefproject/beef/archive/master.zip
```

Or cloning the Git repository from GitHub:

```bash
$ git clone https://github.com/beefproject/beef
```


### Installation

Once a suitable version of Ruby is installed, run the
[install script](https://github.com/beefproject/beef/blob/master/install) in the BeEF directory:

```bash
$ ./install
```

This script installs the required operating system packages, NodeJS,
and all the prerequisite Ruby gems.

Upon successful installation, be sure to read the
[Configuration](https://github.com/beefproject/beef/wiki/Configuration)
page on the wiki for important details on configuring and securing BeEF.


### Start BeEF

To start BeEF, first change the username and password config.yaml and then simply run:

```bash
  $ ./beef
```

### Testing

If you want to install the test pre-requisites just run:

``` bash
$ sudo apt-get install espeak lame
$ bundle install --with test
```

This will install the pre-requisite gems for tests.

If you want to run the test suit run:

```bash
$ bundle exec rake
```

### Updating

Due to the fast-paced nature of web browser development and webappsec landscape,
it's best to regularly update BeEF to the latest version.

If you're using BeEF from the GitHub repository, updating is as simple as:

```bash
$ ./update-beef
```
OR manually with
```bash
$ git pull
$ bundle install
```

***
[[Introducing BeEF|Introducing BeEF]] | [[Configuration|Configuration]]
