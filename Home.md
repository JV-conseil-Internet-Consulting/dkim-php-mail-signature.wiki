# Outbound Emails Impacted by Google DMARC Policy Adoption

Google has announced that they will implement a strict email authentication Domain-based Message Authentication, Reporting & Conformance (DMARC) policy in June 2016. 

This policy advises DMARC-compliant email servers to reject emails with @gmail.com in the “from” address, when such emails do not originate from Google’s mail servers.

Impacted emails include those sent from your Servers where the “from” address displays your organization’s @gmail.com address, but the email originates from our mail servers.

This is also true for G suite with your domain name... You may see this line in your email headers:
```
dkim=neutral (body hash did not verify) header.i=@gmail.com header.s=gmail header.b=PltdaBWt;
```