# Kata Containers User Guide

:warning: :warning: :warning: :warning: :warning: :warning: :warning: :warning: :warning: :warning: :warning: :warning: :warning:

**THIS DOCUMENT IS A WorkInProgress**

:warning: :warning: :warning: :warning: :warning: :warning: :warning: :warning: :warning: :warning: :warning: :warning: :warning:

* [Kata Containers User Guide](#kata-containers-user-guide)
   * [What is Kata Containers?](#what-is-kata-containers)
* [Installation](#installation)
   * [Supported platforms](#supported-platforms)
   * [docker](#docker)
      * [compose](#compose)
   * [Kubernetes](#kubernetes)
      * [pods](#pods)
   * [Zun](#zun)
* [Configuration](#configuration)
   * [Images](#images)
   * [Memory](#memory)
      * [memory allocation](#memory-allocation)
   * [CPUs](#cpus)
   * [filesystems and storage](#filesystems-and-storage)
      * [host graph drivers](#host-graph-drivers)
         * [non-block exposed (overlay et. al.)](#non-block-exposed-overlay-et-al)
         * [block exposed (devicemapper et. al.)](#block-exposed-devicemapper-et-al)
      * [rootfs mounts](#rootfs-mounts)
      * [volume mounts](#volume-mounts)
      * [Types of filesystems](#types-of-filesystems)
      * [SPDK](#spdk)
      * [CEPH et. al.](#ceph-et-al)
   * [VM features](#vm-features)
      * [Hypervisors](#hypervisors)
      * [Kernels](#kernels)
         * [tracking stable](#tracking-stable)
         * [required features](#required-features)
         * [kernel-per-pod](#kernel-per-pod)
      * [rootfs](#rootfs)
         * [images](#images)
         * [initrd](#initrd)
      * [PC types](#pc-types)
      * [QEMU versions](#qemu-versions)
         * [NEMU](#nemu)
      * [Random and entropy](#random-and-entropy)
      * [direct hardware mapping](#direct-hardware-mapping)
         * [SR-IOV](#sr-iov)
         * [docker device arguments](#docker-device-arguments)
      * [notes on scaling](#notes-on-scaling)
      * [migration](#migration)
      * [KSM](#ksm)
      * [DAX](#dax)
      * [balloooning](#balloooning)
      * [pinning on the host](#pinning-on-the-host)
   * [networking](#networking)
      * [veth](#veth)
      * [macvtap](#macvtap)
      * [CNI](#cni)
      * [CNM](#cnm)
      * [DPDK](#dpdk)
      * [VPP](#vpp)
      * [config `disable_new_netns`](#config-`disable_new_netns`)
   * [Security layers](#security-layers)
      * [SElinux](#selinux)
      * [seccomp](#seccomp)
      * [AppArmor](#apparmor)
* [Appendix](#appendix)
   * [Things that are missing...](#things-that-are-missing)

This Kata Containers User Guide aims to be a comprehensive guide to the explanation of,
installation, configuration, and use of Kata Containers.

The Kata Containers [source repositories](https://github.com/kata-containers) contain
significant amounts of other documentation, covering some subjects in more detail.

## What is Kata Containers?

Kata Containers is, as defined in the [community repo](https://github.com/kata-containers/community):

> Kata Containers is an open source project and community working to build a standard implementation of lightweight Virtual Machines (VMs) that feel and perform like containers, but provide the workload isolation and security advantages of VMs.

It is a drop in additional OCI compatible container runtime, which can therefore be used
with [Docker](https://www.docker.com/) and [Kubernetes](https://kubernetes.io/).

# Installation

## Supported platforms

Kata Containers is primarily a Linux based application. It can be installed on the most
common Linux distributions, using the common Linux packaging tools.


Details on installation can be found in [documentation repository](https://github.com/kata-containers/documentation/tree/master/install).

For the curious, adventurous, developers or those using a distribution not presently
supported with pre-built pacakges, Kata Containers can be
[installed from source](https://github.com/kata-containers/documentation/blob/master/Developer-Guide.md). If you are on a distribution that is not presently supported, please feel free
to reach out to the [community](https://github.com/kata-containers/community#community) to
discuss adding support. Of course, contributions are [most welcome](https://github.com/kata-containers/community/blob/master/CONTRIBUTING.md).

## docker

Kata Containers can be installed into Docker as an additional container runtime. This does
not remove any functionality from Docker. You can choose which container runtime is the
default for Docker if none is specified. You can run Kata Container runtime containers
in parallel with other contianers using a different container runtime (such as the default
Docker `runc` runtime).

Instructions on how to configure Docker to add Kata Containers as a runtime can be found
in the [documentation repository](https://github.com/kata-containers/documentation/tree/master/install/docker)

### compose

It should be noted, that presently Kata Containers may not function fully in all
`docker compose` situations. In particular, Docker compose makes use of network links to
supply its own internal DNS service, which is difficult for Kata Containers to replicate.
Work is on-going, and the Kata Containers [limitations](https://github.com/kata-containers/documentation/blob/master/Limitations.md)
document can be checked for the present state.

## Kubernetes

Kata Containers can be integrated as a runtime into Kubernetes. Kata Containers can be
integrated via either CRI-containerd or CRI-O.

For details on configuring Kata Containers with CRI-containerd see this [document](https://github.com/kata-containers/documentation/blob/master/how-to/how-to-use-k8s-with-cri-containerd-and-kata.md)

### pods

Note that pods have some different functionality from straight docker - and note them
throughout the document (such as memory and cpu scaling).

## Zun

Kata Containers can be used as a runtime for OpenStack by integrating with [Zun](https://wiki.openstack.org/wiki/Zun). Details on how to set this integration up can be found in [this document](https://github.com/kata-containers/documentation/blob/master/zun/zun_kata.md)

# Configuration

Kata Containers has a comprehensive TOML based configuration file. Much of the information
on the available configuration options is contained directly in [that file](https://github.com/kata-containers/runtime/blob/master/cli/config/configuration.toml.in).
This section expands on some of the details and finer points of the configuration.

## Images

Kata Containers supports [rootfs images and initrd images](https://github.com/kata-containers/osbuilder). It also supports running with either the [`kata-agent`](https://github.com/kata-containers/agent) as the init process, or [systemd](https://github.com/systemd/systemd).

The [`kata-containers-image` package](https://github.com/kata-containers/packaging/tree/master/obs-packaging/kata-containers-image) includes both a rootfs-based image and an initrd-based image. Currently, the default [`configuration.toml` configuration file](https://github.com/kata-containers/runtime#configuration) specifies a rootfs image using systemd as the init daemon.

To help decide which combination of image and init daemon is appropriate for your uses, consider the following table:

| Image type | init | Boot speed | Image Size | Supports Factory? | Supports agent tracing? | Supports debug console? | Notes |
|-|-|-|-|-|-|-|-|
| rootfs | systemd | good | small | no | yes | yes | Flexible as easy to customise |
| rootfs | agent | fastest | smaller | no | yes | no |  |
| initrd | agent | faster | smallest | yes | no | no | Not as flexible as systemd-based image |
| initrd | systemd | n/a | n/a | n/a | n/a | no | Not supported |

> **Note:**
>
> To determine what type of image your system is configured for, run the following command and look at the "Image details" information:
>
> ```
> $ sudo kata-collect-data.sh
> ```
>
> Or, to just see the details, run:
>
> ```
> $ sudo kata-collect-data.sh | sed -ne "/osbuilder:/, /\`\`\`/ p" | egrep "description:|agent-is-init-daemon:"
> ```

## Memory

As Kata Containers runs containers inside VMs it differs from software containers in
how memory is allocated and restricted to the container. VMs are allocated an amount
of memory, whereas software containers can run either unconstrained (they can access,
and share with other containers, all of the host memory), or they can have some constraints
imposed upon them via [hard or soft limits](https://docs.docker.com/config/containers/resource_constraints/#limit-a-containers-access-to-memory).

### memory allocation

If no constraints are set, then Kata Containers will set the VM memory size using a
combination of the [value set in the runtime config file](https://github.com/kata-containers/runtime/blob/master/cli/config/configuration.toml.in#L80-L83), which is [2048 MiB](https://github.com/kata-containers/runtime/blob/master/Makefile#L131-L132) by default, plus 
the addition of the requested constraint.

Kata Containers gets the memory constraint information from the OCI JSON file passed to it
by the orchestration layer. In the case of Docker, these can be set on the [command line](https://docs.docker.com/config/containers/resource_constraints/#memory)
For Kubernetes, you can set up [memory limits and requests](https://kubernetes.io/docs/tasks/administer-cluster/manage-resources/memory-default-namespace/)

> **Note** We should detail how limits and requests map into Kata VMs.

## CPUs

If the container orchestrator provides CPU constraints, then Kata Containers configures the
VM per those constraints (rounded up to the nearest whole CPU), plus one extra CPU (to cater
for any VM overheads). More details can be found in the [cpu constraints document](https://github.com/kata-containers/documentation/blob/master/constraints/cpu.md)

## filesystems and storage

### host graph drivers

Briefly explain that Kata maps in rootfs differently depending on the host side graph driver. block or 9p.

#### non-block exposed (overlay et. al.)

#### block exposed (devicemapper et. al.)

### rootfs mounts

### volume mounts

### Types of filesystems

### SPDK

### CEPH et. al.

## VM features

### Hypervisors

### Kernels

#### tracking stable

#### required features

#### kernel-per-pod

### rootfs

#### images

#### initrd

### PC types

### QEMU versions

#### NEMU

[NEMU]() is a version of the QEMU hypervisor specifically tailored for lightweight cloud use cases. NEMU
can be integrated and used with Kata Containers. A guide can be found in [this document](https://github.com/kata-containers/documentation/blob/master/how-to/how-to-use-kata-containers-with-nemu.md)

### Random and entropy

### direct hardware mapping

#### SR-IOV

Kata Containers supports passthrough of [SR-IOV](https://en.wikipedia.org/wiki/Single-root_input/output_virtualization)
 devices to the container workloads. A guide on configuration
can be found [in this document](https://github.com/kata-containers/documentation/blob/master/use-cases/using-SRIOV-and-kata.md)

#### docker device arguments

#### GPU

Kata Containers supports direct GPU assignment to containers. Documentation can be found [here](https://github.com/kata-containers/documentation/blob/master/use-cases/GPU-passthrough-and-Kata.md)

### notes on scaling
ptys, file handles, network size.

### migration

### KSM

### DAX

### balloooning

### pinning on the host

## Networking

This section covers the configurations and variations of networking supported by Kata Containers.

It covers the default networking cases, as well as advanced use cases and acceleration techniques.

### veth

### macvtap

### CNI

Kata Containers supports the [CNI](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/#cni) networking plugins by default. This is the preferred networking model for use with Kata Containers and Kubernetes.

### CNM

Kata Containers [does support](https://github.com/kata-containers/runtime/blob/master/virtcontainers/README.md#cnm) the [CNM]() networking model, but the [CNI](#cni) is the preferred model.

### DPDK

Kata Containers can be used with [DPDK](https://www.dpdk.org/). An example can be found in the Kata Containers
[VPP guide](https://github.com/kata-containers/documentation/blob/master/use-cases/using-vpp-and-kata.md)

### VPP

Kata Containers can use [VPP](https://wiki.fd.io/view/VPP). Instructions can be found in [this document](https://github.com/kata-containers/documentation/blob/master/use-cases/using-vpp-and-kata.md)

### config `disable_new_netns`

If this option in configuration.toml file is true, kata-runtime will not create a standalone network namespace for hypervisor (like qemu) and shim processes. They will live in the host network namespace.

- This option may have some potential impacts to your host. It should only be used by people who know what they're doing.

- `disable_new_netns` conflicts with `enable_netmon`

- It is only used when you want to do some custom works on networks.

- If you are using docker, `disable_new_netns` only works with `docker run --net=none`

## Security layers

There are a number of different security tools and layers that can be applied at a number of different
levels (such as on the host or inside the container) in Kata Containers. This section details which layers
are supported and where, and if they are enabled by default or not.

### SELinux

There are plans to construct a host side [SELinux](https://en.wikipedia.org/wiki/Security-Enhanced_Linux)
profile for Kata Containers.

There has also been discussion and valid use cases proposed for enabling SELinux inside the containers, in
particular in the case of multi-container pods, where SELinux isolation between the containers may be desirable.

### seccomp

[seccomp](https://en.wikipedia.org/wiki/Seccomp) is supported by Kata Containers inside the guest container,
but is not enabled by default in the shipped rootfs (as it adds overheads to the system that not all users may
want).

seccomp can be enabled by building a new rootfs image using [osbuilder](https://github.com/kata-containers/osbuilder), whilst setting `SECCOMP=true` in your environment.

### AppArmor

[AppArmor](https://en.wikipedia.org/wiki/AppArmor) support is [not currently present](https://github.com/kata-containers/runtime/issues/707)
 in Kata Containers.

# Appendix

## Things that are missing...

entropy
