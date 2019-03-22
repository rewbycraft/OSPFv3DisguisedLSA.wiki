# Testing Environment

The scripts in scripts/ can create a testing environment mimicing an OSPFv3 network.
The dependencies are bash, iproute2 and bird2.

## Setup
```
sudo ./scripts/setupEnvironment.sh
```

## Running a client
```
sudo ./scripts/client.sh
```

## Running commands in a virtual router
```
sudo ./scripts/nsexec.sh <router> <command>
```

## Running birdc commands / interacting with the OSPFd
```
sudo ./scripts/birdc.sh <router> [command]
```

## Teardown
```
sudo ./scripts/teardownEnvironment.sh
```