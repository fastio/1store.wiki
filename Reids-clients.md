## 1. [Jedis](https://github.com/xetorthio/jedis) 


How to use jedis to connect the Peids cluster?


* First, initialize the JedisCluster client.
```
        Set<HostAndPort> jedisClusterNode = new HashSet<HostAndPort>();
        jedisClusterNode.add(new HostAndPort("seed_one_host", 6379));
        jedisClusterNode.add(new HostAndPort("seed_two_host", 6379));
        JedisCluster jedis = new JedisCluster(jedisClusterNode);
```
> Note: `seed_one_host, `seed_two_host is the seed nodes's host configurated in `seed_provider
of the cluster's config file which named scylla.yaml.

You also use the other nodes' host in the cluster. And the hosts of seed nodes are recommended.

* Second, use the JedisCluster api to access the cluster. For example,
```
   jedis.set("a", "b");
```