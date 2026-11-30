### Hi, I'm Ricardo Godinez

**DevOps & Infrastructure Engineer** in Fullerton, CA. Systems & Infrastructure Lead at Motivo.

I treat infrastructure as code: Terraform for machines, Ansible for hosts, Argo CD for Kubernetes, and GitHub Actions gating every change from dev to test to prod.

[ricardogodinez.com](https://ricardogodinez.com) · [Live homelab metrics](https://infrastructure.ricardogodinez.com) · [Godinez Technology Solutions](https://godineztech.com) · [LinkedIn](https://www.linkedin.com/in/ricardo-godinez/) · contact@ricardogodinez.com

---

#### Featured

**[k3s-gitops-homelab](https://github.com/r-godinez/k3s-gitops-homelab)**: one Git repo runs a two-site homelab, from bare metal to running apps.
Terraform builds the Proxmox guests, DNS and Tailscale ACLs. Ansible configures the hosts. Argo CD deploys to a 5-node k3s cluster. Pull requests run `terraform plan`. Merges apply. Every machine reports [live metrics](https://infrastructure.ricardogodinez.com) each minute.
`Terraform` `Ansible` `k3s` `Argo CD` `Proxmox` `Rocky Linux` `Tailscale` `Cloudflare` `Go`

**[godineztech.com](https://godineztech.com)**: business site on Cloudflare Workers with a hands-off pipeline.
Each push goes through type checks, npm audit, signature verification, Gitleaks and Semgrep, then a deploy, a smoke test of the live URL and its security headers, and automatic promotion from dev to test to prod.
`SvelteKit` `Cloudflare Workers` `GitHub Actions` `Gitleaks` `Semgrep`

#### In production

- Migrated 57 TB from Synology to QNAP, unattended
- Moved on-prem Docker apps to GCP Cloud Run
- Rolled out Entra ID / Intune Conditional Access and remote-access VPN for a small business
- Migrated Microsoft 365 infrastructure and automated on-prem SFTP to SharePoint

Write-ups are on the [blog](https://ricardogodinez.com/blog).

#### Studying for

RHCSA (Feb 2027) · RHCE (Apr 2027) · CompTIA Security+ · then Terraform Associate and CKA
