### browser not trusting your self-signed cert — that’s why you get net::ERR_CERT_AUTHORITY_INVALID in React.
``` java script
Trust your cert (recommended for HTTPS dev)

Take your generated server.cert.

Import it into your OS/browser trust store:

Windows: Run certmgr.msc → Import into Trusted Root Certification Authorities.

Mac: Use Keychain Access, drag the cert into System → Certificates, set Always Trust.

Linux: Copy to /usr/local/share/ca-certificates/ → run sudo update-ca-certificates.

Restart your browser.

Now React requests to https://localhost/... will succeed.
```