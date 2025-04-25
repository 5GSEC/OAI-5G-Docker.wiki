This guide provides instructions to quickly deploy a docker-based 5G SA network based on the [OpenAirInterface (OAI) project](https://gitlab.eurecom.fr/oai/openairinterface5g/), optionally with the [OpenRAN SC RIC](https://wiki.o-ran-sc.org/display/ORAN) in Kubernetes environment.

We will use OAI-5G-Docker (https://github.com/5GSEC/OAI-5G-Docker). This repo contains the necessary Docker Compose files (Blueprints) to help you quickly deploy the 5G network, e.g., locally via RFSIM or over RF using USRPs.


## Step 1 Install dependencies

### Install Docker

Refer to: https://docs.docker.com/engine/install/ubuntu/

You can add your user to the docker group to avoid running docker with sudo:

```
sudo groupadd docker
sudo gpasswd -a $USER docker
```

Log back in to let this take effect.

### Install Docker Compose Standalone:

Refer to: https://docs.docker.com/compose/install/standalone/

You might need to add execution permission to it:

```
sudo chmod +x /usr/local/bin/docker-compose
```


## Step 2 Deploy a Docker-based OAI 5G SA Network

We will use OAI's official docker images to deploy the UE, RAN, and 5G Core.

Clone the `OAI-5G-Docker` repos.

```
git clone https://github.com/5GSEC/OAI-5G-Docker.git
```

Prepare your working folder (assuming you will instantiate an RF simulation network):

```
cd ./OAI-5G-Docker/navy-demo/nr-rfsim
```

The all-in-one Docker Compose file, i.e., blueprint, is located at `OAI-5G-Docker/navy-demo/nr-rfsim/docker-compose.yaml`.


### 2.1 Deploy the 5GC

Currently, it uses version `v2.0.1` of the [OAI's 5G core implementation](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-fed), which is adjustable in `docker-compose.yaml`. To deploy the 5GC, run:

```
./run_5gc.sh
```

This will bring up the OAI CN NFs including `amf`, `upf`, `smf`, `ausf`, `udm`, `udr`, `nrf`, etc.
Wait to verify OAI 5GC deployment (all containers up and in `healthy` status):

```
$ docker ps -a
CONTAINER ID   IMAGE                                     COMMAND                  CREATED              STATUS                        PORTS                                       NAMES
7c287ecf2ee4   oaisoftwarealliance/oai-upf:v2.0.1        "/openair-upf/bin/oa…"   About a minute ago   Up About a minute (healthy)   2152/udp, 8805/udp                          oai-upf
f229f2e8d79f   oaisoftwarealliance/oai-smf:v2.0.1        "/openair-smf/bin/oa…"   About a minute ago   Up About a minute (healthy)   80/tcp, 8080/tcp, 8805/udp                  oai-smf
dc1d32e1726c   oaisoftwarealliance/oai-amf:v2.0.1        "/openair-amf/bin/oa…"   About a minute ago   Up About a minute (healthy)   80/tcp, 8080/tcp, 9090/tcp, 38412/sctp      oai-amf
02dbab83a0a3   oaisoftwarealliance/oai-ausf:v2.0.1       "/openair-ausf/bin/o…"   About a minute ago   Up About a minute (healthy)   80/tcp, 8080/tcp                            oai-ausf
aacd16cc7267   oaisoftwarealliance/oai-udm:v2.0.1        "/openair-udm/bin/oa…"   About a minute ago   Up About a minute (healthy)   80/tcp, 8080/tcp                            oai-udm
f52be529f0a1   oaisoftwarealliance/oai-udr:v2.0.1        "/openair-udr/bin/oa…"   About a minute ago   Up About a minute (healthy)   80/tcp, 8080/tcp                            oai-udr
6ac226172b0e   mysql:8.0                                 "docker-entrypoint.s…"   About a minute ago   Up About a minute (healthy)   3306/tcp, 33060/tcp                         mysql
1adac6272647   oaisoftwarealliance/oai-nrf:v2.0.1        "/openair-nrf/bin/oa…"   About a minute ago   Up About a minute (healthy)   80/tcp, 8080/tcp, 9090/tcp                  oai-nrf
5434f544b100   oaisoftwarealliance/trf-gen-cn5g:latest   "/bin/bash -c ' ip r…"   About a minute ago   Up About a minute (healthy)                                               oai-ext-dn
```


To undeploy the 5GC, run:

```
./kill_cn.sh
```

### 2.2 Deploy the RAN

OAI provides the option to run the gNB as O-RAN compliant CU and DU nodes with 7.2x split. To deploy the RAN in this split modem run:

```
./run_gnb_f1.sh
```

Verify the RAN containers are up and running:

```
CONTAINER ID   IMAGE                                     COMMAND                  CREATED          STATUS                    PORTS                                       NAMES
799817068c39   oaisoftwarealliance/oai-gnb:v2.1.0        "/opt/oai-gnb/bin/en…"   17 seconds ago   Up 16 seconds (healthy)                                               rfsim5g-oai-du
29684473a58a   oaisoftwarealliance/oai-gnb:v2.1.0        "/opt/oai-gnb/bin/en…"   17 seconds ago   Up 17 seconds (healthy)                                               rfsim5g-oai-cu
```

In the DU log, you should see indications of waiting for incoming RF signals:

```
$ docker logs rfsim5g-oai-du
...
...
4201539.394455 [HW] W No connected device, generating void samples...
4201541.979893 [NR_MAC] I Frame.Slot 128.0

4201544.569882 [NR_MAC] I Frame.Slot 256.0

4201547.160707 [NR_MAC] I Frame.Slot 384.0

4201549.751738 [NR_MAC] I Frame.Slot 512.0
```

To undeploy the RAN, run:

```
./kill_ran.sh
```

### 2.3 Deploy UEs

This deployment script will instantiate two RF simulated UEs attached to the RAN:

```
./run_nrue.sh
```

Verify the containers are up and running:

```
CONTAINER ID   IMAGE                                     COMMAND                  CREATED          STATUS                    PORTS                                       NAMES
7cab5b24d54c   oaisoftwarealliance/oai-nr-ue:v2.1.0      "/opt/oai-nr-ue/bin/…"   11 seconds ago   Up 10 seconds (healthy)                                               rfsim5g-oai-nr-ue-1
8ad841b501d4   oaisoftwarealliance/oai-nr-ue:v2.1.0      "/opt/oai-nr-ue/bin/…"   16 seconds ago   Up 15 seconds (healthy)                                               rfsim5g-oai-nr-ue-0
```

You could log in to the UE containers through `docker exec -it rfsim5g-oai-nr-ue-0 bash` to verify the connectivity. Once you are logged in to the UE container, execute:

```
root@8ad841b501d4:/opt/oai-nr-ue# ping -I oaitun_ue1 -c 10 www.lemonde.fr
PING lemonde.map.fastly.net (146.75.78.217) from 12.1.1.130 oaitun_ue1: 56(84) bytes of data.
64 bytes from 146.75.78.217 (146.75.78.217): icmp_seq=1 ttl=46 time=33.2 ms
64 bytes from 146.75.78.217 (146.75.78.217): icmp_seq=2 ttl=46 time=34.1 ms
64 bytes from 146.75.78.217 (146.75.78.217): icmp_seq=3 ttl=46 time=32.8 ms
64 bytes from 146.75.78.217 (146.75.78.217): icmp_seq=4 ttl=46 time=17.9 ms
64 bytes from 146.75.78.217 (146.75.78.217): icmp_seq=5 ttl=46 time=33.1 ms
```

In the AMF log, you should see the RAN and UE connected:

```
$ docker logs oai-amf 
...
...
[2025-04-25 18:24:30.702] [amf_app] [info] |--------------------------------------------------------------------------------------------------------------------|
[2025-04-25 18:24:30.702] [amf_app] [info] |------------------------------------------------------gNBs' information---------------------------------------------|
[2025-04-25 18:24:30.702] [amf_app] [info] |    Index    |      Status      |       Global ID       |       gNB Name       |                 PLMN               |
[2025-04-25 18:24:30.702] [amf_app] [info] |      1      |    Connected     |        0xe000        |       gNB-CU-OAI           |               208, 99              |
[2025-04-25 18:24:30.702] [amf_app] [info] |--------------------------------------------------------------------------------------------------------------------|
[2025-04-25 18:24:30.702] [amf_app] [info]
[2025-04-25 18:24:30.702] [amf_app] [info] |--------------------------------------------------------------------------------------------------------------------|
[2025-04-25 18:24:30.702] [amf_app] [info] |----------------------------------------------------UEs' information------------------------------------------------|
[2025-04-25 18:24:30.702] [amf_app] [info] | Index |      5GMM state      |      IMSI        |     GUTI      | RAN UE NGAP ID | AMF UE ID |  PLMN   |  Cell ID  |
[2025-04-25 18:24:30.702] [amf_app] [info] |      1|       5GMM-REGISTERED|     2089900007487|               |               1|          1| 208, 99 |0x   e00000|
[2025-04-25 18:24:30.702] [amf_app] [info] |      2|       5GMM-REGISTERED|     2089900007488|               |               2|          2| 208, 99 |0x   e00000|
[2025-04-25 18:24:30.702] [amf_app] [info] |--------------------------------------------------------------------------------------------------------------------|
```

The `docker-compose.yaml` also contains the profiles for the additional 3 UEs, i.e., `oai-nr-ue-3` through `oai-nr-ue-5`.


To undeploy the UE containers:

```
./kill_ue.sh
```

## Step 3 Deploy the O-RAN SC RIC

Please following the instructions in this guide: https://github.com/5GSEC/5G-Spector/wiki/O%E2%80%90RAN-SC-RIC-Deployment-Guide 

