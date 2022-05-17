# EasyEffects (Flatpack) do not start at login
- Create `/home/$USER/.config/systemd/user/easyeffects.service` file with:
```
[Unit]
Description=easyeffects autostart config

[Service]
Restart=always
RestartSec=3
ExecStart=/usr/bin/flatpak run com.github.wwmm.easyeffects --gapplication-service
Nice=-10

[Install]
WantedBy=default.target
```
- `systemctl --user daemon-reload`
- `systemctl --user enable easyeffects`
- `systemctl --user start easyeffects`