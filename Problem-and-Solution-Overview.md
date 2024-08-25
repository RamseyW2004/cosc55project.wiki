### Problem
Many organizations are prone to spoofing attacks, where an attacker will make a replica of an existing service or page and pretend to be the real thing. For example, an attacker might mike a replica of a small web forum, and then post links on the real web forum leading users to their fake. From there, the attacker could steal a user's login info and other personal information. The attacker could embed scripts in their fake-site and compromise a entire organization's security.

Thus the problem comes down to _authentication_. How can an organization be sure that a website is really theirs? How do we confirm the identity of a host?

### Solution
This is where a PKI comes in. A PKI (Public Key Infrastructure) is a system to deploy and revoke digital certificates. A digital certificate is a file which contains information from a recognized CA (Certificate Authority) about the holder's identity. This includes their name, organization, and importantly, public key, which is used to encrypt their messages and ensure the integrity and authenticity of the message. (For more detail about PKI, check out our [References](https://github.com/RamseyW2004/cosc55project/wiki/References) page.)

### Our approach