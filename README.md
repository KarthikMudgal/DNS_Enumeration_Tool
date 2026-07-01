# DNS Enumeration Tool

A simple Python-based DNS Enumeration Tool for performing basic DNS reconnaissance and subdomain enumeration.

---

## Features

### DNS Enumeration (`dns_enum.py`)
- Retrieves **A** records
- Retrieves **AAAA** records
- Retrieves **CNAME** records
- Retrieves **MX** records
- Retrieves **TXT** records
- Retrieves **SOA** records

### Subdomain Enumeration (`subdomain_enum.py`)
- Enumerates subdomains using a custom wordlist
- Uses multithreading for faster scanning
- Identifies reachable subdomains
- Saves discovered subdomains to a text file

---

---

## Requirements

- Python 3.x

### Install Dependencies

```bash
pip install dnspython requests
```

---

## Usage

### 1. DNS Enumeration

Edit the target domain in `dns_enum.py`:

```python
target_domain = "example.com"
```

Run the script:

```bash
python dns_enum.py
```

---

### 2. Subdomain Enumeration

Edit the target domain in `subdomain_enum.py`:

```python
domain = "example.com"
```

Ensure that a file named `subdomains.txt` exists in the project directory containing the list of subdomains to test.

Run the script:

```bash
python subdomain_enum.py
```

The discovered subdomains will be saved in:

```
discovered_subdomains.txt
```

---

## Example Output

### DNS Enumeration

```text
A records for example.com
93.184.216.34

MX records for example.com
10 mail.example.com
```

### Subdomain Enumeration

```text
[+] Discovered subdomain: http://mail.example.com
[+] Discovered subdomain: http://blog.example.com
```

