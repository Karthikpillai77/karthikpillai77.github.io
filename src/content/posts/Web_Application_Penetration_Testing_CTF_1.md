---
title: "Web Application Penetration Testing CTF 1"
published: 2026-12-17
description: "Web Application Penetration Testing CTF 1"
tags: [CTF, Pentest, Privilege Escalation]
category: CTF
---

Hey everyone! Welcome back to the twelfth walkthrough in my eJPT series...

**Objective for Flag 1:**

> *"Sometimes, important files are hidden in plain sight. Check the root ('/') directory for a file named 'flag.txt' that might hold the key to the first flag."*

**Step 1: Scanning** `target.ine.local` **with Nmap**

To map out the services running on `target.ine.local`, I started with a service version scan.

nmap -sV target.ine.local

**Flags Explained:**

- `-sV`**:** Service Version Detection

**Results:**

- **Port 80 (HTTP)**

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/93aa299a-6ce3-42fd-86fa-2248bf23ad27.png)

**Step 2: Exploiting Directory Traversal via the Web File Viewer**

Opening `target.ine.local` in Firefox revealed a web application called **CTF Challenge** featuring a File Viewer tool. Selecting `file3.txt` and clicking **View File** loaded the following URL.

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/89d75e26-1ed4-44b5-bfd3-8582c96ac8d7.png)

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/7a77492c-6f16-48fc-9721-8b8cdf47fea7.png)

<http://target.ine.local/view_file?file=file3.txt>

Because the application passes the filename directly into the `file=` URL parameter without proper filtering, it is vulnerable to **Directory Traversal**, a flaw that lets us use `../` sequences to step backward out of the web folder and read files anywhere on the system.

Since the prompt told us `flag.txt` was located in the root (`/`) directory, I modified the URL parameter to traverse up to the root folder.

<http://target.ine.local/view_file?file=../../flag.txt>

**Exploitation Results:**\
The File Viewer read `/flag.txt` directly from the root directory and displayed the first flag on screen:

FLAG1_5fefc654ac9c4fb994940166e44fec6b

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/d6072363-67ef-4efa-a72b-e6308339f6f2.png)

\

**Objective for Flag 2:**

> *"Explore the structure of the server's directories. Enumeration might reveal hidden treasures."*

**Step 1: Directory Enumeration with Gobuster**

Since the prompt hinted at exploring the server's directory structure, I used **Gobuster** a fast brute force tool used to discover hidden directories and files on web servers to scan [`http://target.ine.local`](http://target.ine.local).

gobuster dir -u <http://target.ine.local> -w /usr/share/wordlists/dirb/common.txt

**Flags Explained:**

- `dir`**:** Directory/file enumeration mode.
- `-u`**:** Target URL to scan
- `-w`**:** Path to the wordlist used for brute-forcing directory names

**Enumeration Results:**\
Gobuster uncovered several routes, including an interesting `/secured` directory.

`/about` ,`/login`,`/logout`,`/secured`

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/df1c9e09-43ce-4919-90a4-d9addd6b656b.png)

**Step 2: Inspecting** `/secured/` **and Retrieving Flag 2 with Curl**

To inspect the contents of `/secured/` along with the HTTP response headers, I used **cURL**.

curl -i <http://target.ine.local/secured/>

**Flags Explained:**

- `-i`**:** Include HTTP response headers in the output alongside the response body.

The server responded with a JSON array listing a single file: `["flag.txt"]`. I then requested `flag.txt` directly inside that directory.

curl -i <http://target.ine.local/secured/flag.txt>

**Retrieval Results:**\
The server returned the contents of `/secured/flag.txt` in plain text, revealing the second flag.

FLAG2_d07d82143cf74c80b789ee6c64e4e2c1

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/84584f09-e44c-4d80-adec-eae60836b7a2.png)

**Objective for Flag 3:**

> *"The login form seems a bit weak. Trying out different combinations might just reveal the next flag."*

**Step 1: Inspecting the Login Form at** `/login`

Navigating to [`http://target.ine.local/login`](http://target.ine.local/login) revealed a standard login page asking for a **Username** and **Password**.

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/d25513a4-61cf-42dc-bcd5-d981e82fe6ea.png)

Before running a brute force attack, I opened Firefox's **Inspector** to check how the form submits data. Looking at the HTML source, I found.

- **Form Action:** `/login`
- **HTTP Method:** `post`

* **Input Field Names:** `username` and `password`

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/dff1334e-8af1-4e8a-9e64-cc4020807754.png)

**Step 2: Brute-Forcing the Login Form with Hydra**

Since the prompt hinted at trying different username and password combinations, I used **Hydra** a fast online password cracking tool that supports brute forcing web login forms to attack the `/login` endpoint.

hydra -L /usr/share/seclists/Usernames/top-usernames-shortlist.txt\
\-P /root/Desktop/wordlists/100-common-passwords.txt\
\-t 4 -f target.ine.local http-post-form\
"/login:username=^USER^&password=^PASS^:F=Invalid username or password"

**Flags & Parameters Explained:**

- `-L`**:** Username Wordlist.
- `-P`**:** Password Wordlist.
- `-t 4`**:** Threads/Tasks. Runs 4 parallel login attempts at the same time to keep the scan fast without crashing the server.
- `-f`**:** Exit on First Hit. Stops Hydra immediately once a valid username/password pair is found.
- `http-post-form`**:** Specifies that Hydra should target an HTTP POST web form.
- `"/login:username=^USER^&password=^PASS^:F=Invalid username or password"`**:** Tells Hydra the target path (`/login`), the POST body format using Hydra's `^USER^` and `^PASS^` placeholders, and the failure string (`F=`) that indicates an unsuccessful login attempt.

**Brute-Force Results:**\
Hydra quickly identified a valid credential pair on port 80.

Valid Credentials: guest : butterfly1

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/7531abc1-6f9f-4540-9e09-997be6512472.png)

**Step 3: Logging In and Retrieving Flag 3**

I entered `guest` and `butterfly1` into the login form at [`http://target.ine.local/login`](http://target.ine.local/login) and clicked **Log In**.

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/1c748814-767f-4b6b-b56b-d7aba274174d.png)

**Exploitation Results.**

\
Logging in redirected me to the **User Profile** where the third flag was listed under **Secret String**.

FLAG3_296cc8277cae46bd88ec8b5987da33e3

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/66348927-73d4-4b01-b39d-cb67af9e50fa.png)

**Objective for Flag 4:**

> *"The login form behaves oddly with unexpected inputs. Think of injection techniques to access the 'admin' account and find the flag."*

**Step 1: Testing the Login Form for SQL Injection**

Since the prompt mentioned that the login form behaves oddly with unexpected inputs, I tested the **Username** field at [`http://target.ine.local/login`](http://target.ine.local/login) by adding a single quote (`'`) to `admin` (`admin'`) with a dummy password.

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/fd7caa07-0cb4-46ff-8072-caadcdc0d767.png)

Submitting this triggered a `500 Internal Server Error`, confirming that the single quote broke the backend SQL query and that the login form is vulnerable to **SQL Injection** a vulnerability where unsanitized user input manipulates database queries.

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/09b7c777-7634-4443-85e0-3fa23ca7655a.png)

**Step 2: Bypassing Authentication with a SQL Injection Payload**

To bypass the password check and log directly into the `admin` account, I entered the following SQL injection payload into the **Username** field (along with any random password).

admin' OR 1=1--

**Payload Explained:**

- `admin'`**:** Closes the string literal for the `admin` username in the backend SQL query.
- `OR 1=1`**:** Adds a condition that always evaluates to `true`, forcing the query to return the `admin` user record regardless of the password.
- `--`**:** A SQL comment sequence that tells the database to ignore the rest of the original query (including the password verification check).

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/a7adede9-753a-4247-b43f-bb845f371510.png)

**Exploitation Results:**

\
Clicking **Log In** successfully bypassed authentication and logged me into the **Admin Account** profile, revealing the fourth flag under **Secret String**.

FLAG4_5fe007627e1d403b8233f67780de60bc

![](https://cdn.hashnode.com/uploads/covers/6afe9176ea699cf3085ebd20/57ce4e49-10db-4938-9387-d49f9e7aab44.png)

Thanks for following along with this eJPT walkthrough.....

\
