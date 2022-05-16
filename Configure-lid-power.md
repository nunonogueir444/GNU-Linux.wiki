- Edit `/etc/systemd/logind.conf`
- Remove the `#` from `#HandleLidSwitch=suspend` and edit `suspend` by `ignore`

Other options:
```
HandleLidSwitch=poweroff to shutdown computer when lid is closed
HandleLidSwitch=hibernate to hibernate computer when lid is closed
HandleLidSwitch=suspend to suspend computer when lid is closed
HandleLidSwitch=ignore to do nothing to do nothing
```
- Restart service: `sudo systemctl restart systemd-logind`