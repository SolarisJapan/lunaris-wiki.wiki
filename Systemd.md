## Systemd Services

Systemd is a program that controls what runs at startup in a Linux system. It can also monitor the processes started in a systemd service and allow for easy logging, controls such as restart / stop, and can restart the process if it crashes.

## Creating a service

### Service Unit Files

The scripts for systemd services are written into unit files. [Here](https://github.com/mperham/sidekiq/blob/master/examples/systemd/sidekiq.service) is an example unit file for starting Sidekiq via service. Note that when using RVM the ExecStart command may need to be run using RVM's wrappers (exact directory may depend on RVM version and use of user gemsets).

```
# May need to use this:
ExecStart=/usr/local/rvm/wrappers/ruby-2.6.1@global/bundle exec sidekiq -e production
# Rather than the suggested:
# ExecStart=/usr/local/bin/bundle exec sidekiq -e production
```

### Service Permissions

There are two main types of services in the scope of permissions: system and user. If the server is set up to have multiple users involved in deployment or maintenance of the app with differing levels of permissions then it may be beneficial to split services into the appropriate category. Often guides will suggest creating a `deploy` user without super user access and this would be a good use case for a user service.

If using user services be sure to run the following command and relog into the given user if applicable.
```
loginctl enable-linger $USER
```

Store unit files here:
```
# System services
/etc/systemd/system
# User services
/etc/systemd/user
```

### Troubleshooting

If using user services and experiencing this issue
```
user@server:~# systemctl --user status
Failed to connect to bus: No such file or directory
```
Try running this command again and then relogging into the user.
```
loginctl enable-linger $USER
```

If there seem to be issues with permissions then it could be a good idea to use `chown` on the specific user unit file to granting ownership to the appropriate user.