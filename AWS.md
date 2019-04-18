172.31.16.0/20
172.31.0.0/20

ipv4 cidr 10.0.0.0/16

subnets
=========================

ns-1989.awsdns-56.co.uk. 
ns-763.awsdns-31.net. 
ns-1531.awsdns-63.org. 
ns-248.awsdns-31.com.

SOA
ns-1989.awsdns-56.co.uk. awsdns-hostmaster.amazon.com. 1 7200 900 1209600 86400
=====================================

2) Next make sure the Amazon network rules allow Echo Requests. Go to the Security Group for the EC2.

right click, select inbound rules
A: select Add Rule
B: Select Custom ICMP Rule - IPv4
C: Select Echo Request
D: Select either Anywhere or My IP
E: Select Save



Type: All ICMP 
Protocol: TCP
Port range: 0 - 65535
Source: Anywhere - 0.0.0.0/0
===============================================

#!/bin/bash
yum update -y
yum install httpd -y
chkconfig httpd on
service httpd start
cd /var/www/html
echo "<html><h1>Hello Cloud Gurus! This is the X Web Server</h1></html>" > index.html