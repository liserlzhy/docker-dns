# 本地DNS服务器

## 使用方法

### 1. 启动服务

```powershell
docker-compose up -d
```

### 2. 添加域名映射

编辑 `hosts` 文件，格式：

```
IP地址 域名
```

示例：

```
192.168.1.100 api.example.com
192.168.1.101 cdn.example.com
```

### 3. 重启服务

```powershell
docker-compose restart
```

### 4. 停止服务

```powershell
docker-compose down
```

### 5. 查看日志

```powershell
docker-compose logs -f
```

### 6. 查看状态

```powershell
docker-compose ps
```

## 手机配置

1. 查看电脑IP：`ipconfig`
2. 安装 [Personal DNS Filter](https://github.com/IngoZenz/personaldnsfilter/releases) 或者 [`DNS66`](https://github.com/julian-klode/dns66/releases)
3. DNS服务器地址输入电脑IP
4. 启动服务

## 测试

```powershell
nslookup api.example.com 127.0.0.1
```

## 配置说明

### dnsmasq.conf

- `no-resolv`: 不使用系统DNS解析器
- `server=8.8.8.8`: 上游DNS服务器（Google）
- `server=114.114.114.114`: 上游DNS服务器（中国）
- `log-queries`: 记录DNS查询
- `cache-size=1000`: DNS缓存大小

### hosts文件

自定义域名映射，格式为 `IP地址 域名`，每行一个映射。
