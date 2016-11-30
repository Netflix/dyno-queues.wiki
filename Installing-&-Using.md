## Pre-requisites
dyno-queues are built on top of Dynomite so a cluster needs to be installed / provisioned.
In a distributed environment, we rely on the DC_QUORUM_SAFE consistency offered by dynomite to ensure the writes are done with full DC quorum.
