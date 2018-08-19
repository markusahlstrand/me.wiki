##Setup ddns

Check out freedns.afraid.org and..
- Create a subdomain and don't check the wildcard options, as it doesn't seem to work.
- Go to dynamic dns and enable it for the domain
- Click the "Direct URL" and copy it to the URL / Token field in the open tomato config

##Setup OpenVPN

Download the openVpn configurator: https://github.com/thesparklabs/openvpn-configuration-generator
Unpack and run the `openvpn-generate` tool.

Copy the config files to the open tomato config.

Check this post for more detailed info: https://lassesunix.wordpress.com/2014/10/25/setting-up-openvpn-on-a-tomato-router-with-tunnelblick-as-client/
The content of the dh.crt file goes into the `Diffie Hellman parameters`textbox