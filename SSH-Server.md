本文描述如何在新的集群中添加 GeniusAuth 研发容器内 SSH Server

镜像地址：`harbor.ncuos.com/genius-auth/ssh-server:latest`

配置文件 `/data/config.yaml`:

```yaml
token: ... # SSH Server 密钥
addr: ssh-grpc.ncuos.com:443 # GeniusAuth 的 SSH Server 专属 rpc 地址
```

请使用密文创建配置并挂载而不是 bind-mount

SSH Server 的容器内端口为默认的 22，请手动创建 Cluster IP 类型 Service 将其映射到 222 端口并设置正确的选择器。在 IP 地址（IP Addresses）的外网 IPs（External IPs）可以设置监听的外网地址，请填入集群主节点的外网地址。配置正确后即可通过集群主节点的 222 端口访问该 SSH Server

