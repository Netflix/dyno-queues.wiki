## Pre-requisites
dyno-queues are built on top of Dynomite so a cluster needs to be installed / provisioned.
In a distributed environment, we rely on the DC_QUORUM_SAFE consistency offered by dynomite to ensure the writes are done with full DC quorum.

## Configuring Queues
Queues are sharded based on the availability zone. When pushing an element to the queue, the shard is determined based on round robin. This will ensure eventually all the shards are balanced. 
When configuring the queues, [ShardSupplier](https://github.com/Netflix/dyno-queues/blob/dev/dyno-queues-core/src/main/java/com/netflix/dyno/queues/ShardSupplier.java) determines the number of available shards and current shard.  

## Reference Implementation of ShardSupplier
See [DynoShardSupplier](https://github.com/Netflix/dyno-queues/blob/dev/dyno-queues-redis/src/main/java/com/netflix/dyno/queues/redis/DynoShardSupplier.java) and [RedisQueues](https://github.com/Netflix/dyno-queues/blob/dev/dyno-queues-redis/src/main/java/com/netflix/dyno/queues/redis/RedisQueues.java) for a reference implementation that uses Dynomite host supplier to determine the shards.

## Initializing queues
Sample init code, we have been using.

    		DynoJedisClient dyno = new DynoJedisClient.Builder().withApplicationName(appName).withDynomiteClusterName(clusterName)
				.withDiscoveryClient(discoveryClient).build();

		this.dynoClient = dyno;
		
		//For the reads, we connect directly to the Redis instance - essentially asking for non-quorum reads.
		this.dynoClientRead = new DynoJedisClient.Builder().withApplicationName(appName).withDynomiteClusterName(clusterName)
				.withHostSupplier(new EurekaHostsSupplier(cluster, dc) {

					@Override
					public List<Host> getHosts() {
						List<Host> hosts = super.getHosts();
						hosts.forEach(host -> host.setPort(22122));
						return hosts;
					}

				}).withPort(22122).withCPConfig(new ConnectionPoolConfigurationImpl(clusterName+"read").setPort(22122)).build();

		//The below logic works for the AWS based instances where the region and rack have specific schemes, but you might want to update this to match your deployment.
		String region = config.getRegion();
		String localDC = config.getAvailabilityZone();
		localDC = localDC.replaceAll(region, "");
		DynoShardSupplier ss = new DynoShardSupplier(dyno.getConnPool().getConfiguration().getHostSupplier(), region, localDC);
		int dynoThreadCount = 20;
		String prefix = "my_queues";		//prefix is used to separate the redis keys from different instances.  Useful when sharing a Dynomite cluster
		RedisQueues queues = new RedisQueues(dynoClient, dynoClientRead, prefix, ss, 60_000, 60_000, dynoThreadCount);
    
    

## Deployment Considerations
Messages from the queue are polled only from the current shard, so it is required that you have at-least 1 server serving the queue per availability zone.

#APIs
https://netflix.github.io/dyno-queues/javadoc/com/netflix/dyno/queues/DynoQueue.html

