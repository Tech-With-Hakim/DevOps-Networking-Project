# Deployment Guide

This is a step-by-step guide on how to deploy a live website on AWS EC2 with Nginx as a web server, mapping the EC2 instance's public IPv4 address to a custom domain name and configuring a DNS record.

---

## Step 1: Buy a Domain on Cloudflare

- Go to Cloudflare Registrar
- Create and buy a custom domain name, which will cost between $5 and $10
- Additionally, you can use AWS Route 53 if you prefer to stay inside AWS

![alt text](<../Deployment-Troubleshooting-Screenshots/Screenshot 2026-12-19 135851.png>)

---

## Step 2: Launch an EC2 Instance

- If you haven't created an account, create an AWS account
- Navigate to the AWS EC2 Console and click Launch instance
- Pick t3.micro (free tier eligible)

![alt text](<../Deployment-Troubleshooting-Screenshots/Screenshot 2026-12-19 135730.png>)

- Create a `.pem` key, or select a pre-existing one if you have already created one. When downloaded, put it somewhere safe and accessible, as you only get it once from AWS

![alt text](<../Deployment-Troubleshooting-Screenshots/Screenshot 2026-12-19 135636.png>)

- Configure your security group rules. Set SSH traffic from your own IP, not anywhere, as anybody can SSH into your instance otherwise

![alt text](<../Deployment-Troubleshooting-Screenshots/Screenshot 2026-12-19 135705.png>)

- Once this is all done, launch the instance and wait until it's in a running state
- Once running, copy the IPv4 address, as you'll need it later to map to the domain record. To copy it, go to Instances → Instance summary and copy the public IPv4 address

---

## Step 3: Establish an SSH Connection to the EC2 Instance from Your Local Machine

If you have saved your `.pem` file in File Explorer (Windows), it may show permission denied when you try to save permission bits with `chmod 400`. Instead, try SSH-ing into the instance by saving the permission bits on the Linux side, in a hidden `.ssh` folder:

```bash
mkdir -p ~/.ssh
cp <path-to-key>/<key-name>.pem ~/.ssh/
chmod 400 ~/.ssh/<key-name>.pem
```

Then connect:

```bash
ssh -i ~/.ssh/<key-name>.pem <username>@<public-ip-or-dns>
```

Add your information and remove the `<` and `>`, otherwise this will not work, and you will be able to successfully connect to your instance.

![alt text](<../Deployment-Troubleshooting-Screenshots/Screenshot 2026-12-19 142110.png>)

---

## Step 4: Install and Start Nginx on the AWS EC2 Instance

When connected to the AWS EC2 instance, run this to install it:

```bash
sudo apt-get install nginx
```

![alt text](<../Deployment-Troubleshooting-Screenshots/Screenshot 2026-12-19 142553.png>)

To make sure it's running and has started, run:

```bash
sudo systemctl enable nginx
sudo systemctl start nginx
```

![alt text](<../Deployment-Troubleshooting-Screenshots/Screenshot 2026-12-19 142609.png>)

---

## Step 5: Create a Domain Record and Map It to Your AWS EC2 Public IPv4 Address

- Go to your Cloudflare domain and click Domain configuration, where you should see the records for your custom domain
- Click Create record and put in the correct information, such as the public IPv4 address we copied earlier
- For the name, which is translated to an IP address via DNS resolution, make sure you put the root name (`@`), otherwise it will not work, as the root domain is the custom domain we registered earlier

![alt text](<../Deployment-Troubleshooting-Screenshots/Screenshot 2026-12-19 140058.png>)

---

## Step 6: Test Reachability and Connectivity to Your Website on Your Local Machine

To test DNS resolution on your machine, run `dig +short` as well as dig  with your custom domain name. It queries your domain name for the IP address without directly communicating with the website.

```bash
dig +short <your-domain> , dig ( your domain )
```

![alt text](<../Deployment-Troubleshooting-Screenshots/Screenshot 2026-12-20 132735.png>)

![alt text](<../Deployment-Troubleshooting-Screenshots/Screenshot 2026-12-20 132803.png>)


To test HTTP/S connectivity, run the command below (use your own public IPv4 address, otherwise this will not work). It should respond with a status code of 200, showing the website is accessible.

```bash
curl -I http://<your-public-ipv4-address>
```

![alt text](<../Deployment-Troubleshooting-Screenshots/Screenshot 2026-12-20 132932.png>)

## Deployment Complete 🎉

You have now deployed your website on AWS EC2, with Nginx serving it live and a custom domain name mapped to it.

![alt text](<../Deployment-Troubleshooting-Screenshots/Screenshot 2026-12-19 142655.png>)

---

## Bonus: Customise Your Website

You can customise the frontend of the website to your liking by editing the HTML code which Nginx renders to your browser when it responds to your HTTP request. To do this, run:

```bash
sudo nano /var/www/html/index.html
```

Add your own HTML code to customise the web page. Now reload the web page and you should see your new customised web page.

![alt text](../Deployment-Troubleshooting-Screenshots/final-page.png.png)

---

## 🚀 Project Completed! 

Go through all the steps shown and you should have your own live website.
