### Configuring AR1 for CBF Qualification Testing ###
1. ssh to cmc1.cbf.mkat.karoo.kat.ac.za
2. Edit /etc/cmc.conf

    Uncomment the following lines: 

        dmc_address=localhost:9011
        state=missing-roaches

    Comment the following lines:

        state=missing-roaches,no-sensors

3. Restart CMC
    ~~~
    sudo cmc-stop
    sudo cmc-start
    ~~~

4. Checkout qualification testing configuration templates
    ~~~~
    cd /etc/corr/templates
    sudo git checkout qual_testing
    ~~~~

### Restoring AR1 for normal observation ###
1. ssh to cmc1.cbf.mkat.karoo.kat.ac.za
2. Edit /etc/cmc.conf

    Comment the following lines: 

        dmc_address=localhost:9011
        state=missing-roaches

    Uncomment the following lines:

        state=missing-roaches,no-sensors

3. Restart CMC
    ~~~
    sudo cmc-stop
    sudo cmc-start
    ~~~

4. Checkout master configuration templates
    ~~~
    cd /etc/corr/templates
    sudo git checkout master
    ~~~
5. Deprogram all ROACH2s
    ~~~
    export R2_HOSTS=/home/alec/roach2_hosts
    corr2_deprogram --hosts $R2_HOSTS
    ~~~
6. Restore `caperfpga`, `mkat_fpga` and `corr2` in `/srv` to correct versions.
7. It may be necessary to restart dnsmasq. If the roach used as a dsim fails to get a 10GbE ip address restart dnsmasq:

    Edit the leases file and remove all the 10GbE entries. NB: Leave all the roach2 entries (lines containing `roach02xxxx'):
    ~~~
    sudo service dnsmasq stop
    sudo vim /val/lib/misc/dnsmasq.leases
    sudo service dnsmasq start
    ~~~

### AR1.5 Site Qualification Configuration ###
1. Check out `corr2`, `casperfpga` and `mkat_fpga`

    Check if any local uncommitted changes have been made to each repository. If so stash them otherwise just checkout the correct version. Install `corr2` and `casperfpga`:
    ~~~
    cd /srv/corr2
    git diff
    git stash
    git checkout 422ff8c
    sudo python setup.py install -f
    
    cd /srv/casperfpga
    git checkout a783dcc
    sudo python setup.py install -f

    cd /srv/mkat_fpga
    git checkout AR1.5
    ~~~

2. Restore to observation versions when done. Remember to apply any local changes. These should have been stashed as described above.
    ~~~
    cd /srv/corr2
    git checkout 4eda59e20e02753adbd7a81299dda9454d34698f
    git stash pop
    sudo python setup.py install -f
    
    cd /srv/casperfpga
    git checkout 9cc53757fe2fe2eaa51881d4f5a64b4cb373ad4c
    sudo python setup.py install -f

    cd /srv/mkat_fpga
    git checkout bfcc99e4414f9046cc7fe744fadd77e4e0c00ca4
    ~~~
