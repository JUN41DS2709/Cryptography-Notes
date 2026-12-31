# Introduction to Cryptography

Cryptography, also called cryptology, is the practice of using mathematics and algorithms to secure communication and protect information.

Its ultimate purpose is to ensure that information remains secure and accessible only to intended parties. It uses mathematical techniques and algorithms to transform information into an unreadable format so that unauthorized parties cannot understand it.

Even if someone intercepts the data, they should not be able to read or modify it without authorization.

Cryptography primarily helps protect the **confidentiality and integrity** of data.

- **Confidentiality:** Keeps data hidden from unauthorized individuals.
- **Integrity:** Protects data from unauthorized modification or tampering.

## Key Points

- Ensures secure communication.
- Uses mathematics and algorithms to protect information.
- Protects data in transit from unauthorized third parties.
- Helps maintain the CIA triad (Confidentiality, Integrity, and Availability).

## Uses of Cryptography

1. **Logging into TryHackMe:** When you log in to TryHackMe, HTTPS uses cryptographic protocols to protect your credentials while they are transmitted to the server, preventing attackers from easily reading them by snooping on your connection.

2. **Connecting over SSH:** When you connect over SSH, your SSH client and the server establish an encrypted connection so that unauthorized parties cannot easily eavesdrop on your session.

3. **Online Banking:** When you conduct online banking, your browser verifies the remote server's TLS certificate to help confirm that you are communicating with your bank's legitimate server and not an attacker.

4. **Downloading Files:** When you download a file, how do you verify that it has not been corrupted or modified? Cryptography provides a solution through **hash functions**, which generate a hash value that can be compared with the original file's hash to check its integrity.

## About PCI DSS

Consider a company that wants to handle credit card information and process related transactions.

When handling payment card information, the company must follow the **Payment Card Industry Data Security Standard (PCI DSS)**.

PCI DSS establishes security requirements for protecting payment card data during storage, processing, and transmission.

For example, payment card data must be protected in the following states:

- **Data at Rest:** Data stored in databases, servers, or other storage systems.
- **Data in Transit (Data in Motion):** Data being transmitted across networks.

Cryptography plays an important role in protecting sensitive payment card information in both situations.

Reference: [PCI DSS for Large Organizations](https://www.pcisecuritystandards.org/documents/PCI_DSS_for_Large_Organizations_v1.pdf)

## About HIPAA, HITECH, GDPR, and DPA

Handling medical records and other sensitive personal information also requires compliance with applicable laws and regulations.

Unlike payment card security, healthcare data protection requirements vary depending on the country and jurisdiction.

Examples of relevant laws and regulations include:

- **HIPAA (Health Insurance Portability and Accountability Act):** A US law that establishes requirements for protecting sensitive healthcare information.
- **HITECH (Health Information Technology for Economic and Clinical Health Act):** A US law that strengthens the protection and security of electronic health information and supports the adoption of health information technology.
- **GDPR (General Data Protection Regulation):** A European Union regulation that establishes requirements for processing and protecting personal data.
- **DPA (Data Protection Act):** UK legislation governing the processing and protection of personal data.

Although this list is not exhaustive, it demonstrates the legal requirements that healthcare providers and organizations must consider when handling sensitive information.

These laws and regulations highlight why cryptography is essential for protecting sensitive data. It is often implemented behind the scenes, allowing users to benefit from security without needing to interact directly with cryptographic mechanisms.
