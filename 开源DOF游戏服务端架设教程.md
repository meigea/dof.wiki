## 获取系统
```
http://archive.kernel.org/centos-vault/
http://vault.centos.org/
```

## 架设的shell和思路
```
function inintal(){
curl https://raw.githubusercontent.com/meigea/dof/master/CentOS-Base.repo \ 
-o /etc/yum.repos.d/CentOS-Base.repo
yum clean all && yum makecache && \ 
yum -y install gcc gcc-c++ make zlib-devel libc.so.6 libstdc++ glibc.i686;
yum -y unzip git net-tools curl wget ;

cd / && tar zxvf dof.tar.gz && rm -f dof.tar.gz ;
chmod 755 /opt/lampp/etc/my.cnf ; ## 可能存在mysql读取权限错误
cd /home/GeoIP-1.4.8 && ./configure && make && make check && make install ;

}

function add_swap(){
/bin/dd if=/dev/zero of=/var/swap.1 bs=1M count=6000
mkswap /var/swap.1
swapon /var/swap.1
sed -i '$a /var/swap.1 swap swap default 0 0' /etc/fstab
}

function replace_ip(){
IP=192.168.100.200
find /home/neople/ -type f -name "*.tbl" | xargs sed -i "s/101.200.211.94/${IP}/g" ;
find /home/neople/ -type f -name "*.cfg" | xargs sed -i "s/101.200.211.94/${IP}/g" ;
}

function run(){
/bin/bash /root/run 
}
```

## 架设的工具和资源
[架设工具百度网盘](https://github.com/meigea/dof/issues/5)
- 注意检验文件hash放置写到恶意木马。

## 容错处理和相关的设置
- https://github.com/meigea/dof/issues/1
