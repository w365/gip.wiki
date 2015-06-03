* 修改自：https://github.com/XX-net/XX-Net/issues/454

***

* 为了节省checkip的扫描时间，可先用nmap工具扫一遍google ip的443端口，再使用checkip工具。使用nmap工具进行端口扫描比较快，且系统资源占用较少，直接用checkip进行一遍扫描会用很长时间。
* nmap命令非win系统自带，可通过安装[Zenmap](https://nmap.org/download.html)软件获得。

使用以下命令：

`sudo nmap -sS --min-rate 5000 --max-retries 0 -n -T5 -PN -oG 5000gae_443_ip.gnmap  -iL google_ip.txt  -p443 -vv`

其中google_ip.txt为nslookup查询得到的google ip段，有221184 个IP

`nslookup -q=TXT _netblocks.google.com 8.8.8.8`

    google_ip.txt

* 64.18.0.0/20
* 64.233.160.0/19
* 66.102.0.0/20
* 66.249.80.0/20
* 72.14.192.0/18
* 74.125.0.0/16
* 173.194.0.0/16
* 207.126.144.0/20
* 209.85.128.0/17
* 216.58.192.0/19
* 216.239.32.0/19

如果中途中断了，可使用如下命令恢复

`sudo nmap --resume  5000gae_443_ip.gnmap`

最后用了4分钟可得到285个443端口开放的ip，当然不止这么多。减小扫描速度，

`sudo nmap -sS --min-rate 2000 --max-retries 2 -n -T4 -PN -oG gae_443_ip.gnmap  -iL google_ip.txt  -p443 -vv`

可用9分钟得到8719个443端口开放的ip，再用checkgoogleip等工具，工作量会少很多。

