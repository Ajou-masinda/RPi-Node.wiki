**Reference by https://www.maketecheasier.com/set-up-raspberry-pi-as-wireless-access-point/**

# Raspberry Pi to AP

### Install Package
sudo apt-get install hostapd bridge-utils isc-dhcp-server

# NIC setting
    sudo vi /etc/network/interfaces

    Add following options
    -----------------
    allow-hotplug wlan0
    iface wlan0 inet static
            address 192.168.92.1
            netmask 255.255.255.0
    -----------------
    Add following option to bottom of the file
    pre-up iptables-restore < /etc/iptables.ipv4.nat

# hostap setting
    sudo vi /etc/hostapd/hostapd.conf (make file)
    
    Add following options
    -----------------
    interface=wlan0
    driver=nl80211
    channel=6
    wpa=2
    hw_mode=g
    ssid=RPiAP
    wpa_passphrase=11111111
-
    sudo vi /etc/default/hostapd
    -----------------
    DAEMON_CONF=”/etc/hostapd/hostapd.conf”

#DHCP server setting

    sudo vi /etc/dhcp/dhcpd.conf

    #option domain-name "example.org";#option domain-name-servers ns1.example.org, ns2.example.org;
    # If this DHCP server is the official DHCP server for the local# network, the authoritative directive should be uncommented.
    authoritative;

    To bottom

    subnet 192.168.92.0 netmask 255.255.255.0 {
    range 192.168.92.10 192.168.92.50;
    option broadcast-address 192.168.92.255;
    option routers 192.168.92.1;
    default-lease-time 600;
    max-lease-time 7200;
    option domain-name "local";
    option domain-name-servers 8.8.8.8, 8.8.4.4;
    } --> Modify appropriatly

    sudo vi /etc/default/isc-dhcp-server
    sudo service isc-dhcp-server restart

# Routing

   sudo vi /etc/sysctl.conf

    # Uncomment the next line to enable packet forwarding for IPv4
    net.ipv4.ip_forward=1
-
    sudo sh -c "echo 1 > /proc/sys/net/ipv4/ip_forward"

Now turn the Pi into a router with the follow commands:

    sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
    sudo iptables -A FORWARD -i eth0 -o wlan0 -m state --state RELATED,ESTABLISHED -j ACCEPT
    sudo iptables -A FORWARD -i wlan0 -o eth0 -j ACCEPT
    sudo sh -c "iptables-save > /etc/iptables.ipv4.nat"