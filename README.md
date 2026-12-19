# Setting up the SOC Detection & Monitoring Lab

## Introduction


This project is a personal SOC home lab hosted in the ☁️Cloud (Vultr Cloud Platform) designed to simulate real-world enterprise monitoring and detection scenarios. The project environment is built around a centralized ELK Stack deployment used for log collection, analysis and alerting across both Windows and Linux systems.

The lab includes managed endpoints, a Fleet Server for agent orchestration and a ticketing system to represent incident workflow. An attacker machine and a C2 infrastructure are used to generate malicious activity in order for me to gain experience in detection and response scenarios from a SOC Analyst perspective.

<img src="./images/Image0.png"/>

As a summary, the end goal of this lab is to practice log ingestion, threat detection and incident analysis while learning how to better document architectural decisions, security controls and lessons from the implementation phase of the project.

⭐⭐⭐ Please note: the public IPs of the servers hosted on Cloud are left to be seen because at the time this project will be published, these servers will be deleted.

## 🟠 Component 1: Ubuntu Server
The main focus here is on deploying a cloud-based Ubuntu Server and install / configure the Elasticsearch engine.

Also, the goal here was to establish the central data store for our security logs. Elasticsearch will act as the "brain" of our SOC Lab, indexing and storing telemetry for future analysis.

### Infrastructure - Cloud

- **Provider:** Vultr
- **OS:** Ubuntu 22.04 LTS
- **Specs:** 4 vCPUs / 16 GB RAM / 80 GB NVMe
- **Network:** VPC for internal communication
 	* Static IP Range: `172.31.0.0/24`

<img src="./images/Image1.png"/>

### Cloud Setup

Before we connect to our server through SSH, for security reasons, we have to make sure that our server is accessible only from our IP. This being said, a Firewall rule needs to be set.

<img src="./images/Image2.png"/>

### Server Setup

Now that our firewall is set accordingly, the first step is to connect to our Ubuntu server through SSH from our local machine.

<img src="./images/Image3.png"/>

## **I. Elasticsearch**

### 1. Elasticsearch Installation
Download and install Debian package for Elasticsearch:

```bash
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-9.3.0-amd64.deb
sudo dpkg -i elastisearch-9.3.0-amd64.deb
```

⭐ Please save in a file the generated password for the elastic built-in superuser. We will need it later.

### 2. Configuration (elasticsearch.yml)

The configuration file located at /etc/elasticsearch/elasticsearch.yml needs to be modified to allow remote access:

- Set `network.host` to the server's public IP.
- Configure the `http.port` to 9200.

### 3. Service Management

Enable and start the Elasticsearch service

```bash
systemctl daemon-reload
systemctl enable elasticsearch.service
systemctl start elasticsearch.service
```

Verify if our Elasticsearch service is running

```bash
systemctl status elasticsearch.service
```

The output of this command should look like this, confirming that our service is running properly:

<img src="./images/Image4.png"/>

## **II. Kibana**

### 1. Kibana Installation
Download and install Debian package for Elasticsearch:

```bash
wget https://artifacts.elastic.co/downloads/kibana/kibana-9.3.0-amd64.deb
sudo dpkg -i kibana-9.3.0-amd64.deb
```

### 2. Configuration (kibana.yml)
The configuration file located at /etc/kibana/kibana.yml needs to be modified to allow remote access:

- Set server.host to the server's public IP.
- Configure the server.port to 5601.

### 3. Service Management
Enable and start the Kibana service

```bash
systemctl daemon-reload
systemctl enable kibana.service
systemctl start kibana.service
```

Verify if our Elasticsearch service is running

```bash
systemctl status kibana.service
```

The output of this command should look like this, confirming that our service is running properly:

<img src="./images/Image5.png"/>

One last step here is to generate an Elasticsearch Enrollment Token. This token is used to connect Kibana to an Elasticsearch cluster securely during initial setup.

First, we need to go to `/usr/share/elasticsearch/bin` and then run `./elasticsearch-create-enrollment-token --scope kibana`. The generated token must be saved because we will need it later.

### 4. Kibana Instance Connection

Now, we are free to access our kibana instance by going to http://[our_server_public_ip]:server.port.

If the URL can't be accessed, and it pops up a timeout message, then 2 things need to be done:

- Create a new firewall rule so that TCP connections on ports 1-65535 are allowed from anywhere.
- Configure the firewall rule on the Ubuntu machine itself by typing the following command in the terminal: `ufw allow 5601`

Now that we managed to access the URL, we need to copy our previously generated Elasticsearch Enrollment Token and paste it in the input tab. After that, we will be required to also type in our kibana verification code. To do this, we need to go to /usr/share/kibana/bin and run `./kibana-verification-code` so that we can retrieve our code.

After that, we will be prompted to input our username and password. The username will be `elastic` and the password is the one we saved when we downloaded and installed Elasticsearch.

Next thing to do is to save a static encryption key for Kibana (otherwise we will encounter an "API integration required error" in the Kibana instance) . To do this, we need to go to /usr/share/kibana/bin and run `./kibana-verification-code generate`. This command will generate 3 encryption keys which we need to save in a file locally. After this, we need to run `./kibana-keystore add x` where x is the key from the [key, pair] generated before. We need to run this for each of the 3 encryption keys generated. Last step is to restart kibana service by typing `systemctl restart kibana.service` and refresh the Kibana instance.

## 🟦 Component 2: Windows Server 2022

### Infrastructure - Cloud

- **Provider:** Vultr
- **OS:** Windows 2022 Standard
- **Specs:** 1 vCPU / 2 GB RAM / 55 GB SSD

<img src="./images/Image6.png"/>

Now our Windows Server is up and running and we can connect to it via RDP.

It will be intendendly left unsecured for now because we need to gather logs from possible brute force attacks in order to analyze them.

## 🟠 Component 3: Ubuntu Fleet Server

### Infrastructure - Cloud

- **Provider:** Vultr
- **OS:** Ubuntu 22.04 LTS
- **Specs:** 2 vCPUs / 4 GB RAM / 100 GB NVMe
- **Network:** VPC for internal communication
 	* Static IP Range: `172.31.0.0/24`

<img src="./images/Image7.png"/>

After creating the Fleet Server, the next step is to go to our Kibana instance -> Management -> Fleet Server. Here we need to link our previously created Ubuntu Fleet Server by giving it a name and its Public IP address.

After the lonk is created, we need to connect to our Fleet Server with SSH. Then, from the Kibana instance, we need to select our OS (Ubuntu 22.04 in our case) and then copy the installation commands into our terminal.

<img src="./images/Image8.png"/>

If the command suite does not work, try to replace the Public IP of ELK from `--fleet-server-es` with its Private IP from the VPC.

⭐ Please make sure that the ELK server allows incoming connections over port 9200 (Elasticsearch service port) by enabling it `ufw allow 9200`

After this, the Fleet Server should be connected.

<img src="./images/Image9.png"/>

⭐⭐⭐ Additional steps: because I could not ping ELK server's Public IP from the Fleet Server, I had to keep the communication Fleet-ELK only local using Private IPs. In order to do this, in `kibana.yml` file, the Public IP of the ELK server needs to be replace with its Private IP.

Next, we need to add the elastic agent on Windows Server machine. In order for this to work, we need to:

- allow port 8220 on the Fleet Server by running `ufw allow 8220`
- go to Fleet -> Settings and change the port for Fleet-Server to 8220 from 443
- in the Windows x86_64 command suite for installation, make sure the port is 8220
- at the end of the command add `--insecure` in order to bypass any certificate errors

If Windows Server appears Unhealthy, few things can solve it:

- in kibana.yml, set `server.host` to `0.0.0.0`
- set `elasticsearch.hosts` to `["https://PUBLIC_IP_OF_ELK_SERVER:9200"]` - also in `xpack.fleet.outputs`
- set `elasticsearch.ssl.verificationMode` to `none`

## Sysmon installation on Windows Server

In order to be able to analyze more complex and detailed telemetry, we need to install an application named Sysmon. This will allow us to analyze logs containing process creation, network connections etc.

After we install it from Microsoft website, we can confirm that Sysmon is running by checking the Services tab.

<img src="./images/Image10.png"/>

## Ingest Sysmon and Windows Defender logs into Elasticsearch

First step is to go to our Elastic interface, then select Add Integrations and look for `Custom Windows Event Logs`

Now we need to add integrations for both Sysmon and Windows Defender.

For Windows Defender, I added events 1116, 1117 and 5001 to be redirected to our SIEM.

To make sure that we successfully ingest Sysmon / Windows Defender Logs, we can go to our Elastic Web GUI and under Analytics -> Discover, and check if we have any Sysmon event ingested.


<img src="./images/Image11.png"/>
<img src="./images/Image12.png"/>

## 🟠 Component 4: Ubuntu Machine

### Infrastructure - Cloud

- **Provider:** Vultr
- **OS:** Ubuntu 22.04 LTS
- **Specs:** 1 vCPU / 1 GB RAM / 25 GB SSD

<img src="./images/Image13.png"/>

First thing is to install the Elastic agent on this machine and start ingesting logs.

The authentication logs can be found under /var/logs/auth.log file. We can observe that we even have failed authentication attempts from various IPs.

<img src="./images/Image14.png"/>

We can also filter these logs in order to only display the IPs from where connections are attempted.

<img src="./images/Image15.png"/>

But the most important thing is that we can search and filter these logs in our Elasticsearch Web GUI.

<img src="./images/Image16.png"/>

## Create SSH Brute Force Alert & Dashboard

First thing to do is to find the correct queries for what we need: we want to filter for failed attempts, user name that was used, source IP and country the attempt originated.

<img src="./images/Image17.png"/>

After this, we can create an alert based on the previous set filter:

<img src="./images/Image18.png"/>

Or create dashboards:

<img src="./images/Image19.png"/>

In the left dashboard we can see the number of failed SSH login attempts in the current week and in the right one we can see the number of successful SSH login attempts in the same week.

## Create RDP Brute Force Alert & Dashboard

We, of course, need to create alerts also for our Windows Server. In order to do this, I selected to monitor only alerts in regard to Windows Security Log Event ID 4625 which stands for "An account failed to log on". This is a useful event because it documents each and every failed attempt to logon tot the local conputer regardless of logon type, location of the user or type of account. Similar, we will monitor Event ID 4624 with Logon Type 10 and 7 for successful authentication attempts.

<img src="./images/Image20.png"/>

At this point, it can also be seen that we have some alerts active. One for SSH failed login attempt and one for RDP with the same reason.

<img src="./images/Image21.png"/>

But unfortunately, if we expand one of the alert's details, we can't see many things. And this is because we created the alert using very simple filters from the Analytics->Discover tab.

<img src="./images/Image22.png"/>

Because of this, we will create another type of alert using the Security tab, and use the `Detection rules (SIEM)` option which has more built-in capabilities of providing details.

After this, we may create some dashbords also for RDP and place them in our dashboard "Control Panel" to have a better overview, along with table visualizations of the Login attempts.

<img src="./images/Image23.png"/>

<img src="./images/Image24.png"/>

## 💥 Attack Diagram

<img src="./images/Image25.png"/>

<img src="./images/Image26.png"/>

<img src="./images/Image27.png"/>

### Phase 1 - Initial Access
- We will use our Kali Linux machine to perform an RDP Brute Force Attack towards our Windows Server targeting a successful authentication.

### Phase 2 - Discovery:
- Here we will execute some discovery commands like `whoami`, `ipconfig`, `net user` and `net group`.

### Phase 3 - Defense Evasion
- With the already RDP established session we will then disable Windows Defender on the Windows Server.

### Phase 4 - Execution
- Once Windows Defender is successfully disabled, we will use PowerShell Invoke expression to download the Mythic Agent from the C2 Server. After the Mythic Agent is downloaded we will execute it.

### Phase 5 - Command & Control
- Establish a successful C2 Session

### Phase 6 - Exfiltration
- We will create a fake password file called `passwords.txt` on the Windows Server just for demonstration purposes and then we will use the existing C2 Session to download this file.

## 🟠 Component 4: Mythic C2 Server

### Infrastructure - Cloud

- **Provider:** Vultr
- **OS:** Ubuntu 22.04 LTS
- **Specs:** 2 vCPUs / 4 GB RAM / 80 GB SSD

<img src="./images/Image28.png"/>

Next steps:
- Install`docker-compose` and `make`
- Clone the Mythic github repository from `https://github.com/its-a-feature/Mythic`
- Execute `install_docker_ubuntu.sh`
- Restart Mythic service by using `systemctl restart docker`
- Check docker status by using `systemctl status docker` and make sure it is active and running
- Go into Mythic directory and run `make`
- Run `./mythic-cli start`




