![DebOps for WordPress](https://cldup.com/7ODJOzazxd-3000x3000.jpeg)

# DebOps for WordPress

**Legacy configuration only. Do not use this stack for new deployments.**
The commands below are historical instructions. The WordPress dependencies
target obsolete PHP and HHVM releases.

The HHVM role now checks for an already installed Debian package before
writing either configuration file. It no longer installs HHVM, adds a
package source or imports an APT key. The old repository and key variables
have no effect. A missing or partially installed package stops this role,
including in check mode. The read-only check requires Ansible 2.2 or later.
Other roles may have run before this check.

Existing hosts retain their old package sources, keys and software.
Inventory those separately and plan migration to a supported PHP runtime.
Do not disable certificate or package signature checks to revive the old feed.

## Documentation

Please refer to the [wiki](https://github.com/carlalexander/debops-wordpress/wiki) for full documentation,
examples and other information.

## Installation

*If you've never used DebOps or Ansible before, please refer to the "[Installation](https://github.com/carlalexander/debops-wordpress/wiki/Installation)" page of the wiki.*

To create a "DebOps for WordPress" project, you just need to:

 1. Get a copy of this repo to your computer.
 2. Make sure that DebOps is up to date by running `debops-update`.

## Usage

*If you've never used DebOps or Ansible before, please refer to the "[Configuring your server](https://github.com/carlalexander/debops-wordpress/wiki/Configuring-your-server)" page of the wiki.*

To configure a server, you need to add it to the `hosts` file in the `inventory` folder
under both the `[debops_all_hosts]` and `[wordpress]`.

```ini
# inventory/hosts

[debops_all_hosts]
wordpress.example.com

[wordpress]
wordpress.example.com
```

Once that's done, you just need to run two command lines. Each of them can take several minutes to run.

```bash
$ debops -u root
$ debops wordpress -u root
```

## Acknowledgements

DebOps is the real cornerstone of this project. This project wouldn't exists without the amazing work done
by [Maciej Delmanowski](https://github.com/drybjed).

A lot of the initial inspiration for the roles came from WPEngine's [Mecury project](https://github.com/wpengine/hgv)
and [the port](https://github.com/zach-adams/hgv-deploy-full) done by [Zach Adams](http://zach-adams.com/).

The [default Varnish configuration](https://github.com/mattiasgeniar/varnish-4.0-configuration-templates) work by
[Mattias Geniar](http://ma.ttias.be/) was critical to get a solid foundation for Varnish in WordPress.
