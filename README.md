# Deploy 3 Node RabbitMQ Cluster

RabbitMQ is an open-source, and lightweight message-queueing software/message broker written in Erlang. It can be deployed easily on-premises and in the cloud. RabbitMQ can be used to implement the Advanced Message Queuing Protocol (AMQP) since it acts as message-oriented middleware. This middleware can be used on different services such as web applications where it reduces the loads and delivery times of the web application.

RabbitMQ can be run on a single node or be joined into a cluster. Clustering is required when your application needs additional delivery guarantees that can only be provided by highly available queues. You can also set up a cluster when you want to deploy RabbitMQ as a central messaging hub for many applications.

This guide provides steps on how to deploy a 3 Node RabbitMQ Cluster on Rocky Linux 8 | AlmaLinux 8.

## Requirements

For this guide, we will use 3 Rocky Linux 8 | AlmaLinux 8 nodes provisioned as below:

| HOSTNAME   | TASK            | IP ADDRESS    |
|------------|-----------------|---------------|
| rabbitmq_01 | RabbitMQ node1 | 192.168.1.51  |
| rabbitmq_02 | RabbitMQ node2 | 192.168.1.54  |
| rabbitmq_03 | RabbitMQ node3 | 192.168.1.55  |

Set the hostname on all the 3 nodes:

**On Node1**
```bash
sudo hostnamectl set-hostname rabbitmq_01.teknopathshala.com
```

**On Node2**
```bash
sudo hostnamectl set-hostname rabbitmq_02.teknopathshala.com
```

**On Node3**
```bash
sudo hostnamectl set-hostname rabbitmq_03.teknopathshala.com
```

Add the hostnames to `/etc/hosts` on all the 3 nodes:

```bash
$ sudo nano /etc/hosts
```

```
192.168.1.51   rabbitmq_01.teknopathshala.com  rabbitmq_01
192.168.1.54   rabbitmq_02.teknopathshala.com  rabbitmq_02
192.168.1.55   rabbitmq_03.teknopathshala.com  rabbitmq_03
```

## 1. Install RabbitMQ on Rocky Linux 8 | AlmaLinux 8

To perform RabbitMQ clustering, it is required that all the nodes have RabbitMQ installed and running.

Begin by adding the required repositories to the systems.

**Add the EPEL repository**
```bash
sudo yum -y install epel-release
```

**Add the RabbitMQ repository**
```bash
curl -s https://packagecloud.io/install/repositories/rabbitmq/rabbitmq-server/script.rpm.sh | sudo bash
```

**Add the Erlang repository**
```bash
curl -s https://packagecloud.io/install/repositories/rabbitmq/erlang/script.rpm.sh | sudo bash
```

Once the repositories have been added, RabbitMQ can be installed on Rocky Linux 8 | AlmaLinux 8 using the command:

```bash
sudo yum install rabbitmq-server erlang -y
```

## 2. Configure RabbitMQ on Rocky Linux 8 | AlmaLinux 8

Once installed, start and enable the service on all the nodes:

```bash
sudo systemctl enable --now rabbitmq-server
```

Check the status of the service:

```bash
$ systemctl status rabbitmq-server
```

Allow the port through the firewall:

```bash
sudo firewall-cmd --add-port=5672/tcp --permanent
sudo firewall-cmd --reload
```

Add a user to RabbitMQ since the default user can only log in to localhost.

```bash
$ sudo rabbitmqctl add_user admin StrongPassword
```

Assign administrator permissions to the created user:

```bash
sudo rabbitmqctl set_user_tags admin administrator
```

You can set a new password for the admin RabbitMQ user with the following command:

```bash
sudo rabbitmqctl change_password admin Password@12
```

Once created, you can list users with the command:

```bash
$ sudo rabbitmqctl list_users
```

You also need to add a virtual host to be able to use RabbitMQ:

```bash
$ sudo rabbitmqctl add_vhost /new_vhost
```

List the virtual host:

```bash
$ sudo rabbitmqctl list_vhosts
```

Now grant the user permissions for the Virtualhost:

```bash
$ sudo rabbitmqctl set_permissions -p /new_vhost admin ".*" ".*" ".*"
```

List the user permissions:

```bash
$ sudo rabbitmqctl list_user_permissions admin
```

## 3. Configure RabbitMQ Clustering

Once RabbitMQ has been installed and configured on all the 3 nodes, you can now configure clustering.

First, enable the required ports through the firewall:

```bash
sudo firewall-cmd --add-port={4369/tcp,25672/tcp} --permanent
sudo firewall-cmd --reload
```

Next, you need to put the same cookie on all the nodes. So we can copy the cookie on node1 to the other nodes:

```bash
$ sudo cat /var/lib/rabbitmq/.erlang.cookie; echo
MJRCZUCLEBOWRGTLYWEU
```

Now paste the cookie on nodes 2 and node 3:

```bash
$ sudo nano /var/lib/rabbitmq/.erlang.cookie
```

Save the file and restart the service on nodes 2 and 3:

```bash
sudo systemctl restart rabbitmq-server
```

Stop the RabbitMQ application and reset the server.

**On node2 and node3**
```bash
$ sudo rabbitmqctl stop_app
Stopping rabbit application on node rabbit@rabbitmq_02 ...

$ sudo rabbitmqctl reset
Resetting node rabbit@rabbitmq_02 ...
```

Now join the RabbitMQ instances on nodes 2 and 3 to node1 (rabbitmq_01).

**On node2 and node3**
```bash
sudo rabbitmq-server -detached
sudo rabbitmqctl join_cluster rabbit@rabbitmq_01
```

> In the above command, remember to use the hostname only, not with FQDN specified. For example `rabbitmq_01`.

Now start the application:

```bash
sudo rabbitmqctl start_app
```

Check the cluster status:

```bash
sudo rabbitmqctl cluster_status
```

From the above output, we can agree that we have the RabbitMQ cluster running with 3 nodes.

## 4. Configure RabbitMQ HA Policy

The HA Policy enables queue mirroring on all the nodes in the cluster. This can be set using the command:

```bash
$ sudo rabbitmqctl set_policy ha-all "." '{"ha-mode":"all"}'
Setting policy "ha-all" for pattern "." to "{"ha-mode":"all"}" with priority "0" for vhost "/" ...
```

Verify the policy has been created:

```bash
$ sudo rabbitmqctl list_policies
```

## 5. Enable the RabbitMQ Web UI

The RabbitMQ web UI offers an easy way to manage/monitor the RabbitMQ instances. Enable the RabbitMQ web UI on all the 3 nodes with the command:

```bash
sudo rabbitmq-plugins enable rabbitmq_management
sudo systemctl restart rabbitmq-server
```

Allow the required ports through the firewall:

```bash
sudo firewall-cmd --zone=public --permanent --add-port=5671-5672/tcp --add-port=15672/tcp --add-port=61613-61614/tcp --add-port=1883/tcp --add-port=8883/tcp
sudo firewall-cmd --reload
```

Now access the web UI on one of the nodes, using the URL `http://IP_address:15672`.

On this page, log in with the user created earlier. On successful login, you will see the dashboard with all the nodes displayed.

Now let's test the replication by creating a queue on this node. Once created, the queue can be seen on any other node in the cluster, say node2.
