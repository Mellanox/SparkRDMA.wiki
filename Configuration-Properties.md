#### SparkRDMA has several runtime properties that can be set within spark.conf or added to the command line of the run:

#### General Properties
| Property Name                          | Default  | Description |
| :-------------                         | :-----:  | :---------- |
|spark.shuffle.rdma.driverPort           | (random) | Port the RDMA driver instance will listen on.
|spark.shuffle.rdma.executorPort         | (random) | Port the RDMA executor instances will listen on.
|spark.shuffle.rdma.portMaxRetries       | 16       | Maximum number of attempts to bind to an RDMA port before failing.  Each retry will increment the previously attempted port number by 1.  This value applies to both the RDMA driverPort and RDMA executorPort.
|spark.shuffle.rdma.cpuList              | All CPUs | The list of CPUs that should be used by the RDMA services for thread creation and event processing.  It is recommended to only use the CPU cores associated with the NUMA node that the Mellanox NIC is attached to.  The parameter should be specified as a comma separated list, but can also take a hyphenated range. Invalid syntax will result in reverting to the default value.  Examples: 1,3,5 or 1-5, or 1-4,10-12

#### RDMA Queue Pair (QP) Properties
| Property Name                          | Default  | Description |
| :-------------                         | :-----:  | :---------- |
|spark.shuffle.rdma.recvQueueDepth       | 2048     | The maximum number of outstanding receive work requests that can be posted to the QP.
|spark.shuffle.rdma.sendQueueDepth       | 4096     | The maximum number of outstanding send work requests that can be posted to the QP.
|spark.shuffle.rdma.recvWrSize           | 4k       | The size (in bytes) of the buffers used to receive data from a SEND operation.

#### RDMA Timeout Properties
| Property Name                          | Default  | Description |
| :-------------                         | :-----:  | :---------- |
|spark.shuffle.rdma.rdmaCmEventTimeout   | 20000    | The amount of time to wait (in microseconds) for RDMA CM events before failing. A value of -1 means to wait forever.
|spark.shuffle.rdma.teardownListenTimeout| 50       | The amount of time to wait (in microseconds) for RDMA disconnect events before failing. A value of -1 means to wait forever.
|spark.shuffle.rdma.resolvePathTimeout   | 2000     | The amount of time to wait (in microseconds) for RDMA resolve address and resolve route events before failing. A value of -1 means to wait forever.
