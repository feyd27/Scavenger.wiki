# Scavenger - PoCC's Reference Burst Miner User Guide 
![Scavenger logo](https://i.imgur.com/MKlY9Oy.png)
***
Contents:

1. Introduction
2. Requirements
3. Prerequisites 
4. Installation
5. Configuration
6. Mining
7. Console
8. Logging
9. Advanced
***
## 1. Introduction
The Scavenger is the reference [Burstcoin](https://www.burst-coin.org/) (or Burst) cross-platform mining software, endorsed by the [PoC Consortium](https://www.burst-coin.org/contributors) (herein after referred to as "PoCC"), created to further improve and optimize Burst mining.

Distinctive features of the Scavenger are:

* Direct IO usage which bypasses the OS caching layer
* Support for AVX2, AVX and SSE
* "HDD wake up" feature which prevents HDDs from entering "Sleep" mode


This document accommodates Scavenger version 1.0, which is released under the [GNU General Public License v3.0](https://github.com/PoC-Consortium/scavenger/blob/master/LICENSE).


## 2. Requirements

Scavenger can run and has been tested on 64-bit operating systems: Windows, Linux, Unix, MacOS.


## 3. Prerequisites

In order to mine Burst, users have to have an active Burst account and stored plot files. Additionally, the reward recipient has to be set prior to start of Burst mining, regardless of whether the user will mine in a pool or solo mine. As it is outside the scope of this document to provide further details on necessary steps that precede mining, users are advised to familiarize themselves with the concept of Burst mining and preparation steps through the [mining section of the Burst Wiki](https://burstwiki.org/wiki/Main_Page).


## 4. Installation

Scavenger is available for download at the [dedicated Scavenger page of the PoC-Consortium GitHub repository](https://github.com/PoC-Consortium/scavenger/releases). The page offers two compiled versions of the application:

* scavenger-1.0.0-x86_64-pc-windows-msvc.zip - for Windows systems
* scavenger-1.0.0-x86_64-unknown-linux-musl.tar.gz - for Linux systems

The application source code is also available for download and can be used after it has been compiled, which is described in chapter 9 of this user guide.

After downloading the desired version of the Scavenger, users should unzip the archive. The resulting folder will contain the executable file and the configuration file ("config.yaml"), together with the "test_data" folder. 

Users should note that the executable file and the configuration have to be stored in the same folder for the Scavenger to work.

After the archive has been unzipped, the installation is complete.


## 5. Configuration

Before starting to mine Burst, the configuration file has to be edited.
The Scavenger configuration file is given in YAML format, which can be edited with any text processor (such as Notepad or Notepad++). 
The contents of the config.yaml file before configuration:
### Passphrase

`secret_phrase: 'glad suffer red during single glow shut slam hill death lust although'`

The passphrase is mandatory for solo miners, as it is used for forging blocks. In case the user is planning to mine in a pool, the passphrase should not be provided into the configuration file and the line above can be either deleted from the file or set to be a comment by placing a hash sign (#)at the beginning of the line. 

`account_id: 10282355196851764065`

`plot_dirs:`
  `- 'test_data'`
`#  - 'C:\first\windows\plot\dir'`
`#  - 'C:\second\windows\plot\dir'`
`#  - '/first/linux/plot/dir'`
`#  - '/second/linux/plot/dir'`
`# url: 'http://wallet.dev.burst-test.net:6876'`
`url: 'http://pool.dev.burst-test.net:8124'`
`worker_thread_count: 1`
`reader_thread_count: 1`
`nonces_per_cache: 65536               # default 65536`
`target_deadline: 10885484741537822773 # default u64::MAX`
`use_direct_io: true                   # default true`
`get_mining_info_interval: 3000        # default 3000ms`
`timeout: 5000                         # default 5000ms`
`wakeup_after: 240                     # default 240s`
`console_log_level: 'Info'             # default Info, Options (Off, Error, Warn, Info, Debug, Trace)`
`logfile_log_level: 'Warn'             # default Warn, Options (Off, Error, Warn, Info, Debug, Trace)`
`logfile_max_count: 10                 # maximum number of log files to keep`
`logfile_max_size : 20                 # maximum size per logfile in MiB`

`# Low noise log patterns`
`console_log_pattern: '{({d(%H:%M:%S)} [{l}]):16.16} {m}{n}'`
`logfile_log_pattern: '{({d(%Y-%m-%d %H:%M:%S)} [{l}]):26.26} {m}{n}'`

`# More detailed log patterns`
`#console_log_pattern: '{d(%H:%M:%S.%3f%z)} [{h({l}):<5}] [{T}] [{t}] - {M}:{m}{n}'`
`#logfile_log_pattern: '{d(%Y-%m-%dT%H:%M:%S.%3f%z)} [{h({l}):<5}] [{T}]-[{t}] [{f}:{L}] - {M}:{m}{n}'`
