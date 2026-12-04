# Platform Labeler Plugin

<!--
[![CII Best Practices](https://bestpractices.coreinfrastructure.org/projects/3537/badge)](https://bestpractices.coreinfrastructure.org/projects/3537)
-->

Adds labels to Jenkins agents based on characteristics of the operating system running the agent.

Labels commonly include operating system name, version, architecture, and Windows feature update.

## Intel / AMD x64 (amd64)

| Platform                        | OS Name            | Version        | Architecture |
| ------------------------------- | ------------------ | -------------- | ------------ |
| Alma Linux 8                    | `AlmaLinux`        | `8.10`         | `amd64`      | // EOL: 31 Mar 2029
| Alma Linux 9                    | `AlmaLinux`        | `9.9`          | `amd64`      | // EOL: 31 May 2032
| Alma Linux 10                   | `AlmaLinux`        | `10.3`         | `amd64`      | // EOL: 31 May 2035
| Alpine 3.22                     | `Alpine`           | `3.22.8`       | `amd64`      | // EOL: 01 May 2027
| Alpine 3.23                     | `Alpine`           | `3.23.8`       | `amd64`      | // EOL: 01 Nov 2027
| Alpine 3.24                     | `Alpine`           | `3.24.4`       | `amd64`      | // EOL: 01 May 2028
| Alpine 3.25                     | `Alpine`           | `3.25.0`       | `amd64`      | // EOL: 01 Nov 2029
| Amazon Linux 2023               | `Amazon`           | `2023`         | `amd64`      | // EOL: 15 Mar 2028
| Azure Linux 3.0                 | `AzureLinux`       | `3.0`          | `amd64`      | // EOL: 31 May 2027
| Azure Linux 4.0                 | `AzureLinux`       | `4.0`          | `amd64`      | // EOL: 18 Nov 2030
| Debian 12                       | `Debian`           | `12`           | `amd64`      | // EOL: 30 Jun 2028
| Debian 13                       | `Debian`           | `13`           | `amd64`      | // EOL: 30 Jun 2030
| Debian testing                  | `Debian`           | `testing`      | `amd64`      |
| Debian unstable                 | `Debian`           | `unstable`     | `amd64`      |
| Fedora 44                       | `Fedora`           | `44`           | `amd64`      | // EOL: 13 May 2027
| Fedora 45                       | `Fedora`           | `45`           | `amd64`      | // EOL:  8 Dec 2027
| FreeBSD 15                      | `freebsd`          | `15.1-RELEASE` | `amd64`      | // EOL: 31 Mar 2027
| openSUSE Leap                   | `openSUSE`         | `16.1`         | `amd64`      | // EOL: 31 Oct 2027
| Oracle Linux 8                  | `OracleServer`     | `8.10`         | `amd64`      | // EOL: 31 May 2029
| Oracle Linux 9                  | `OracleServer`     | `9.9`          | `amd64`      | // EOL: 31 May 2032
| Oracle Linux 10                 | `OracleServer`     | `10.3`         | `amd64`      | // EOL: 31 May 2035
| Red Hat Enterprise Linux 8      | `RedHatEnterprise` | `8.10`         | `amd64`      | // EOL: 31 May 2029
| Red Hat Enterprise Linux 9      | `RedHatEnterprise` | `9.9`          | `amd64`      | // EOL: 31 May 2032
| Red Hat Enterprise Linux 10     | `RedHatEnterprise` | `10.3`         | `amd64`      | // EOL: 31 May 2035
| Rocky Linux 8                   | `Rocky`            | `8.10`         | `amd64`      | // EOL: 31 May 2029
| Rocky Linux 9                   | `Rocky`            | `9.9`          | `amd64`      | // EOL: 31 May 2032
| Rocky Linux 10                  | `Rocky`            | `10.3`         | `amd64`      | // EOL: 31 May 2035
| SUSE Linux Enterprise Server 15 | `SUSE`             | `15`           | `amd64`      | // EOL: 31 Jul 2031
| SUSE Linux Enterprise Server 16 | `SUSE`             | `16.1`         | `amd64`      | // EOL: 30 Nov 2028
| Ubuntu 22                       | `Ubuntu`           | `22.04`        | `amd64`      | // EOL:  1 Apr 2027
| Ubuntu 24                       | `Ubuntu`           | `24.04`        | `amd64`      | // EOL: 31 May 2029
| Ubuntu 26                       | `Ubuntu`           | `26.04`        | `amd64`      | // EOL: 30 Apr 2031
| Windows 11                      | `windows`          | `10.0`         | `amd64`      |
| Windows Server 2016             | `WindowsServer2016`| `10.0`         | `amd64`      | // EOL: 12 Jan 2027
| Windows Server 2019             | `WindowsServer2019`| `10.0`         | `amd64`      | // EOL:  9 Jan 2029
| Windows Server 2022             | `WindowsServer2022`| `10.0`         | `amd64`      | // EOL: 14 Oct 2031
| Windows Server 2025             | `WindowsServer2025`| `10.0`         | `amd64`      | // EOL: 14 Nov 2034

## ARM 64 bit (aarch64)

| Platform                        | OS Name            | Version        | Architecture |
| ------------------------------- | ------------------ | -------------- | ------------ |
| Ubuntu 24                       | `Ubuntu`           | `24.04`        | `aarch64`    | // EOL: 31 May 2029

## ARM 32 bit (arm)

| Platform                        | OS Name            | Version        | Architecture |
| ------------------------------- | ------------------ | -------------- | ------------ |
| Raspberry Pi OS 12              | `Raspbian`         | `12`           | `arm`        | // EOL: 30 Jun 2028

## IBM System 390 (s390x)

| Platform                        | OS Name            | Version        | Architecture |
| ------------------------------- | ------------------ | -------------- | ------------ |
| Ubuntu 26                       | `Ubuntu`           | `26.04`        | `s390x`      | // EOL: 31 May 2031

On Windows computers, the plugin assigns a label based on the Windows feature update.
Feature update labels use a two digit year and a two digit month representation.
Common values for Windows feature update are `1809`, `1903`, `2009`, and `2109`.

On Linux computers, the plugin uses the output of the [`lsb_release`](https://linux.die.net/man/1/lsb_release) command if the command is available.

If `lsb_release` is not installed, labels on Linux agents will be guessed based on values in `/etc/os-release`.
Fedora Linux, Red Hat Enterprise Linux 9, and its derivatives intentionally do not deliver `lsb_release`.

Red Hat Enterprise Linux agents have another fallback based on `/etc/redhat-release`.

Agents with an older version of SuSE Linux will fallback to `/etc/SuSE-release`. Older versions of this plugin might return "sles" or "SUSE LINUX" as OS name.
This has been unified to "SUSE".

When `/etc/os-release` is used, less detailed labels may be provided because more specific version information is not included in the file.
For example:

| Platform        | Operating System | Version  | Architecture |
| --------------- | ---------------- | -------- | ------------ |
| Debian testing  | `Debian`         | `trixie` | `amd64`      |
| Debian unstable | `Debian`         | `trixie` | `amd64`      |

The types of labels can be configured globally and per agent with the 'Automatic Platform Labels' setting.

To reduce the set of labels defined for an agent, activate 'Automatic Platform Labels' in the Node Properties section and select the desired label types.

## Configuration as code

The platform labeler plugin supports configuration as code for global configuration and for agent configuration.
Here is a global configuration example:

```yaml
unclassified:
  platformLabelerGlobalConfiguration:
    labelConfig:
      architecture: true
      architectureName: false
      architectureNameVersion: false
      name: true
      nameVersion: false
      osName: true
      version: true
      windowsFeatureUpdate: false
```

Agent configuration uses a platform labeler node property like this:

```yaml
jenkins:
  nodes:
  - permanent:
      launcher:
        inbound:
          webSocket: true
      name: "my-windows-agent"
      nodeProperties:
      - platformLabeler:
          labelConfig:
            architecture: true
            architectureName: false
            architectureNameVersion: false
            name: true
            nameVersion: false
            osName: true
            version: true
            windowsFeatureUpdate: false
      remoteFS: "C:\\Users\\Jenkins\\agent"
      retentionStrategy: "always"
```

## Report an Issue

Please report issues and enhancements through the [GitHub issue tracker](https://github.com/jenkinsci/platformlabeler-plugin/issues).
