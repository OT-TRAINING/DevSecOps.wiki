## Problem Statement

- Using your server perform cloud auditing on an AWS Cloud account and analyze the report.

https://github.com/nccgroup/ScoutSuite
- Execute OS auditing on your server and analyze the report for the same.

https://github.com/trimstray/otseca
- Execute CIS benchmarks on the MySQL setup created by you.

https://github.com/opstree-security/mysql-baseline
- Execute Nmap from your local system and scan all the open ports for your given servers.

## Solution Cloud Auditing

Using your server perform cloud auditing on an AWS Cloud account and analyze the report. Scout Suite is an open-source multi-cloud security-auditing tool, which enables security posture assessment of cloud environments.

```shell
git clone https://github.com/nccgroup/ScoutSuite.git
cd ScoutSuite
```

In order to run it, we need python3 or python, pip, and virtualenv. For this demo, we will use python3.

```shell
sudo apt-get install python3
```

Let's install pip which installs packages or libraries for python.

```shell
sudo apt-get install python3-pip
```

Install scoutsuite

```shell
pip install scoutsuite
```

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/6.png)

Let's check the scout suite version and help page to see attributes it supports

```shell
scout --version
```

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/7.png)

```shell
scout --help
```

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/8.png)

Also as you can see it supports multiple clouds.

**Step1: Execute scout suite on AWS**

```shell
scout aws
```

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/11.png)

You can see the report in chrome automatically once the process is completed. Also, the report is stored in directory scoutsuite-report in its current location.

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/12.png)

Now let's check the report. Let's see the EC2.

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/13.png)

You can see many checks like:- EBS Snapshot Not Encrypted Security Group Opens All Ports to All Security Group Opens MySQL Port to All

Let's click on Security Group Opens MySQL Port to All

It means that there are some security groups where we have allowed 0.0.0.0/0 for port 3306.

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/21.png)

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/14.png)

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/14.png)

So you can see all details related to the flagged security group. Let's check if this is attached to any instance. So when you scroll down you see EC2 Network interfaces. So if it is attached to any interface you can see the attached eni id.

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/15.png)

Also by looking at details it looks like it also has a public IP.

![](https://github.com/PrashantKumar1291998/DevSecOps/wiki/images/lab3/16.png)

So now you should explore other checks as well.