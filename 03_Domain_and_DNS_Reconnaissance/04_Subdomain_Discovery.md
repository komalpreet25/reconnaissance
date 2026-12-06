# Subdomain Discovery

## 1. Introduction

Subdomain Discovery is an important activity in cybersecurity reconnaissance. It involves identifying subdomains associated with a main domain.

Organizations often use multiple subdomains to manage different applications, services, environments, and infrastructure.

For example, a company may use:

```text
example.com
www.example.com
mail.example.com
dev.example.com
api.example.com
```

Each subdomain may point to a different server, application, or service.

During cybersecurity training, understanding subdomain discovery helps build knowledge of an organization's external attack surface and how security professionals identify internet-facing assets.

Subdomain discovery is commonly used in:

- Web application penetration testing
- External attack surface assessment
- Bug bounty reconnaissance
- OSINT investigations
- Infrastructure security assessments

> **Important:** Only perform active subdomain discovery against domains you own or have explicit permission to assess. Use passive sources responsibly and follow applicable program rules.

---

## 2. What Is a Subdomain?

A subdomain is an additional part of a main domain that is placed before the registered domain name.

Consider this example:

```text
www.example.com
```

Its components are:

| Component | Meaning |
|---|---|
| www | Subdomain |
| example | Domain name |
| .com | Top-level domain (TLD) |

Another example:

```text
api.example.com
```

Here, `api` is the subdomain, while `example.com` is the main domain.

### Common Subdomain Examples

| Subdomain | Common Purpose |
|---|---|
| www.example.com | Main website |
| mail.example.com | Email services |
| api.example.com | Application programming interface |
| dev.example.com | Development environment |
| test.example.com | Testing environment |
| admin.example.com | Administrative interface |
| blog.example.com | Blog or publishing platform |
| vpn.example.com | VPN-related services |
| staging.example.com | Pre-production environment |
| support.example.com | Customer support |

These are common naming patterns. The actual purpose of a hostname must be verified rather than assumed.

---

## 3. Why Is Subdomain Discovery Important?

Subdomain discovery helps security professionals understand the different services and applications associated with an organization's domain.

### Main Objectives

1. **Attack Surface Discovery:** Identify internet-facing hostnames and services.
2. **Asset Identification:** Discover applications and infrastructure associated with a domain.
3. **Security Assessment:** Identify assets that may require further security testing.
4. **Technology Identification:** Understand technologies used by different web applications.
5. **Misconfiguration Detection:** Investigate potentially exposed or incorrectly configured services.
6. **Scope Understanding:** Build a clearer picture of the authorized testing environment.

### Example Scenario

Suppose an organization owns:

```text
example.com
```

During authorized reconnaissance, the following subdomains are discovered:

```text
www.example.com
api.example.com
dev.example.com
mail.example.com
staging.example.com
```

These hostnames may represent different parts of the organization's infrastructure.

A security tester can document the discovered assets and determine which ones are included in the assessment scope.

**Discovery does not automatically mean vulnerability.** Each asset must be verified and assessed separately.

---

## 4. Types of Subdomain Discovery

There are several approaches to discovering subdomains.

### 4.1 Passive Subdomain Discovery

Passive subdomain discovery uses publicly available information to identify subdomains without directly probing the target's infrastructure for each possible hostname.

Common information sources include:

- Certificate Transparency logs
- Search engines
- Public DNS datasets
- Internet asset search engines
- Publicly available OSINT platforms
- Historical DNS information

**Advantages:**

- Usually generates fewer direct requests to target infrastructure.
- Can identify hostnames that are not immediately visible on the main website.
- Useful during the initial reconnaissance phase.

**Limitations:**

- Results may be outdated.
- Some subdomains may not appear in public sources.
- Discovered hostnames may no longer resolve.

### 4.2 Active Subdomain Discovery

Active discovery involves sending DNS queries or other permitted requests to identify possible subdomains.

Common methods include:

- DNS brute-force enumeration
- DNS resolution checks
- Wordlist-based discovery
- Permitted DNS reconnaissance

**Advantages:**

- Can discover hostnames not listed in passive sources.
- Allows direct verification of DNS responses.
- Can provide useful information about current DNS configurations.

**Limitations:**

- Generates network traffic.
- May be recorded in DNS logs.
- Can be affected by rate limits.
- Requires explicit authorization and scope control.

### Comparison

| Feature | Passive Discovery | Active Discovery |
|---|---|---|
| Method | Uses existing public data | Sends DNS queries or requests |
| Target interaction | Usually limited | Direct interaction |
| Traffic generation | Generally low | Can be higher |
| Detection | Usually less visible to target infrastructure | May be logged |
| Results | Depends on public sources | Depends on DNS responses and testing method |
| Example | Certificate Transparency search | DNS brute-force enumeration |

---

## 5. Common Subdomain Discovery Techniques

### 5.1 Search Engine Discovery

Search engines can reveal publicly indexed subdomains.

Example search query:

```text
site:example.com
```

This searches for indexed pages associated with the specified domain.

You can also try:

```text
site:example.com -www
```

This excludes results containing the specified term in the search query context, although it does not guarantee a complete list of subdomains.

### 5.2 Certificate Transparency Logs

Certificate Transparency (CT) is a system that provides publicly accessible logs of issued TLS certificates.

Certificates may contain domain names and subdomains.

For example, a certificate may include:

```text
www.example.com
api.example.com
mail.example.com
```

A useful public resource is:

[crt.sh - Certificate Transparency Search](https://crt.sh/)

Example search:

```text
%.example.com
```

This can help locate certificate records associated with subdomains of the example domain.

**Important:** A hostname appearing in a certificate does not prove that the hostname is currently active or accessible.

### 5.3 DNS Brute-Force Discovery

DNS brute-force discovery uses a wordlist containing common hostname names.

Example wordlist:

```text
www
mail
ftp
admin
dev
test
api
vpn
staging
portal
```

The discovery tool combines these entries with a domain and checks the resulting hostnames.

For example:

```text
www.example.com
mail.example.com
dev.example.com
api.example.com
```

This technique is useful for authorized testing but should be performed carefully to avoid unnecessary DNS traffic.

### 5.4 Public OSINT Sources

Some tools collect subdomain information from multiple public sources.

Examples include:

- Subfinder
- Amass
- TheHarvester
- SecurityTrails
- VirusTotal
- Censys

The availability of results depends on the source, account access, and data coverage.

### 5.5 Historical DNS Data

Historical DNS services may provide records of hostnames and IP addresses observed in the past.

This can help identify:

- Previously used subdomains
- Changes in hosting infrastructure
- Old DNS records
- Potentially outdated assets

Historical information should always be validated before being treated as current.

---

## 6. Important Subdomain Discovery Tools

| Tool | Main Purpose | Discovery Approach |
|---|---|---|
| Subfinder | Subdomain discovery using public sources | Primarily passive |
| Amass | Attack surface mapping and subdomain discovery | Passive and active capabilities |
| TheHarvester | Collects publicly available information | Primarily passive |
| DNSenum | DNS enumeration and hostname discovery | Active capabilities |
| DNSrecon | DNS reconnaissance | Passive and active capabilities |
| Fierce | DNS reconnaissance and subdomain discovery | Active capabilities |
| Gobuster | Directory, file, and DNS discovery modes | Active |
| crt.sh | Searches Certificate Transparency records | Passive source |

---

## 7. Subfinder

### What Is Subfinder?

Subfinder is an open-source tool developed by ProjectDiscovery. It is designed to discover subdomains using passive online sources.

It is commonly used during the reconnaissance phase of security assessments.

### Check Installation

```bash
subfinder -version
```

### Display Help

```bash
subfinder -h
```

### Basic Syntax

```bash
subfinder -d <authorized-domain>
```

Example using the documentation domain:

```bash
subfinder -d example.com
```

### Save Results to a File

```bash
subfinder -d example.com -o subdomains.txt
```

The `-o` option specifies an output file.

### Important Options

| Option | Purpose |
|---|---|
| `-d` | Specifies a domain |
| `-dL` | Reads domains from a file |
| `-o` | Saves output to a file |
| `-silent` | Displays results without additional status information |
| `-all` | Uses all available sources supported by the tool |
| `-h` | Displays help information |

Subfinder's results depend on the configured and available data sources.

Official documentation:

[ProjectDiscovery - Subfinder](https://docs.projectdiscovery.io/opensource/subfinder/overview)

---

## 8. Amass

### What Is Amass?

Amass is an open-source tool used for external attack surface mapping and network asset discovery.

It can help identify subdomains and relationships between internet-facing assets.

### Display Help

```bash
amass -h
```

### Passive Enumeration

```bash
amass enum -passive -d example.com
```

This requests passive enumeration for the specified domain.

### Save Results

```bash
amass enum -passive -d example.com -o amass-results.txt
```

### Important Options

| Option | Purpose |
|---|---|
| `enum` | Starts the enumeration function |
| `-d` | Specifies the domain |
| `-passive` | Uses passive enumeration |
| `-o` | Saves results to a file |
| `-h` | Displays help |

Amass also supports active techniques. These should only be used when they are explicitly permitted by the assessment scope.

Official documentation:

[OWASP Amass](https://owasp.org/www-project-amass/)

---

## 9. TheHarvester

### What Is TheHarvester?

TheHarvester is an OSINT tool used to collect publicly available information about domains.

Depending on the configured sources, it can identify:

- Email addresses
- Subdomains
- Hostnames
- Publicly indexed information

### Display Help

```bash
theHarvester -h
```

### Basic Syntax

```bash
theHarvester -d example.com -b crtsh
```

Here:

- `-d` specifies the domain.
- `-b` specifies the data source.

Available sources depend on the installed version and configuration.

Official repository:

[TheHarvester - GitHub](https://github.com/laramies/theHarvester)

---

## 10. Gobuster DNS Mode

### What Is Gobuster?

Gobuster is a command-line tool used for discovering directories, files, DNS subdomains, and virtual hosts.

Its DNS mode can perform wordlist-based subdomain discovery.

### Display Help

```bash
gobuster dns --help
```

### Basic Syntax

```bash
gobuster dns -d <authorized-domain> -w <wordlist>
```

Example using a locally available wordlist:

```bash
gobuster dns -d example.com -w /path/to/wordlist.txt
```

The command tests possible subdomain names from the wordlist.

**Note:** This is an active discovery technique. Use it only within an explicitly authorized scope and with appropriate rate limits.

Official documentation:

[GitHub - Gobuster](https://github.com/OJ/gobuster)

---

## 11. Subdomain Discovery Workflow

A structured workflow helps organize the discovery process.

### Step 1: Define the Target

Identify the domain that is included in the authorized assessment.

Example:

```text
example.com
```

### Step 2: Collect Passive Information

Use public sources to identify previously observed subdomains.

Examples:

- crt.sh
- Subfinder
- TheHarvester
- Public DNS datasets

### Step 3: Perform Authorized Active Discovery

If permitted, use DNS enumeration tools and approved wordlists to identify additional hostnames.

### Step 4: Combine Results

Collect the results from different sources into a single file.

Example:

```bash
cat source1.txt source2.txt source3.txt > all_subdomains.txt
```

### Step 5: Remove Duplicate Entries

Use:

```bash
sort -u all_subdomains.txt -o unique_subdomains.txt
```

This sorts the entries and removes duplicates.

### Step 6: Validate DNS Resolution

Use a DNS lookup utility to check whether discovered hostnames resolve.

Example:

```bash
dig www.example.com
```

For a list of hostnames, use an approved DNS validation tool or a script configured with appropriate limits.

### Step 7: Organize the Results

Classify the discovered hostnames by their apparent purpose, DNS records, and validation status.

### Step 8: Document Findings

Record:

- Subdomain
- Discovery source
- DNS response
- Associated IP address, if returned
- Date of discovery
- Validation status
- Assessment scope

---

## 12. Understanding Subdomain Discovery Results

Not every discovered hostname is an active or vulnerable asset.

Consider this illustrative result:

```text
www.example.com
api.example.com
dev.example.com
mail.example.com
old.example.com
```

These results should be investigated carefully.

| Hostname | Possible Purpose | Validation |
|---|---|---|
| www.example.com | Main website | Check DNS and HTTP response |
| api.example.com | API service | Check DNS and authorized service availability |
| dev.example.com | Development environment | Verify current DNS and scope |
| mail.example.com | Mail infrastructure | Check MX or A records as appropriate |
| old.example.com | Possibly an older asset | Verify whether it still resolves |

The hostname alone does not establish the actual service or security status.

### Important Terms

**Discovered:** A hostname was found through a source or enumeration tool.

**Resolved:** A DNS query returned a usable DNS answer.

**Live:** A service or host responded to an appropriate validation check.

**In Scope:** The asset is included in the authorized assessment.

These terms should not be treated as interchangeable.

---

## 13. Common Subdomain Security Risks

Subdomain discovery can help identify assets that require further security review.

Potential issues include:

### 13.1 Exposed Development Environments

Development or testing environments may contain weaker security controls than production systems.

### 13.2 Forgotten Subdomains

Old hostnames may remain in DNS after the related service has been discontinued.

### 13.3 Subdomain Takeover Risk

A subdomain takeover may occur when a DNS record points to an external service that is no longer configured to serve the intended resource.

A dangling DNS record alone does not prove that takeover is possible. The condition must be validated carefully.

### 13.4 Unintended Public Exposure

A subdomain may expose an application or service that was not intended to be publicly accessible.

### 13.5 Misconfigured DNS Records

Incorrect DNS configurations may reveal infrastructure details or create service availability and security problems.

All suspected findings require verification before being reported as vulnerabilities.

---

## 14. Common Mistakes During Subdomain Discovery

1. Assuming that every discovered hostname is currently active.
2. Treating passive discovery results as verified assets.
3. Ignoring duplicate subdomains from different sources.
4. Using outdated wordlists.
5. Sending excessive DNS queries.
6. Forgetting to check the authorized scope.
7. Assuming a development subdomain is automatically vulnerable.
8. Reporting a possible subdomain takeover without validation.
9. Ignoring the source and discovery date of each result.
10. Confusing subdomain discovery with directory discovery.

---

## 15. Best Practices

- Start with passive discovery where appropriate.
- Use multiple reliable sources to improve coverage.
- Remove duplicate results before analysis.
- Validate DNS resolution separately.
- Record where each hostname was discovered.
- Keep historical and current results separate.
- Follow program-specific scope restrictions.
- Apply suitable query limits during active discovery.
- Do not access or test discovered systems without authorization.
- Document findings accurately and avoid unsupported vulnerability claims.

---

## 16. Practical Lab: Subdomain Discovery

### Lab Objective

Understand how subdomains can be discovered using publicly available information and basic DNS lookup commands.

### Requirements

- Kali Linux or another Linux distribution
- Internet connection
- `dig` utility
- Subfinder (optional)
- A domain that you own or are explicitly authorized to assess

### Task 1: Check DNS Information

```bash
dig example.com A
```

**Question:** Which DNS record type is being queried?

### Task 2: Identify Nameservers

```bash
dig example.com NS
```

**Question:** What information do NS records provide?

### Task 3: Search Certificate Transparency Records

Open:

[https://crt.sh/](https://crt.sh/)

Search for:

```text
%.example.com
```

**Question:** Can Certificate Transparency records help identify subdomains?

### Task 4: Explore Subfinder

```bash
subfinder -d example.com
```

**Question:** What type of information does Subfinder collect?

### Task 5: Save Results

```bash
subfinder -d example.com -o subdomains.txt
```

**Question:** What is the purpose of the `-o` option?

### Task 6: Remove Duplicates

```bash
sort -u subdomains.txt -o unique_subdomains.txt
```

**Question:** Why is removing duplicate entries useful?

### Lab Learning Outcome

After completing this lab, I should be able to:

- Explain what a subdomain is.
- Understand passive and active discovery.
- Identify common subdomain discovery sources.
- Use basic Subfinder commands.
- Understand how to validate DNS information.
- Organize and document discovery results.

The example domain is used for learning command syntax. Actual discovery exercises should use an authorized lab or domain.

---

## 17. Key Takeaways

- A subdomain is an additional hostname associated with a main domain.
- Subdomain discovery helps identify an organization's external assets.
- Passive discovery uses public information sources.
- Active discovery sends DNS queries or other permitted requests.
- Certificate Transparency logs can reveal hostnames included in issued certificates.
- Subfinder, Amass, TheHarvester, and Gobuster are useful discovery tools.
- DNS resolution should be checked separately from initial discovery.
- A discovered subdomain is not automatically a vulnerability.
- Authorization and scope are essential throughout reconnaissance.

---

## 18. Interview Questions and Answers

**Q1. What is subdomain discovery?**

Subdomain discovery is the process of identifying additional hostnames associated with a main domain.

**Q2. What is the difference between a domain and a subdomain?**

A domain is the registered name, while a subdomain is an additional hostname placed before that domain.

**Q3. Why is subdomain discovery important in penetration testing?**

It helps identify additional internet-facing assets that may be included in an authorized security assessment.

**Q4. What is passive subdomain discovery?**

It is the process of finding subdomains through existing public information sources without directly probing the target infrastructure for each possible hostname.

**Q5. What is active subdomain discovery?**

It involves sending DNS queries or other permitted requests to identify possible subdomains.

**Q6. What is Certificate Transparency?**

Certificate Transparency is a system that maintains publicly accessible logs of issued TLS certificates.

**Q7. What is Subfinder?**

Subfinder is an open-source tool from ProjectDiscovery that discovers subdomains primarily through passive online sources.

**Q8. What is Amass?**

Amass is an open-source tool used for attack surface mapping and subdomain discovery.

**Q9. What is DNS brute-force enumeration?**

It is a technique that tests possible hostname combinations using a wordlist to identify subdomains.

**Q10. What is the purpose of Gobuster DNS mode?**

It performs wordlist-based DNS subdomain discovery.

**Q11. Does finding a subdomain mean it is vulnerable?**

No. Discovery only identifies a possible asset. Further authorized validation and security testing are required.

**Q12. What is a subdomain takeover?**

It is a security issue that can occur when a subdomain points to an external service that is no longer configured to serve the intended resource, potentially allowing another party to claim it.

**Q13. Why should duplicate subdomains be removed?**

Removing duplicates makes the results easier to analyze and helps avoid repeated validation work.

**Q14. What is the difference between discovered and resolved subdomains?**

A discovered subdomain is identified through a source or tool. A resolved subdomain has returned a usable DNS answer during a lookup.

**Q15. Which tool is commonly used for passive subdomain discovery?**

Subfinder is commonly used for passive subdomain discovery.

---

## 19. References and Learning Resources

- [ProjectDiscovery - Subfinder Documentation](https://docs.projectdiscovery.io/opensource/subfinder/overview)
- [OWASP Amass Project](https://owasp.org/www-project-amass/)
- [Certificate Transparency - crt.sh](https://crt.sh/)
- [TheHarvester - GitHub](https://github.com/laramies/theHarvester)
- [Gobuster - GitHub](https://github.com/OJ/gobuster)
- [Cloudflare - What Is a Subdomain?](https://www.cloudflare.com/learning/dns/glossary/what-is-a-subdomain/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

## 20. Learning Note

During my cybersecurity training, I learned how subdomain discovery helps identify additional hostnames associated with a domain.

I explored the difference between passive and active discovery, Certificate Transparency logs, DNS brute-force concepts, and tools such as Subfinder, Amass, TheHarvester, and Gobuster.

I also learned that discovered subdomains need to be validated before they are treated as active assets or potential security findings.

This document is part of my ongoing cybersecurity learning and practical training notes.

**Learning | Practicing | Improving**
