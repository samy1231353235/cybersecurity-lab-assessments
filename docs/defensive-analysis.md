# Detection and validation notes

- Integrity: compare hashes of synthetic source and reconstructed file. A matching hash demonstrates byte equality for the tested samples, not transport authentication.
- Confidentiality: compare packet metadata and payload visibility in the authorized lab.
- Detection: treat new destinations, atypical volumes and unusual protocols as investigation signals, not proof of compromise.
- Mitigation: restrict egress to approved services, use authenticated encryption, centralize audit logs, enforce least privilege and protect credentials.
- Limitations: localhost traffic did not traverse an enterprise firewall; proposed detection rules were not deployed; no production network was tested.