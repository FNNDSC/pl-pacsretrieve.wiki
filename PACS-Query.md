# PACS Query

## Abstract

This page describes how to directly perform a PACS query using `pl-pacsretrieve`. Note that although the plugin is designed to retrieve data, it can also Query a PACS.

## Preconditions

* A <tt>HOST_IP</tt> environment variable that denotes the IP of the host housing the service. In Linux, you can do:

```bash
export HOST_IP=$(ip route | grep -v docker | awk '{if(NF==11) print $9}')
```

* Make sure that ``pfdcm`` has been started (see [here](https://github.com/FNNDSC/pfdcm/wiki/pfdcm-startup) for more info) and has been setup with a set of PACS hosts.

* Set the internal values specifying the remote PACS host according to [here](https://github.com/FNNDSC/pfdcm/wiki/pfdcm----initial-setup---specifying-internal-vars).

# `pfdcm` initialization

In this example, assume that `pfdcm` has been initialized with

```
pfdcm --forever --httpResponse --startlistener --setPACS '{
    "orthanc" : {
        "server_ip": "%HOST_IP",
        "aet": "CHIPS",
        "aet_listener": "CHIPS",
        "aec": "ORTHANC",
        "server_port": "4242"
    },
    "bch" : {
        "server_ip": "134.174.12.21",
        "aet": "FNNDSC-CHRIS",
        "aet_listener": "FNNDSC-CHRIS",
        "aec": "FNNDSC-CHRIS",
        "server_port": "104"
    }
}'
```
 
# Running an actual PACS Query

Assuming that `pfdcm` is setup and that the `HOST_IP` env var has been set, a query on a given subject entails calling

```
pacsretrieve.py       --pfdcm ${HOST_IP}:5015 \
                      --PatientID 4197037,4413943,4413054     \
                      --PACSservice bch       \
                      --pfurlQuiet            \
                      --serviceCallQuiet      \
                      --seriesSummaryKeys     \
"StudyDate,PatientID,md5_PatientID,PatientAge,PatientSex,ModalitiesInStudy,SeriesDescription,NumberOfSeriesRelatedInstances,SeriesInstanceUID,StudyInstanceUID"  \
                      --seriesSummaryFile seriesSummary.txt \
                      --studySummaryKeys \
"StudyDate,PatientID,md5_PatientID,PatientAge,PatientSex,PerformedStationAETitle,StudyDescription,StudyInstanceUID" \
                      --studySummaryFile studySummary.txt \
                      --resultFile results.json           \
                      --numberOfHitsFile hits.txt         \
                      --action query                      \
                      /tmp/query /tmp/query
```
_--30--_


