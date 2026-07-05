# Portfolio Site — Setup Guide

A single self-contained `index.html` (no build step, no framework, no dependencies besides Google Fonts), plus `resume.pdf`. Deploy anywhere that serves static files.

This version is populated with Shravan Molugu's real experience — Wells Fargo and OMES engagements, actual metrics (60% onboarding reduction, $35K/yr savings, 99.99% uptime), real GitHub/LinkedIn/email. No certifications section (none currently held) and no visa/status line (kept off the public site per request).

## Still open / worth revisiting later

- **Postmortems section** is currently an honest "coming soon" empty state — no fabricated blog posts. Once you write a real technical write-up, find the `EDIT ME` comment above it in `index.html` and swap in real entries.
- **Deployment cards** link to no external repo ("Enterprise engagement — proprietary codebase") since this is real employer work, not open source. If you build any personal projects from the roadmap below and open-source them, add a "Source" link back in.
- **Certifications section** was removed entirely rather than left empty. If you pick up GCP Professional Cloud DevOps Engineer, CKA, or Terraform Associate, it's worth re-adding.

## 1. Customize further (search for "EDIT ME" comments in index.html)

## 2. Deploy on GitHub Pages (free, ~5 minutes)

```bash
# create a repo named exactly yourusername.github.io
git init
git add index.html resume.pdf
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/yourusername/yourusername.github.io.git
git push -u origin main
```

Then in the repo: **Settings → Pages → Deploy from branch → main → / (root)**. Your site goes live at `https://yourusername.github.io` within a few minutes.

(Alternative one-click options: drag the folder into [Vercel](https://vercel.com) or [Netlify](https://netlify.com) — both host static HTML for free with a custom domain option.)

## 3. Project build roadmap (fills in the 6 placeholder cards)

Each project is scoped to be buildable solo, mostly on free-tier cloud credits, and to individually demonstrate a different slice of your target stack. Build in this order — each one reuses skills from the last:

1. **Self-Healing GKE Platform** — GKE cluster + Terraform for provisioning + Prometheus/Grafana for metrics + ArgoCD watching a Rollout resource that auto-reverts on error-rate breach. *Proves: Kubernetes, GitOps, SRE/observability.*
2. **Zero-Trust IaC Landing Zone** — Terraform module(s) that stand up a GCP project with least-privilege IAM, VPC Service Controls, and org policy constraints from a single `apply`. *Proves: IaC, cloud security.*
3. **MLOps Pipeline on Vertex AI** — Vertex AI Pipelines (or Kubeflow) orchestrated by Cloud Composer: train → evaluate → register → deploy to an endpoint, triggered by a CI/CD merge. *Proves: MLOps, Python, GCP AI stack.*
4. **FinOps Cost Anomaly Detector** — Python script/Cloud Function that reads GCP billing export data in BigQuery, flags anomalies, posts to Slack. *Proves: Python, cost governance, real production-support thinking.*
5. **Golden-Path Internal Developer Platform** — Backstage portal + a scaffolding template that provisions a repo, CI/CD pipeline, and a managed database via Crossplane. *Proves: platform engineering, the "internal developer platform" trend hiring managers specifically look for in 2026.*
6. **DevSecOps Reference Pipeline** — GitHub Actions pipeline with SAST + dependency + container image scanning (Trivy) gates before any environment promotion. *Proves: CI/CD depth, security-conscious delivery.*

### For every project, before calling it "done":
- Write a real README: problem → architecture (a diagram, even a simple one) → how to run it → what you'd improve with more time.
- Include one **measured outcome** — a before/after number, even an approximate one from your own testing. This is what actually gets read; recruiters spend seconds per repo.
- Don't copy a tutorial 1:1 — add one deliberate twist (a different failure mode you handle, a different trigger condition, a constraint the tutorial didn't have). Recruiters can tell the difference between an original build and a copied one, and a portfolio of tutorial clones performs worse than an empty one.
