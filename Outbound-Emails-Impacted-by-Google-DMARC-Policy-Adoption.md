[![Packagist Version](https://img.shields.io/packagist/v/jv-conseil/dkim-php-mail-signature?color=orange)](https://packagist.org/packages/jv-conseil/dkim-php-mail-signature)
[![Donate with PayPal](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=P3DGL6EANDY96&source=url)
[![License BSD 3-Clause](https://img.shields.io/badge/License-BSD%203--Clause-blue.svg)](LICENSE)
[![Follow JV conseil – Internet Consulting on Twitter](https://img.shields.io/twitter/follow/JVconseil.svg?style=social&logo=twitter)](https://twitter.com/JVconseil)

Google has announced that they will implement a strict email authentication Domain-based Message Authentication, Reporting & Conformance (DMARC) policy in June 2016. 

This policy advises DMARC-compliant email servers to reject emails with @gmail.com in the “from” address, when such emails do not originate from Google’s mail servers.

Impacted emails include those sent from your Servers where the “from” address displays your organization’s @gmail.com address, but the email originates from our mail servers.

This is also true for G suite with your domain name... You may see this line in your email headers:
```
dkim=neutral (body hash did not verify) header.i=@gmail.com header.s=gmail header.b=PltdaBWt;
```