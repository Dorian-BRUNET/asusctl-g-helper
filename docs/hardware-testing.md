# Hardware validation on Fedora/Nobara

Run these checks on a supported ASUS laptop. GitHub Actions cannot validate EC, firmware, sensor or D-Bus hardware behavior.

## Prepare the system

```sh
uname -r
cat /etc/os-release
sudo systemctl enable --now asusd.service asus-shutdown.service
systemctl --no-pager --full status asusd.service asus-shutdown.service
journalctl -u asusd.service -b --no-pager
```

Build and start the control center:

```sh
cargo check -p rog-control-center --locked
cargo run -p rog-control-center
```

## Manual checklist

- Confirm that the Overview page opens and that available CPU, GPU, battery and fan values refresh.
- Record the current performance profile before changing it; select another profile and verify that the setting is applied. Restore the original profile afterward.
- If battery charge control is available, record the current limit before testing and restore it afterward.
- Test one fan-curve or RGB change only if you are familiar with the device, then restore the original value.
- GPU mode changes may require a reboot and can affect display output. Do not test them on an unfamiliar device or a production system.
- Check `journalctl -u asusd.service -b --no-pager` for errors after each test.

Keep AC power connected and make sure you have a recovery method before changing fan, power or GPU settings.

Record the laptop model, kernel version, Fedora/Nobara version and the result of each check when reporting issues.
