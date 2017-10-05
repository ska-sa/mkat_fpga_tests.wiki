### Configuring DSIM for CBF Qualification Testing ###
1. Start NTP client on DSIM

    ssh to dsim and edit /etc/rc.local

    Uncomment the following lines:

        if grep -q server /etc/ntp.conf ; then
            ntpdate -b $(grep server /etc/ntp.conf | cut -f2 -d\  )
        fi
        ntpd -g -c /etc/ntp.conf -l /var/log/ntp.log

    Create /etc/ntp.conf and add:

        disable auth
        broadcastclient
        restrict 192.168.0.0 mask 255.255.0.0 nomodify
        interface ignore all
        interface listen eth0
        server 10.103.0.254 iburst    
    
