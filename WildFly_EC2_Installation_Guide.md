Welcome to the Jboss-wildfly wiki!
### 🐘 To Install and Configure WildFly on Your Amazon EC2 Linux Instance
<em>https://www.wildfly.org/downloads/</em>

---
#### Prerequisites
Amazon EC2 Linux instance is running

Security group open for:

SSH (port 22)

HTTP (port 8080) – for WildFly web interface

Admin console (port 9990) – optional, restrict to your IP for security

Java installed – WildFly requires JDK 11+ or latest version

#### 📁 Step 1: Download WildFly

```bash
sudo su -
To Install Java 11 or latest version (Amazon Corretto) on Your Amazon EC2 Linux Instance
Step 1: Check if Java is Already Installed
java -version
if not installed 
sudo yum install -y java
java -version


cd /opt
wget https://github.com/wildfly/wildfly/releases/download/30.0.1.Final/wildfly-30.0.1.Final.tar.gz
```

---

#### 📦 Step 2: Extract and Rename the WildFly Directory

```bash
sudo tar -xvzf wildfly-30.0.1.Final.tar.gz
sudo mv wildfly-30.0.1.Final wildfly
sudo rm -rf wildfly-30.0.1.Final
```

---

#### 📂 Step 3: Navigate to the WildFly Configuration Directory

```bash
cd /opt/wildfly/standalone/configuration
```

---

#### ✏️ Step 4: Enable Remote Access to the Admin Console

```bash
sudo vi standalone.xml
```

Find this section:

```xml
<interface name="management">
    <inet-address value="${jboss.bind.address.management:127.0.0.1}"/>
</interface>
```

Change it to:

```xml
<interface name="management">
    <any-address/>
</interface>
```

Save and exit the editor.

---

#### 👤 Step 5: Add a Management User

```bash
/opt/wildfly/bin/add-user.sh
```

- Select **option 1**: Management User  
- Provide **username** and **password**  
- Choose `yes` to allow remote connections  

---

#### 🚀 Step 6: Start the WildFly Server

```bash
cd /opt/wildfly/bin
./standalone.sh 
```

> Keep this terminal open, or use `nohup` to run in background.

---

#### 🔓 Step 7: Update EC2 Security Group to Allow Ports

- Go to **EC2 Console > Instances > Security Group > Edit Inbound Rules**
- Add the following rules:
  - Type: **Custom TCP**, Port: **8080**, Source: **0.0.0.0/0** *(or your IP)*
  - Type: **Custom TCP**, Port: **9990**, Source: **your IP only (recommended)**

---

### 🌐 Access WildFly

- Web interface: `http://<your-ec2-public-ip>:8080`
- Admin console: `http://<your-ec2-public-ip>:9990`
