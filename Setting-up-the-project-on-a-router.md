1. Install OpenWRT on your router
http://wiki.openwrt.org/toh/start

2. Login to router & set password  
    telnet 192.168.1.1
Username is root and there's no password  
Set a password with `passwd` to enable SSH

3. Install the JSON-RPC libraries  
    ```
    opkg update  
    opkg install luci-mod-rpc  
    opkg install luci-lib-lucid-rpc  
    reboot
    ```

4. Checkout this repository to your local machine and scp it to the router
From the app/ directory:
    ./sendAppToOpenWrtVM

5. Point your browser to the setup site and enjoy!
http://192.168.1.1/login.html