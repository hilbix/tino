# HowTo HomeAssistant

## Enable `ssh` (DropBear)

I use the serial console of the VM to be able to use Copy+Paste.

- For this you need `VirtIO Serial 0` in the VM's config.
- This works via commandline or `virt-manager`, too.
- The corresponding ProxMox command is `qm terminal $VMID` (or use `xterm.js`).

```
# virsh console homeassistant
Connected to domain 'homeassistant'
Escape character is ^] (Ctrl + ])

homeassistant login: root
Welcome to Home Assistant OS.

Use `ha` to access the Home Assistant CLI.
# echo 'YOUR SSH PUBLIC KEY' >> .ssh/authorized_keys
# reboot
# 
```

- You can watch the `GRUB` boot process until SystemD takes over
- Exit with `Ctrl + ]`

After reboot you can SSH to port 22222 and as user `root`.
Note that password authentication is disabled as it ought to be.
So you must use public key authentication.


## Disable Marketplace

See also: <https://github.com/hilbix/tino/blob/master/ai/homeassistant-1.md>

Here is my way how to disable Marketplace in HA:

```bash
# virsh console homeassistant
Connected to domain 'homeassistant'
Escape character is ^] (Ctrl + ])

homeassistant login: root
Welcome to Home Assistant OS.

Use `ha` to access the Home Assistant CLI.
# docker exec -it homeassistant /usr/bin/vi .storage/core.config_entries
```

- `/marketplace` to search for `"domain":"marketplace"`
- `/source` to go right until `"source":"system"`
- replace `system` with `onboarding` (or `user`), save and leave vi (ESC ESC `:wq`)

```
# ha core restart
⣾ Processing...
Processing... Done.

Command completed successfully.
# exit

Welcome to Home Assistant
homeassistant login:
```

- Exit with `Ctrl + ]`

Now open HA website.

- Change path to `/config/integrations/integration/marketplace`.
- Here you can disable it like any other component.
- Problem solved.
