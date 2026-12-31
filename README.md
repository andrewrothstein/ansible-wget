andrewrothstein.wget
=========
![Build Status](https://github.com/andrewrothstein/ansible-wget/actions/workflows/build.yml/badge.svg)


Installs wget via the OS package manager.

Installation
------------

From git, without contacting Ansible Galaxy. Add this to your `requirements.yml` and run `ansible-galaxy role install -r requirements.yml`:

```yml
- name: andrewrothstein.wget
  src: https://github.com/andrewrothstein/ansible-wget.git
  scm: git
  version: <commit sha>
```

Use the commit of the [release](https://github.com/andrewrothstein/ansible-wget/tags) you want. A tag name also works, but a tag can be moved and a commit cannot.

From Ansible Galaxy:

```sh
ansible-galaxy role install andrewrothstein.wget
```

Requirements
------------

See [meta/main.yml](meta/main.yml)

Role Variables
--------------

See [defaults/main.yml](defaults/main.yml)

Dependencies
------------

See [meta/main.yml](meta/main.yml)

Example Playbook
----------------

```yml
- hosts: servers
  roles:
    - andrewrothstein.wget
```

License
-------

MIT

Author Information
------------------

Andrew Rothstein <andrew.rothstein@gmail.com>
