# Project: Two-Tier Application

## Project Overview

This project focuses on creating a VPC within the AWS environment for the project with public and private subnets. This infrastructure will provide a secure and isolated environment for hosting the company's applications and services.

---

## Step 1: Project Objectives

- Establish a VPC that offers enhanced security and network isolation for AWS resources.
- Create public subnets for resources that need internet access and private subnets for resources that require restricted access.
- Ensure the VPC design aligns with best practices for security and scalability.

### Let’s Start with Creating the VPC:

1. **Access the AWS Console:**
   Log in to your AWS account and navigate to the AWS Management Console.
2. **Choose the Desired Region:**
   At the topmost corner of the AWS Management Console, select the region where you want to create your VPC. For instance, if you're selecting the Asia Pacific region, choose the appropriate region from the dropdown menu.
3. **Go to the VPC Dashboard:**
   In the AWS Management Console, locate the **"Services"** menu and select **"VPC"** under the **"Networking & Content Delivery"** section.

![VPC Service in AWS Console](images/VPC.png)

4. Click on **"Create VPC"** in the left sidebar of the VPC Dashboard.
5. In the resource to create option, click on **"VPC only"** and provide the name of the VPC in the name tag (`two-tier-project-vpc`).
6. Enter the IPv4 CIDR block you previously selected in the earlier steps (for example, `10.0.0.0/16`) in the **"IPv4 CIDR block"** field. This defines the range of private IP addresses for your VPC's instances.

![VPC Settings](images/VPCCreate.png)

7. Select **"Default"** for the tenancy option. This indicates that your instances will be provisioned on shared hardware.
8. Tags are optional but helpful for identification purposes. You can add tags to your VPC by clicking **"Add tag"** and providing a key-value pair.
9. Review the details you've entered for the VPC.
10. Once everything looks correct, click on **"Create VPC"** to initiate the creation process.
11. The VPC is now created and you can view the details in the VPC Dashboard:

![VPC Created Details](images/vpvCreated.png)

---

## Step 2: Setting Up Subnets

### Create Public Subnets:

1. In the VPC Dashboard, navigate to **"Subnets"** on the left sidebar and click on **"Create subnet."**

![Subnets Dashboard](images/createSubnet.png)

2. As we can see, there are default subnets available already, but I will be creating a new subnet for this project. Choose the VPC we’ve created earlier from the dropdown menu.

![Select VPC for Subnet](images/createSubnet2.png)

3. Provide a name for the subnet in the **"Name tag"** field to identify it easily (`Two-Tier-Project-Public-Subnet`).
4. Assign an appropriate CIDR block for the public subnet (for example, `10.0.0.0/24`).
5. Ensure to select a different Availability Zone for each subnet if you plan to have multiple subnets for high availability.

![Public Subnet Settings](images/createSubnet3.png)

6. Here is what we need to see as a result:

![Public Subnet Created](images/createdSubnet.png)

---

### Now Let’s Create Private Subnets:

1. Similarly, click on **"Create subnet"** again within the VPC Dashboard.
2. Provide a name for the private subnet in the **"Name tag"** field (`Two-Tier-Project-Private-Subnet1`).
3. Choose the same VPC as before from the dropdown menu.
4. Assign a different CIDR block for the private subnet (for example, `10.0.1.0/24`).
5. Remember to select different Availability Zones for the private subnets to ensure distribution across multiple zones.

![Private Subnet Settings](images/createPrivateSubnet.png)

![Private Subnet Created](images/createPrivateSubnet2.png)

6. And here it is:

![Subnets Overview](images/createdSubnet2.png)

---

### Next Comes Configuring Internet Access: Set Up Internet Gateway (IGW) for Public Subnets

1. In the VPC Dashboard, click on **"Internet Gateways"** in the left sidebar.
2. Click on **"Create internet gateway"** and provide a name for the IGW (`Two-Tier-Project-IGW`).

![Internet Gateways Dashboard](images/igw.png)

![Create Internet Gateway](images/igw2.png)

3. And here is our Gateway:

![Internet Gateway Created](images/createdIGW.png)

4. Now we need to attach this IGW to our VPC: select the newly created IGW and click on **"Attach to VPC,"** then choose your VPC from the list.

![Attach IGW to VPC](images/attachingToVPC.png)

5. Once the VPC is attached, you can see the details in the Internet Gateways tab:

![IGW Attached Successfully](images/attached.png)

---

### Next We Need to Update Route Tables for Public Subnets:

1. Go back to the VPC Dashboard and click on **"Route Tables"** in the left sidebar.
2. Select the route table associated with your public subnets (usually the main route table for the VPC).

![Route Tables Dashboard](images/RouteTables.png)

3. Let’s create a Route Table (`PrivateRT-Two-Tier-Project`):

![Create Route Table](images/createRouteTable.png)

4. The Route Table is created now. Click on the **"Routes"** tab and then on **"Edit routes."**
5. Add a new route with destination `0.0.0.0/0` and target as the ID of the IGW you attached earlier (`igw-0f9e2d33d2c7fc115`).
6. Save changes:

![Edit Routes](images/editRoutes.png)

![Route Saved](images/editRouteForPrivateIGW.png)

7. Now we need to associate public subnets to the Route Table: as the public subnets need internet access, associate the subnets to the created Route Table.
8. Select the Route Table, choose **Subnet Associations**, and click on **Edit subnet associations**:

![Edit Subnet Associations](images/editSubnetAssossiations.png)

![Select Subnet Associations](images/editSubnetAssossiations2.png)

![Private Subnet Association](images/editSubnetAssossiationsForPrivate.png)

![Subnet Associations Updated](images/EditingSubnetAssosiations.png)

![Confirmed Subnet Associations](images/EditingSubnetAssosiations2.png)

9. **Review and Confirm:**
   - Double-check that the IGW is attached to the VPC and the route table for public subnets has the necessary route to the IGW.
   - Confirm that the route table is associated with the public subnet you want to have internet access.

---

### Next Step Is to Implement Network Security

#### Create Security Groups:

1. Go back to the VPC Dashboard and click on **"Security Groups"** in the left sidebar.
2. Click on **"Create security group."**
3. Provide a name (`Two-Tier-Project-SecGroup`) and description (`Allow HTTP & SSH Access`) for the security group.

![Create Security Group](images/CreateSecGroup.png)

4. Define or edit inbound rules for the security group, specifying the allowed traffic types (`HTTP` TCP 80 and `SSH` TCP 22) and sources/destinations (`0.0.0.0/0`), and click **Create**:

![Security Group Inbound Rules](images/CreateSecGroup2.png)

![Security Group Created](images/security.png)

---

#### Now Let’s Create Network Access Control Lists (NACLs):

1. In the VPC Dashboard, click on **"Network ACLs"** in the left sidebar.
2. Click on **"Create network ACL."**

![Network ACLs Dashboard](images/CreateNACL.png)

3. Provide a name for the NACL (`Two-Tier-Project-NACL`) and associate it with your VPC (`two-tier-project-vpc`):

![Create Network ACL](images/CreateNACL2.png)

4. Once created, we need to edit inbound rules as per the image below to allow traffic into our VPC (`Rule 100`, `All traffic`, Source `0.0.0.0/0`, `Allow`):

![Edit NACL Inbound Rules](images/CreateNACL3.png)

5. **Now Let’s Apply NACLs and Security Groups to Subnets:**
   - Associate the NACLs and Security Groups with the appropriate subnets.
   - In the VPC Dashboard, click on **"Subnets"** in the left sidebar.
   - Select a subnet, go to the **"Network ACL"** tab, and associate the relevant NACL.
   - After completing this step, you should have a VPC with properly configured public and private subnets, an attached Internet Gateway (IGW), and updated route tables. The network should follow best practices, providing secure and scalable infrastructure.

---

## Step 2 (Compute): Launching and Configuring a Linux EC2 Instance in Our VPC

1. Click on the **"Services"** dropdown in the top left corner and select **"EC2"** under the **"Compute"** section:

![EC2 Service](images/ec2.png)

2. Click on the **"Instances"** link in the EC2 Dashboard and press the **"Launch Instance"** button.
3. Name the instance we are going to create (`TwoTierProjectInstance`).
4. Select **Amazon Linux 2023 AMI** (or Amazon Linux 2 AMI) and **Instance type** `t3.micro` (Free tier eligible):

![Launch Instance AMI and Type](images/CreateInstance.png)

> **Note:** Always ensure that the selected AMI aligns with your specific application or system requirements.
>
> - **AMI (Amazon Machine Image):** A pre-configured template that contains the necessary information to launch an instance, including the operating system, application server, and any additional software needed to deploy an application.
> - **Instance Type (`t3.micro`):** Refers to the configuration and specifications of the virtual machine you'll deploy in AWS, offering a balance of compute, memory, and network resources suitable for various workloads.

5. **Create a Key Pair:**
   - Select **"Create a new key pair"** in Key pair (login).
   - Enter a name for the key pair (`Project-Two-Tier-key_pair`).
   - Download the key pair file (`.pem`) and keep it secure.

![Create Key Pair](images/key-pair.png)

6. **Configure Network Settings:**
   - Use an existing VPC (`two-tier-project-vpc`), ensuring it's connected to a public subnet (`Two-Tier-Project-Public-Subnet`).
   - Enable **"Auto-assign public IP"** to ensure the instance is accessible over the internet.
   - Select existing security group (`Two-Tier-Project-SecGroup`).

![EC2 Network Settings](images/netSettings.png)

7. And here is our instance running:

![EC2 Instance Running](images/ourInstance.png)

---

### SSH Connection and Troubleshooting Outbound NACL Rules

1. Select your EC2 instance: click on the checkbox next to your EC2 instance to select it.
2. Click on the **"Connect"** button located at the top of the EC2 Dashboard:

![Connect to Instance Screen](images/Connect2.png)

3. **Troubleshooting Connection Failure (Stateless NACL Outbound Rules):**
   For the first few times I could **NOT** connect due to incomplete tutorial steps. Inspecting the entire configuration revealed a problem with the **Network ACL outbound rules**:
   - In the **Network ACLs** menu, make sure `Two-Tier-Project-NACL` is selected.
   - Click on the **Outbound rules** tab at the bottom.
   - Click the **Edit outbound rules** button on the right.
   - Click **Add new rule** and configure it exactly like this:
     - **Rule number:** `100` _(ensures it is read before the `_` deny rule)\*
     - **Type:** `All traffic`
     - **Protocol:** `All`
     - **Port range:** `All`
     - **Destination:** `0.0.0.0/0`
     - **Allow/Deny:** Select `Allow`
   - Click **Save changes**.

4. And here we go—connected via EC2 Instance Connect / SSH:

![Connected to Amazon Linux 2023](images/1.png)

---

## Step 3: Installing WordPress App onto Our Instance

Once we've successfully launched and connected to our Linux EC2 instance, the next step involves:

- Installing and configuring a WordPress application on the Amazon Linux EC2 instance.
- Verifying that the WordPress site is accessible and fully functional from the internet.

1. **Update System Packages:**
   ```bash
   sudo yum update
   ```

![System Update Output](images/update.png)

2. **Install Apache Web Server:**
   ```bash
   sudo yum install httpd -y
   ```

![Apache Installation Output](images/Apache.png)

3. **Start the Apache Service and Check Status:**
   ```bash
   sudo systemctl start httpd
   sudo systemctl status httpd
   ```

![Apache Service Running](images/start.png)

4. **Verify Apache HTTPD Through the Browser:**
   - Obtain the public IPv4 address of your EC2 instance:

![Copy Public IPv4 Address](images/ipAddress.png)

- Open your web browser, enter the EC2 instance's public IP address into the address bar (`http://100.24.119.9`), and press **Enter** to load the page:

The appearance of the Apache test page confirms the successful deployment of Apache HTTPD on your EC2 instance.

5. **Install Updated Apache, MariaDB, and PHP:**

   ```bash
   sudo dnf install -y httpd mariadb105-server php php-mysqlnd
   ```

6. **Start and Enable Services on Boot:**

   ```bash
   sudo systemctl start httpd
   sudo systemctl enable httpd
   sudo systemctl start mariadb
   sudo systemctl enable mariadb
   ```

7. **Secure Our Database:**

   ```bash
   sudo mysql_secure_installation
   ```

8. **Package Conflict Troubleshooting (`mysql80-community-client` vs. `mariadb105`):**
   Running `sudo dnf install -y mysql80-community-client` produced a package conflict with `mariadb105`:

   Keeping Amazon Linux 2023's native `mariadb105` client/server avoided the `/usr/bin/mysql` file conflict.

9. **Download and Set Up WordPress:**
   - Navigate to the web directory and download/extract WordPress:
     ```bash
     cd /var/www/html/
     sudo wget https://wordpress.org
     sudo tar -xzvf latest.tar.gz
     ```
   - Navigate into the WordPress directory, create `wp-config.php`, and set ownership/permissions:
     ```bash
     cd wordpress
     sudo cp wp-config-sample.php wp-config.php
     sudo chown -R apache:apache /var/www/html/wordpress
     sudo chmod -R 755 /var/www/html/wordpress
     ```

---

## Step 4: Create WordPress Database (Amazon RDS) & Complete Setup

1. Before creating the database, navigate to the left navigation pane of the **RDS Dashboard** and check **Subnet groups**:

![RDS Subnet Groups](images/WPSubGroup.png)

2. Navigate to the **RDS Console** and click **Create database**. Under **Engine options**, choose **MySQL**:

![Choose MySQL Engine](images/DB.png)

3. Select **Easy create** and the **Free tier** (`db.t4g.micro`) template:

![Select Free Tier RDS Template](images/DB2.png)

4. In the **Settings** section:
   - Enter `wordpress` as the **DB instance identifier**.
   - Set your desired **Master username** (`Wednesday`).
   - Define a secure **Master password** and confirm it:

![Configure RDS Identifier and Credentials](images/db3.png)

5. In **Set up EC2 connection / Connectivity**:
   - Select **Connect to an EC2 compute resource** and choose `TwoTierProjectInstance` inside `two-tier-project-vpc` with **Public access** set to **No**.
   - Click **Create database**:

---

### Configure WordPress Installation and Connect It to the Database

1. **Set MySQL Environment Variable (replace with your RDS endpoint):**

   ```bash
   export MYSQL_HOST=enter-your-endpoint
   ```

2. **Connect to the WordPress Database:**

   ```bash
   mysql --user=<master-username> --password=<master-password> wordpress
   ```

3. **Create New Database User and Grant Permissions:**

   ```sql
   CREATE USER 'wordpress'@'localhost' IDENTIFIED BY 'wordpress-pass';
   GRANT ALL PRIVILEGES ON wordpress.* TO wordpress;
   FLUSH PRIVILEGES;
   ```

4. **Edit `wp-config.php`:**

   ```bash
   sudo vi wp-config.php
   ```

   Update the database settings inside `wp-config.php`:
   - `database_name_here` -> `'wordpress'`
   - `username_here` -> `'wordpress'`
   - `password_here` -> `'wordpress-pass'`
   - `localhost` -> your RDS endpoint
   - Optionally add at the end of the file:
     ```php
     define( 'W3TC_CONFIG_DATABASE', true );
     ```

5. **Copy WordPress Files to `/var/www/html` and Restart Services:**

   ```bash
   sudo yum install php-xml -y
   cd ..
   sudo cp -r wordpress/* /var/www/html
   sudo chown -R apache:apache /var/www/html
   sudo systemctl start httpd.service
   sudo systemctl enable httpd.service
   sudo systemctl restart php-fpm
   ```

6. **Install WordPress Through the Browser:**
   - Open `http://<ec2-instance-public-ip>/wp-admin/install.php`, select your language, and click **Continue**:

![WordPress Language Selection](images/WP.png)

- Complete the WordPress setup by providing **Site Title** (`Two-Tier-Project`), **Username** (`Admin`), **Password**, and **Email**, then click **Install WordPress**:

![WordPress Site Setup Form](images/wp2.png)

- WordPress installation success screen:

![WordPress Installation Success](images/success.png)

- Log in with your admin credentials:

![WordPress Login Screen](images/Success2.png)

- And here is our WordPress dashboard running live:

---

## Summary & Engineering Lessons Learned

In this way, I completed the challenge to deploy a two-tier WordPress application across a custom VPC, public EC2 web tier, and private RDS MySQL database tier. Because the original course tutorial used outdated Amazon Linux 2 commands and omitted stateless NACL outbound rules, I debugged the NACL return-traffic block and updated the LAMP/WordPress setup to modern Amazon Linux 2023 (`dnf` + `mariadb105` + `php-mysqlnd` + `systemd`) commands to get the full application running live.
