# Tiny Cloud

The Tiny Cloud bootstrapper performs critical initialization tasks for cloud
instances during their first boot.  Unlike the more popular and feature-rich
[cloud-init](https://cloudinit.readthedocs.io/en/latest), Tiny Cloud seeks to
do just what is necessary with a small footprint and minimal dependencies.

A direct descendant of [tiny-ec2-bootstrap](
https://gitlab.alpinelinux.org/alpine/cloud/tiny-ec2-bootstrap), Tiny Cloud
works with multiple cloud providers.  Currently, the following are supported:
* [AWS](https://aws.amazon.com) - Amazon Web Services
* [Azure](https://azure.microsoft.com) - Microsoft Azure
* [DigitalOcean](https://digitalocean.com) - DigitalOcean
* [GCP](https://cloud.google.com) - Google Cloud Platform
* [Hetzner](https://www.hetzner.com) - Hetzner Cloud
* [Incus](https://linuxcontainers.org/incus) - Incus Containers and Virtual Machines
* [NoCloud](
  https://cloudinit.readthedocs.io/en/latest/reference/datasources/nocloud.html
  ) - cloud-init's NoCloud provider (AWS-compatible metadata)
* [OCI](https://cloud.oracle.com) - Oracle Cloud Infrastructure
* [Scaleway](https://www.scaleway.com) - Scaleway Cloud

Tiny Cloud is also used for Alpine Linux's experimental "auto-install" feature.

## Features

The following actions will occur ***only once***, during the initial boot of an
instance:
* detect which cloud provider is present _(unless explicitly specified)_
* expand the root filesystem to use all available root device space
* set up default network interfaces, if necessary
* enable `sshd`, if necessary
* save instance user-data to a file, decompress if necessary
* create default cloud user, if necessary
* set the instance's hostname from instance meta-data
* install SSH keys from instance meta-data to the cloud user account's
  `authorized_keys` file
* if instance user-data is a script, execute it at the end of the **default**
  runlevel
* mark the bootstrap of the instance as "complete"

Other cloud specific and user-data handler specific actions may also occur.

Also included is a handy `imds` client script for easy access to an instance's
IMDS data.

## Requirements

As Tiny Cloud is meant to be tiny, it has few dependencies:
* Busybox (`ash`, `wget`, etc.)
* `e2fsprogs-extra` (for `resize2fs`)
* `openssh-server`
* `partx`
* `sfdisk`
* [`yx`](https://gitlab.com/tomalok/yx) (for extracting data from YAML or JSON files)

_Tiny Cloud has been developed specifically for use with the
[Alpine Cloud Images](
  https://gitlab.alpinelinux.org/alpine/cloud/alpine-cloud-images)
project, and as such, it is currently tailored for use with [Alpine Linux](
https://alpinelinux.org), the [OpenRC](https://github.com/OpenRC/openrc) init
system, and the `ext4` root filesystem.  If you would like to see Tiny Cloud
supported on additional distributions, init systems, and/or filesystems, please
open an issue with your request -- or better yet, submit a merge request!_

## Installation

Typically, Tiny Cloud is installed and configured when building a cloud image,
and is available on Alpine Linux as the [`tiny-cloud`](
  https://pkgs.alpinelinux.org/packages?name=tiny-cloud*) APKs...
```
apk add tiny-cloud
```
This will install the necessary init scripts, libraries, etc. plus any missing
dependencies for Tiny Cloud.  To also explicitly configure Tiny Cloud to use a
specific supported cloud, you can install...
```
apk add tiny-cloud-<cloud>
```

Alternately, you can download a release tarball, and use `make` to install it.

Next, enable the RC scripts...
```
tiny-cloud --enable
```

That's it!  On the next boot, Tiny Cloud will bootstrap the instance.

## Configuration

By default, Tiny Cloud expects configuration at `/etc/tiny-cloud.conf`,
The stock [`lib/tiny-cloud/tiny-cloud.conf`](lib/tiny-cloud/tiny-cloud.conf)
file contains details of all tuneable settings.

Tiny Cloud tries to autodetect (supported) clouds as of 3.1.0.  The default
value for `CLOUD` is `auto`.

However, if you want to explicitly set a cloud provider, you can do so in the
conf file.  Current valid values are `aws`, `azure`, `digitalocean`, `gcp`,
`hetzner`, `incus`, `nocloud`, `oci`, and `scaleway`.

Alternatively, you can add `tinycloud=cloud=<cloud>` (preferred) or `ds=<cloud>`
(cloud-init compatible) to the kernel `/proc/cmdline` (preferred) or
`/sys/class/dmi/id/product_serial` (QEMU hack) is another way to explicitly
choose a cloud provider.

### Custom Metadata Service Endpoint

For custom or non-standard metadata services, you can
override the default IMDS endpoint by setting `IMDS_ENDPOINT` in
`/etc/tiny-cloud.conf`:

```sh
# For Tinkerbell or other custom metadata services
IMDS_ENDPOINT=192.0.2.1:50061
```

The default endpoint is `169.254.169.254` for most cloud providers. This
setting allows you to specify a custom IP address and optional port for the
metadata service.

### AWS Metadata API Version

For AWS-compatible metadata services that don't support IMDSv2 tokens (like
Tinkerbell's Hegel), you can specify the API version in `/etc/tiny-cloud.conf`:

```sh
# Use IMDSv1 (2009-04-04) without tokens for Tinkerbell
CLOUD=aws
IMDS_ENDPOINT=192.0.2.1:50061
IMDS_URI=2009-04-04
```

The default is `latest` which uses IMDSv2 with token authentication. Setting
`IMDS_URI=2009-04-04` uses the older IMDSv1 API without tokens.

## Operation

The first time an instance boots -- either freshly instantiated from an image,
or after installation on a pre-existing instance -- Tiny Cloud sets up the
instance in four phases...

### Boot Phase

This phase does not depend on the cloud provider's Instance Meta-Data Service
(IMDS), and does not require networking to be up.  Default networking
confinguration is set up, `sshd` is enabled (but not started), and the root
partition is expanded.

### Early Phase

After networking is up, and the cloud provider's IMDS is available, this phase
is primarily responsible for retrieving the instance's User-Data for use by
later phases.

User-Data is stored at `/var/lib/cloud/user-data`, and will be decompressed, if
necessary.  Currently supported compression algorithms are `gzip`, `bzip2`,
`unxz`, `lzma`, `lzop`, `lz4`, and `zstd`.  _(Note that `lz4` and `zstd` are
not installed in Alpine by default, and would need to be added to the image.)_

### Main Phase

When networking, IMDS, and User-Data are all availabile, this is the phase
takes care of the majority of bootstrapping actions that require them --
setting up the instance hostname, creating default cloud user, and installing
SSH keys for it.

Additional main phase actions may be taken if there is a User-Data handler
defined for its content type, and those actions are associated with the main
phase.

### Final Phase

The very last thing to be run in the **default** runlevel this phase will
execute the saved User-Data, if it is a script starting with `#!`; its output
(combined STDOUT and STDERR) and exit code are saved to `/var/log/user-data.log`
and `/var/log/user-data.exit`.

Additional final phase actions may be taken if there is a User-Data handler
defined for its content type, and those actions are associated with the final
phase.  For example, a _small subset_ of `#cloud-config` is supported, and
`#alpine-config` extends that with a couple of Alpine-specific setups.

The very last action to be taken is to mark the instance's bootstrap as
"complete", so that future reboots do not re-boostrap the instance.

### Skipping Init Actions

If you need to skip any individual init script actions (for example, if you
have a different means to set the instance hostname), you can set the
`SKIP_INIT_ACTIONS` config to a whitespace-separated list of actions to skip.

### Further Reboots

After the initial bootstrap of an instance, the init scripts are largely a
no-op.

To force the init scripts to re-run on the next boot...
```
tiny-cloud --bootstrap incomplete
```
If you're instantiating an instance in order to create a new cloud image
(using [Packer](https://packer.io), or some other means), you will need to
do this before creating the image to ensure that instances using the new
image will also run Tiny Cloud init scripts during their first boot.

To check the status of the Tiny Cloud bootstrap, use...
```
tiny-cloud --bootstrap status
```
...which will either respond with `complete` or `incomplete`
