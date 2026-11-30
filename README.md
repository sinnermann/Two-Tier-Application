# 🏗️ Two-Tier Web Application on AWS (Custom VPC + EC2 WordPress + RDS MySQL)

👉 **[Click here to view the full Step-by-Step AWS Console Walkthrough & Screenshots](WALKTHROUGH.md)**

A complete two-tier cloud architecture built manually in AWS (`us-east-1`), featuring a custom isolated **Amazon VPC** (`10.0.0.0/16`) with public and private subnets, **Internet Gateway**, custom **Route Tables**, **Security Groups**, **Network ACLs (NACLs)**, an **Amazon EC2 (Amazon Linux 2023)** web tier running **Apache + PHP + WordPress**, and a private **Amazon RDS (MySQL)** database tier.

---

## 🏗️ Architecture Overview

1. **Network Layer (`Amazon VPC`):**
   - Custom VPC (`two-tier-project-vpc` — `10.0.0.0/16`) segmented into a **Public Subnet** (`10.0.0.0/24`) for the web server and a **Private Subnet** (`10.0.1.0/24`) for database isolation.
   - **Internet Gateway (`Two-Tier-Project-IGW`)** attached to the VPC with a `0.0.0.0/0` route configured on the public route table.
   - Dual-layer network security using stateful **Security Groups** (`HTTP` port `80` and `SSH` port `22`) and stateless **Network ACLs (`Two-Tier-Project-NACL`)** with explicit inbound and outbound rules.
2. **Web / Application Tier (`Amazon EC2`):**
   - `t3.micro` instance (`TwoTierProjectInstance`) running **Amazon Linux 2023** inside the public subnet with a public IPv4 address.
   - Hosts **Apache (`httpd`)**, **PHP (`php-mysqlnd`, `php-xml`)**, and **WordPress** configured via `wp-config.php`.
3. **Database Tier (`Amazon RDS`):**
   - Managed **MySQL Community (`db.t4g.micro`, Free Tier)** database instance (`wordpress`) deployed in the same VPC with **Public access disabled (`No`)**, connected securely to the EC2 web tier.

---

## 🛠️ Troubleshooting & Engineering Lessons Learned

During this build, several outdated tutorial instructions caused real-world failures that required hands-on debugging:

### 1. Stateless NACL Outbound Rule Blocking EC2 SSH / Instance Connect

- **Issue:** Initial attempts to connect to the EC2 instance timed out even though the Security Group allowed SSH (`port 22`) and the NACL had an inbound `Allow` rule. Because **Network ACLs are stateless**, return traffic was blocked by the default `*` outbound deny rule.
- **Fix:** Added an explicit **Outbound Rule (`Rule 100` — `All traffic`, `0.0.0.0/0`, `Allow`)** on `Two-Tier-Project-NACL` so return traffic could leave the subnet cleanly.

### 2. Amazon Linux 2023 Package Conflicts (`mysql80-community-client` vs. `mariadb105`)

- **Issue:** Following legacy Amazon Linux 2 commands to install `mysql80-community-client` after installing `mariadb105-server` caused a `Transaction test error: file /usr/bin/mysql conflicts with file from package mariadb105`.
- **Fix:** Used Amazon Linux 2023's native `dnf` packages (`httpd`, `mariadb105-server`, `php`, `php-mysqlnd`, `php-xml`) without conflicting third-party MySQL community RPMs.

### 3. Modernizing Outdated Linux Service & WordPress Deployment Commands

- **Issue:** Legacy tutorial commands for starting PHP/Apache and configuring WordPress permissions failed on Amazon Linux 2023.
- **Fix:** Configured `systemd` services (`systemctl start/enable httpd`, `mariadb`, `php-fpm`), applied proper `apache:apache` ownership (`755` permissions) on `/var/www/html`, and wired `wp-config.php` directly to the RDS MySQL endpoint.

---

## 📂 Repository Structure

```text
├── README.md          # Project overview, architecture & troubleshooting lessons learned
├── WALKTHROUGH.md     # Complete step-by-step AWS Management Console build guide with screenshots
└── images/            # Console & terminal screenshots from every build, debug & verification stage
```
