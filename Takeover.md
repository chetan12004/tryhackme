# Machine Name - TakeOver

**Difficulty:** Easy | **OS:** Linux 

## Challenge
The TakeOver machine had a Futurevera.thm website that believes the future is in space. They will do a lot of research and write blogs about it and they were also helping the students with space questions but now they are rebuilding their support.

But recently blackhat hackers approached them saying they could takeover and asking for big ransom. So I was assigned to find what they could takeover.

Website is https://futurevera.thm
10.49.162.201

**So basically I just had to find the flag to complete this machine.**

## Findings
### 1.Open Ports
<img width="1189" height="372" alt="Screenshot_20261207_030234" src="https://github.com/user-attachments/assets/d69a2196-ee53-4c8c-adea-bf925a3a89d7" />

### 2. Added the doamin and IP to /etc/hosts and opened the website
<img width="1483" height="786" alt="Screenshot_20261207_022130" src="https://github.com/user-attachments/assets/9de823a7-2d37-4ed8-aec4-274d5ce788d8" />

### 3. Used curl to determine the Content-Length of the website that will help in finding the subdomains of the website.
<img width="816" height="367" alt="Screenshot_20261207_031002" src="https://github.com/user-attachments/assets/3f2b20fc-18ee-46ba-a9d5-eadc0beb7591" />

### 4. Fuzzed the domain and found two subdoamins called support and blog
<img width="1677" height="520" alt="Screenshot_20261207_031305" src="https://github.com/user-attachments/assets/663812af-8110-443e-ba31-abd70dd09d9c" />

### 5. Added the subdoamins to /etc/hosts and observed the websites to find entry points 
<img width="1595" height="827" alt="Screenshot_20261207_034938" src="https://github.com/user-attachments/assets/cfb53636-3bb2-48e5-9e7a-05436c944a15" />

<img width="1453" height="736" alt="Screenshot_20261207_034917" src="https://github.com/user-attachments/assets/e71c9e09-0b74-4e55-b215-75cfb43c8235" />

### 6. And observed the support.takeover.thm was redirecting to takeover.thm webpage whenever I change the URL from HTTPS to HTTP
<img width="1482" height="141" alt="Screenshot_20261207_035034" src="https://github.com/user-attachments/assets/b91cfcd3-c7b7-4c6f-8c2c-07d6e1cf89b8" />

### 7. Beacuse of the redirection I inspected everything on support subdomain and finally found a hidden DNS Name in the SSL/TLS Certificate
<img width="1200" height="738" alt="Screenshot_20261207_034222" src="https://github.com/user-attachments/assets/687e0604-c7ff-43c3-924a-7ff7e23b5d32" />

<img width="936" height="646" alt="Screenshot_20261207_034241" src="https://github.com/user-attachments/assets/226eb2b4-38bd-4210-8b9c-76948140890c" />

### 8. And Added the DNS name to /etc/hosts and tried to access the website 
<img width="1763" height="228" alt="Screenshot_20261207_034439" src="https://github.com/user-attachments/assets/b2eb385e-600e-458e-93af-e5e07b5067cd" />

### 9. When tried to access the hidden DNS , was redirected to AWS URL and the URL contained the flag.
<img width="1179" height="679" alt="Screenshot_20261207_034547" src="https://github.com/user-attachments/assets/41f8b409-9635-47c5-929d-9c73c6e7e80a" />

<img width="1077" height="706" alt="Screenshot_20261207_035159" src="https://github.com/user-attachments/assets/508ab782-782b-45e1-862a-d2a243e9ceab" />

## Conclusion (Why this Happens)
The website uses an SSL/TLS certificate to establish a secure HTTPS connection.That certificate contains information such as: 
- Who the certificate was issued to
- Which domain names it is valid for.
- Which Certificate Authority issued it.
- Its validity period.

The important field for this room is **SAN(Subject Alternative Name)** also shown as DNS name in the certificate.
The hidden domain which could not be found is magically present in the Certifiacte.

The certificate revealed the hidden subdomains. why this may happen is, instead of giving unique certificate for each domain or subdomains , the company will assign same certificate for multiple subdomains and this is normal. But sometimes developers include the secret information in the certificate like hostname or secret subdoamin in this machine.

This Infomration gathering may help to find the actual misconfigurations.
