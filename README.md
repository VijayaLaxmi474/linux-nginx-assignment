# Linux & Nginx Assignment

## Student Details

* **Name:** BOINI VIJAYA LAXMI
* **College:** Kakatiya Institute of Technology & Science, Warangal
* **Branch:** Electronics and Communication Engineering (ECE)
* **Email:** [boinivijayalaxmi6@gmail.com](mailto:boinivijayalaxmi6@gmail.com)

---

# Environment Used

This assignment was completed on a **local Ubuntu Linux machine** because AWS credentials were not available during the assignment.

---

# Linux Commands Used

## Update Packages

```bash
sudo apt update
```

## Install Nginx

```bash
sudo apt install nginx -y
```

## Check Nginx Version

```bash
nginx -v
```

## Check Nginx Status

```bash
sudo systemctl status nginx
```

## Restart Nginx

```bash
sudo systemctl restart nginx
```

## Reload Nginx

```bash
sudo systemctl reload nginx
```

## Check Disk Usage

```bash
df -h
```

## Check Memory Usage

```bash
free -h
```

## Check Running Processes

```bash
ps aux
```

---

# Website Access

The website can be accessed locally using:

```
http://localhost
```

---

# AWS EC2 Deployment (If AWS Credentials Were Available)

If AWS credentials had been available, I would have deployed the same website on an Amazon EC2 Ubuntu instance using the following steps:

### 1. Launch an EC2 Instance

* Log in to the AWS Management Console.
* Launch an Ubuntu Server EC2 instance.
* Create or select an existing key pair.
* Configure the Security Group to allow:

  * SSH (Port 22)
  * HTTP (Port 80)

### 2. Connect to the EC2 Instance

```bash
ssh -i my-key.pem ubuntu@<EC2-Public-IP>
```

### 3. Update Packages

```bash
sudo apt update
```

### 4. Install Nginx

```bash
sudo apt install nginx -y
```

### 5. Verify Nginx

```bash
sudo systemctl status nginx
```

### 6. Upload Website Files

```bash
sudo cp index.html /var/www/html/
```

or clone the GitHub repository:

```bash
git clone https://github.com/<VijayaLaxmi474>/linux-nginx-assignment.git
sudo cp linux-nginx-assignment/index.html /var/www/html/
```

### 7. Reload Nginx

```bash
sudo systemctl reload nginx
```

### 8. Access the Website

Open a browser and visit:

```
http://<EC2-Public-IP>
```

The custom HTML page would then be accessible over the internet.

---

# Repository Contents

* `index.html` – Custom HTML webpage
* `README.md` – Assignment documentation and commands used

---

# Conclusion

The assignment was successfully completed on a local Ubuntu Linux environment. If AWS credentials become available, the same deployment process can be followed on an Amazon EC2 instance using the steps described above.
