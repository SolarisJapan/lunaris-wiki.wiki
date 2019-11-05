## Systemd Services

Systemd is a program that controls what runs at startup in a Linux system. It can also monitor the processes started in a systemd service and allow for easy logging, controls such as restart / stop, and can restart the process if it crashes.

## Creating a service

### Service Permissions

There are two main types of services in the scope of permissions: system and user. If the server is setup to have multiple users involved in deployment or maintenance of the app with differing levels of permissions then it may be beneficial to split services into the appropriate category. Often guides will suggest creating a `deploy` user without super user access and this would be a good use case for a user service.

Store system services at
```
/etc/systemd/system
```
Store user services at:
```
/etc/systemd/user
```

