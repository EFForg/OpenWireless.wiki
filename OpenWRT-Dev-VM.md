To get the OpenWRT VM set up and working from your computer, make sure you first have [VirtualBox](https://www.virtualbox.org/) installed.

Once you have VirtualBox, download the OpenWRT appliance:

https://www.dropbox.com/s/tsb3kchw4nvdzek/openwrt-12.09-tweff.ova (contact [@lmcgrath](https://github.com/lmcgrath) for access)

To open, simply double-click the appliance and it should appear in VirtualBox.

### SSH Access

The VM uses port forwarding for SSH. Use port 2200 to SSH into the VM.

| username | password | SSH                        |
|----------|----------|----------------------------|
| root     | asdf1234 | ssh -p 2200 root@localhost |