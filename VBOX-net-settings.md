# VBox settings 

## networks settings info
[Vbox article](https://www.nakivo.com/blog/virtualbox-network-setting-guide/)

- the network mode "not attached" is similar to an ethernet cord being unplugged from an adapter. the mode is useful to run tets.
- bridged adapter connects the vm's network adapter to the physical machine. it also allows you to change adapters for multiple endpoints on tge network
- promiscuous mode lets network adapters pass traffic along. this mode has three options
- deny: traffic not meant fr the VM is hidden from the VM.
- allow VMs: all traffic is hidden from the VM unless it's from another VM.
- allow all: VM can see all traffic.
- port forwarding intercepts and redirects traffic meant for one IP address or port and send it to a different port or IP address.

## things I wnat to know more about
- if youre not on bridged can your physical location be tracked by a VM? assuming that your physical location could be tracked while on bridged or even tracked at all.