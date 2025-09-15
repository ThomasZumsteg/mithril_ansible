Ansible playbook to configure log rotation.

# Setup 

[Install ansible](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html)

Create `ssh_keys/sre-logrotate-0.pem`, and validate inventory.

# Commands

## Run the playbook

Apply changes to hosts

```bash
ansible-playbook -i inventory.yml logrotate.yml
```

## Validate new configuration

No changes applied

```bash
ansible-playbook logrotate.yml --check  --diff -i inventory.yml
```

## Validate inventory

Check connectivity to all hosts in inventory

```bash
ansible all -m ping -i inventory.yml
```

## Add additional log rotation configuration

Add additional settings to `logrotate_configs` in `inventory.yml`. Value must be a valid logrotate configuration.

```yaml
logrotate_configs:
    myapp: |
        /var/log/myapp/*.log {
            daily
            rotate 7
            compress
            missingok
            notifempty
        }
```

# Design

Log rotation configuration is placed in `/etc/logrotate.d/` directory. Content of the configuration file is set via the `logrotate_configs` key/value variable. Configuration filename is `/etc/logrotate.d/$key` and content is the value.

The design assumes `include /etc/logrotate.d` is in `/etc/logrotate.conf`, and `/etc/logrorate.d/` exists. The `logrotate` package handles this on Ubuntu, other distro may differ. This role does not handle removal of old logrotate configuration files.

Log rotate configuration is validated by running `logrotate --debug /etc/logrotate.d/$file` on change.

Log directory in the form `/var/log/$key/` is created if it does not exist, with `root:root` ownership and `0755` permissions.

```yaml
logrotate_configs:
    myapp: |
        /var/log/myapp/*.log {
            daily
            rotate 7
            compress
            missingok
            notifempty
        }
```

Sample configuration file:

```bash
$ cat /etc/logrotate.d/myapp
/var/log/myapp/*.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
}
```

```bash
$ ls -l /var/log/ | grep myapp
drwxr-xr-x  2 root      root              12288 Sep  5 21:55 myapp
```

# References

[https://linux.die.net/man/8/logrotate](https://linux.die.net/man/8/logrotate)
