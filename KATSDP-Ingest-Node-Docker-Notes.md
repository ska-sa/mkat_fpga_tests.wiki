### Useful Docker Commands ###
To view docker processes: `docker ps`. Add `-a` to view stopped processes. This is useful to see what the error was if the docker container won't start.
 
To view and follow the log of a process: `docker logs -f <container_id>`

To inspect the process and see more detail: `docker inspect <container_id>` 
 
The bf_ingest process has a katcp port on 2050. Before capture you must issue a `capture-init` to the process. When you have finished streaming data and want to close the file issue `capture-done`.
 
If a multicast cbf-spead address is specified it will automatically subscribe to the group after doing issuing a `capture-init`. You can manually subscribe to a multicast group using smcroute (e.g.: smcroute -j eth4 239.9.3.30)

### KATSDP Ingest Node Docker Installation ###

To minimize dropped packets a ramdisk should be created and mounted at /ramdisk on the host. Also apply network optimisations as described in another page in the Wiki.

1. Login to the sdp docker registry:
~~~
docker login sdp-docker-registry.kat.ac.za:5000
username: kat
password: kat
~~~

2. Add certificate:
~~~
download and rename to ca.cert: https://github.com/ska-sa/katsdpinfrastructure/blob/master/certs/ca.pem
copy ca.cert to /etc/docker/certs.d/sdp-docker-registry.kat.ac.za:5000
~~~
3. Docker config:
~~~
add to /etc/default/docker
DOCKER_OPTS="--dns 192.168.1.21 --insecure-registry sdp-docker-registry.kat.ac.za:5000"
~~~

4. Patch and Run KATSDPIngest

The KAT SDP ingest node has been updated to read values from sensors that are presented by CAM. For testing the CAM infrastructure is not available. KATSDPingest must be locally modified to pass values via command line. Pull katsdpingest from github, switch to cbf_testing_new branch and install. The spead2 submodule must be initialised and updated.

~~~
git clone https://github.com/ska-sa/katsdpingest
git checkout cbf_testing_new
git submodule init
git submodule update
docker build --pull -t sdp-docker-registry.kat.ac.za:5000/katsdpingest:cbf_testing .
~~~

Note if the master branch is updated the build may not succeed as new dependencies are added. There are three options: copy a working docker container and deploy it, merge the current working branch to master or create a new branch from master and modify it.

Pack and copy the docker container. Use the working tag:
~~~
docker save -o <save image path> sdp-docker-registry.kat.ac.za:5000/katsdpingest:cbf_testing
scp to target server
docker load -i <path to image tar file>
~~~

Create a new branch and modify:
~~~
git checkout -b new_branch_name
~~~

In scripts/bf_ingest.py:

Remove:
~~~
parser.add_argument('--cbf-channels', type=int, help='unused, kept for backwards compatibility')
if args.cbf_channels is not None:
    logging.warn('Option --cbf-channels is unused and will be removed in future')
~~~

Add:
~~~
parser.add_argument('--channels', type=int, help='CBF total channels in spectrum')
parser.add_argument('--ticks-between-spectra', dest='ticks_between_spectra', type=long, help='CBF Ticks between spectra')
parser.add_argument('--channels-per-heap', dest='channels_per_heap', type=int, help='CBF Channels per heap')
parser.add_argument('--spectra-per-heap', dest='spectra_per_heap', type=int, help='CBF Spectra per heap')
~~~
 
In katsdpingest/bf_ingest_server.py:

Add below `config.spead_metadata = args.spead_metadata`
~~~
config.ticks_between_spectra = args.ticks_between_spectra
config.channels = args.channels
config.channels_per_heap = args.channels_per_heap
config.spectra_per_heap = args.spectra_per_heap
~~~ 

Build:
~~~
git submodule init
git submodule update
docker build --pull -t sdp-docker-registry.kat.ac.za:5000/katsdpingest:new_branch_name .
~~~
 
4. Start KATSDPIngest Node:
Specify the amount of partitions (heaps) to capture using + notation in the `cbf-spead` parameter e.g. `239.9.4.0+15` to capture 16 partitions.
~~~
docker run -d --net=host -v /ramdisk:/ramdisk sdp-docker-registry.kat.ac.za:5000/katsdpingest:cbf_testing bf_ingest.py --channels=4096 --ticks-between-spectra=8192 --channels-per-heap=256 --spectra-per-heap=256 --file-base=/ramdisk --cbf-spead=239.9.4.1+1:7148 --log-level=DEBUG
~~~

5. AR 1.3 and Earlier katsdpingest Instructions:

~~~
docker pull sdp-docker-registry.kat.ac.za:5000/katsdpingest:latest
~~~

Deprecated starting of the bf_ingest process (note a ramdisk should be used for large captures). This was used for AR1.3 testing. Now each partition is transmitted using separate multicast IPs.
~~~
docker run -d --net=host -v /ramdisk:/ramdisk sdp-docker-registry:5000/katsdpingest:bf-ingest bf_ingest.py
--cbf-channels=512 --file-base=/ramdisk --cbf-spead 10.100.1.1:8889
~~~
 
### Give User Permission to run Docker Containers ### 

Edit sudoers and group (add user to docker group) and restart docker:
~~~
Add to /etc/sudoers:
%staff ALL=NOPASSWD: /etc/init.d/cmc,/etc/docker,/usr/bin/X11/docker,/usr/bin/docker,/usr/local/bin/pip,/usr/local/sbin/cmc-start,/usr/local/sbin/cmc-stop,/usr/bin/python,/bin/chown
Add to /etc/group:
docker:x:999:username
~~~


