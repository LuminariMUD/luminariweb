# Worker mTLS Public Certificates

`luminari-web-worker-current.pem` is the public half of the client identity
used by the production Cloudflare Worker. It is intentionally
tracked so the repository's scheduled security workflow can enforce 30-, 14-,
and 7-day expiry gates.

The matching private key is not stored here. It is restricted to the
Cloudflare Worker secret binding and the root-only production PKI backup. A
rotation must replace this public certificate in the same change that records
the new fingerprint and deployment evidence.

## Current identity

- Cloudflare certificate ID `17ead9da-4def-4723-b398-237732c5ab22`
- Subject `O=LuminariMUD, CN=luminari-web-worker-20261222-d`
- Serial `1004`
- Valid through 2027-03-22 18:51:03 UTC
- SHA-256 fingerprint
  `3E:C1:2F:84:CC:00:C6:C8:20:18:03:CD:2C:FB:77:DC:3E:F3:94:B9:E3:32:C9:E1:8A:C1:4A:52:6F:0D:EA:2E`

## Rotation evidence

On 2026-12-22, Worker version `9915099c-54eb-4550-b100-06ce579e07f9`
passed a WebSocket check on the custom domain before promotion to 100% of
traffic. Apache confirmed serial `1004` on two fresh production connections.

After the CRL refresh, Apache and stunnel rejected the previous production
certificate (`1002`) and the unused November certificate (`1003`). The
production Worker still received a valid gateway response.
