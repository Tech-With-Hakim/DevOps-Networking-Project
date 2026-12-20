
# Troubleshooting Guide

---

## Overview

When going through the Networking Project I ran into a plethora of errors and issues along the way. This is a runbook that accounts for every technical issue I encountered, as well as the answers to them. It will also help anyone trying to mirror my project to troubleshoot and identify issues quicker.

---

## Issue 1: Domain Resolution Unsuccessful Due to Record

When configuring my domain record, when asked for a host name, which is the name being queried, I added a random name. When I searched for my website I was met with errors and DNS resolution was unsuccessful.

![alt text](<Screenshot 2026-12-19 135938-2.png>)

---

## Solution 1: Domain Resolution Successful Due to Record Change

The reason this occurred is because I didn't use the root domain, which was the custom domain I registered. The root domain can be represented by an `@`. With the alternative name, the reason this didn't work was because when DNS tried to resolve it, it couldn't find the name as it didn't exist. This is an A record, which maps a name to the EC2 public IPv4 address. As the name didn't exist, it couldn't map it.

![alt text](<Screenshot 2026-12-19 140058-3.png>)


To test this, I ran `dig` on the customised domain name, and when I got a response I knew DNS resolution was successful.

![alt text](<Screenshot 2026-12-20 132735-4.png>)

However, you could use a CNAME record instead of an A record, which allows multiple domain names to map to a single IP address using aliases. The multiple names do not all map to the IP address directly, but rather to the main customised domain. You could do this if you wanted multiple names to resolve successfully.

---

## Issue 2: Permission Denied on Private Key When Establishing an SSH Connection

When I launched the EC2 instance and connected to it, I tried to SSH into it after changing the permissions with `chmod 400` so that only I could read the key, as otherwise everyone can read it and you won't be allowed to SSH into the instance. Afterwards, I tried to SSH into the instance with the `.pem` file and was faced with permission denied.

![alt text](<Screenshot 2026-12-19 140329-2.png>)

After reading why I received permission denied, I realised the issue was bad permissions, as private key files are not supposed to be readable or accessible by others. I thought to myself, "I changed the permissions for the file with `chmod`, so why is it telling me I have configured bad permissions?" I then found out the reason was that I had saved the file in the `/mnt` directory on the Windows files, so when I tried to save the permission bits, they would not save on the Linux side but would instead try to save on the Windows side.

---

## Solution 2: Establishing the SSH Connection with the EC2 Instance

To save the permission bits, I copied the `.pem` file from the Windows files to the Linux side. Because it was saved on the Linux side in a hidden `.ssh` folder, it was able to save the permission bits, which were configured so that only I could access and read the `.pem` file. Only then was I able to successfully SSH into the instance.

![alt text](<Screenshot 2026-12-19 142110-5.png>)

As you can see on the screenshot, the copied `.pem` file's permission bits are 400, while the original file's were 755, which means everyone can read and execute it, which is what we don't want. Once I had access to the instance, I was in full control and was able to install and start the web server, Nginx.

---

## Troubleshooting 1: Testing DNS Resolution with `dig`

I wanted to test locally whether my website would allow DNS resolution on my machine before testing on the browser. I used `dig` as well as `dig +short` (which just shows the IP address for the domain name, with no extra info).

The reason I used `dig` over other testing tools such as `nslookup` was because `dig` allowed me to view everything, such as the full record information as well as how long it took to resolve. `dig` tends to be the go-to for most people, being one of the stronger troubleshooting tools.

![alt text](<Screenshot 2026-12-20 132803-2.png>)
![alt text](<Screenshot 2026-12-20 132735-5.png>)

---

## Troubleshooting 2: Testing Connectivity with `curl`

Again, I wanted to test the connectivity of the website, this time using `curl`. This sends an HTTP request to the web server, in this case Nginx, which sends back an HTML file that our browser renders for us. `curl` then gives a status code letting us know if the website is reachable and able to establish communication with the website's web server.

![alt text](<Screenshot 2026-12-20 132932-2.png>)

After running `curl -I`, it returned a status code of 200, letting me know the website is reachable and the web server can establish communication via HTTP requests. This is useful as we can get the status code only, rather than the web server sending us the full HTML file to render.

---

## Conclusion

In the end, I was able to successfully establish a secure SSH connection to my AWS EC2 instance, configure the correct DNS record settings allowing DNS resolution to be successful, and test reachability and connectivity to the website from my local machine with `curl` and `dig`.

This has boosted my troubleshooting knowledge, as it has given me actionable steps for when I next run into these issues in future projects, as well as giving others who try this project a clear-cut runbook to help solve these issues and complete the project themselves.