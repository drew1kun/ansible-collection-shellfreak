# Ansible role: mpd

[![MIT licensed][mit-badge]][mit-link]
[![Galaxy Collection][collection-badge]][galaxy-link]

Description
----

Cross-platform ansible role for installation and configuration of MPD, MPC and NCMPCPP on MacOS and Linux Systems.

The default entry point runs both stages. To insert storage preparation
between them, use `ansible.builtin.import_role` with `tasks_from: install`
followed by `tasks_from: configure`. The install stage only installs packages.
The configure stage validates the profile before managing files or services.

Requirements
----

NOTE: Role requires Fact Gathering by ansible!

One of the following OS (or deriviatives):

 - Debian | Ubuntu
 - MacOS (with [Homebrew][homebrew])

For MacOS:
if Homebrew is not installed on the managed host, install [geerlingguy.mac][geerlingguy-mac] collection via galaxy:

```bash
ansible-galaxy collection install geerlingguy.mac
```

 And include homebrew role in the playbook:

```yaml
roles:
  - geerlingguy.mac.homebrew
```

Role Variables
----

```bash
ansible-playbook ./playbook.yml
```

OS-Agnostic:

| Variables | Description | Default|
|-----------|-------------|--------|
| `mpd_autostart` | Start mpd automatically | `yes` |
| `mpd_users[]` | List of ncmpcpp users | `[drew, root]` |
| `mpd_port` | Port mpd will run on | `6600` |
| `mpd_bind_to_address` | IP address on which mpd will listen | <ul><li>Darwin: `~/.mpd/socket` </li><li>Linux: `/var/lib/mpd/socket`</li> see [`defaults/main.yml`](defaults/main.yml)</li></ul> |
| `mpd_config_base` | MPD Configuration, except the audio_outputs | <ul>see [`defaults/main.yml`](defaults/main.yml)</ul> |

OS-Specific (Mac and Linux):


| Variables | Description | Default|
|-----------|-------------|--------|
| `mpd_config_outputs_linux[]` | list of audio_outputs for Linux | <ul> `ALSA` see [`defaults/main.yml`](defaults/main.yml)</ul> |
| `mpd_config_outputs_macos[]` | list of audio_outputs for MacOS | <ul> `OSX (CoreAudio)` see [`defaults/main.yml`](defaults/main.yml)</ul> |
| `mpd_config_outputs_common[]` | list of OS-agnostic audio_outputs | <ul> `FIFO, HTTP` see [`defaults/main.yml`](defaults/main.yml)</ul> |


Dependencies
----

None

Example Playbook
----
Install collection:

```bash
ansible-galaxy collection install drew1kun.shellfreak
```

Play:

```yaml
- hosts: dev_clients_macos
  gather_facts: yes
  collections:
    - geerlingguy.mac
    - drew1kun.shellfreak
  roles:
    - homebrew
    - name: mpd
      vars:
        mpd_config_outputs_common:
          - name: 'FIFO_Visualizer'
            type: 'fifo'
            path: '/tmp/mpd.fifo'
            format: '44100:16:2'
            mixer_type: software
          - name: 'HTTP_Radio'
            type: 'httpd'
            port: '8080'
            encoder: 'lame'
            always_on: 'yes'
            replay_gain_handler: 'software'
            replaygain: 'track'
            replaygain_preamp: '0'
            volume_normalization: 'yes'
            tags: 'yes'
            bitrate: '64'
            format: '22050:16:1'
```

License
----

[MIT][mit-link]

Author Information
----

drew1kun | [e-mail](mailto:10493450+drew1kun@users.noreply.github.com)

[collection-badge]:https://img.shields.io/badge/collection-drew1kun.shellfreak-green.svg

[galaxy-link]:https://galaxy.ansible.com/drew1kun/shellfreak/

[mit-badge]:https://img.shields.io/badge/license-MIT-blue.svg

[mit-link]:https://raw.githubusercontent.com/drew1kun/ansible-collection-shellfreak/main/LICENSE

[homebrew]:http://brew.sh/

[geerlingguy-mac]:https://github.com/geerlingguy/ansible-collection-mac
