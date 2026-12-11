# Machine Name - Corridor

**Difficulty:** Easy | **OS:** Linux 

## Challenge

The Corridor machine had a IP *10.49.178.225* and had Port *80* open. In this challenge we have to find the flag and tryhackme only disclosed that this challenge contains IDOR vulnerability.

## Findings
#### 1.Added the IP to /etc/hosts and opened the HTTP webpage in browser and found door links which contained numbers.
<img width="1613" height="827" alt="Screenshot_20261210_004436" src="https://github.com/user-attachments/assets/8753a098-874f-4955-8116-73603ec21c85" />

#### 2.Inspected the URL and observed that the directory string was a MD5 hash by length and format. 
##### Determined the string was MD5 hash only by length which was 32 characters, characters contained 0-9 and a-z strings only and format was hexadecimal.
<img width="1176" height="801" alt="Screenshot_20261210_004503" src="https://github.com/user-attachments/assets/fb5c6c00-98c8-4fab-8072-8fcc2fc7a8a8" />

#### 3.Opened the page source and copied the 13 hashes present and cracked those hashes with John and found the results were simple numbers from 1 to 13.
<img width="1875" height="731" alt="Screenshot_20261210_004549" src="https://github.com/user-attachments/assets/db9cc2e6-3504-40c4-8c58-47d9da24b2c9" />

<img width="1744" height="539" alt="Screenshot_20261210_005718" src="https://github.com/user-attachments/assets/9edff46e-183a-43d2-a69e-adce9892a7e9" />

#### 4.In webpage replaced the hashes with numbers form 1 to 13 but could not find anything.

#### 5.Then inspected for some time and tried the MD5 hash of number 0 in the URL and found the flag.
<img width="598" height="80" alt="Screenshot_20261210_010622" src="https://github.com/user-attachments/assets/eecd05d7-f1dc-42a8-a0c8-1394b9ac0c60" />

<img width="1459" height="669" alt="Screenshot_20261210_010931" src="https://github.com/user-attachments/assets/b86f1d17-1da4-4cf1-aa18-f620f2ff9974" />

#### 6. Completed the challenge
<img width="1212" height="730" alt="Screenshot_20261210_011123" src="https://github.com/user-attachments/assets/75ffebbc-d852-4384-a4ce-0ee08d487080" />

## Conclusion(Why This Happened)
The website had doors which was identified by Directory hash in URL. Why this happened was that the developer has created URL's like http://<IP or doamin>/Hash and thought nobody would guess the URL because it looks random. 

But Attackers can actually guess the possibilities like what happened in Corridor machine, and this is called *predictable identifier generation*.

So A developer cannot secure a private resource merely by making its URL difficult to guess. Even if URL contains a hash, the application must check weather the user has permission to access that resource.
