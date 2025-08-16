S.I.M.L — Socks Integrated Machine Learning

S.I.M.L (pronounced “sim-ell”) is an air-gapped, portable analysis pipeline that helps network & system analysts triage PCAP and Windows EVTX artifacts quickly and consistently.
It wraps Zeek/Suricata (via your existing siml runner) and Chainsaw + Sigma for EVTX, then produces a concise PDF plus a CSV appendix of detections.

Attribution: Built for the community by Nico “Socks” Smith.
Project home: https://github.com/773-process-312

✨ What you get

One command to run an investigation: simlctl run /srv/inbox/<case>

EVTX → Sigma detections via Chainsaw, robustly parsed even with varying JSON shapes

Optional appendix PDF merged into the main report (report_plus.pdf)

Triage-ready CSV with: time, host, channel, EventID, RecordID, Subject/Target identities, rule title, level, MITRE tags

Air-gapped friendly: no network calls; works entirely on a Rocky Linux 9 VM

Guardrails: 1 GB intake cap for PCAPs unless you supply a BPF filter

🧱 Default layout
/srv
├─ inbox/                 # you stage inputs here: /srv/inbox/<case>/{*.pcap,*.evtx}
├─ work/                  # per-run outputs: /srv/work/<case>-<timestamp>/
│  ├─ report.pdf
│  ├─ report_plus.pdf     # (merged if PyPDF2 present)
│  └─ chainsaw/
│     ├─ chainsaw.json
│     ├─ chainsaw_hits.csv
│     └─ chainsaw_hits.html
└─ content/active/sigma/  # your Sigma rules + mapping (you provide these)

🛠️ Requirements

Rocky Linux 9 (or similar)

Python 3.9+

Your existing siml runner (wraps Zeek/Suricata/etc.)

Chainsaw in PATH (or symlink it):

sudo ln -sf /srv/bin/chainsaw /usr/local/bin/chainsaw


Optional (for appendix/merge):

# appendix rendering
sudo pip3 install --upgrade weasyprint
# merge PDFs into report_plus.pdf
sudo pip3 install --upgrade PyPDF2


If your environment uses sudo with a restricted secure_path, make sure /usr/local/bin is included or call with absolute paths (see Troubleshooting).

📦 Install the controller

simlctl is a single file placed in /usr/local/bin.

# copy the script into place (from this repo)
sudo install -m 0755 simlctl /usr/local/bin/simlctl

# normalize line endings if the file ever touched Windows
sudo sed -i 's/\r$//' /usr/local/bin/simlctl

# Python 3.9 compatibility (already in the script, but verify):
head -2 /usr/local/bin/simlctl
# -> #!/usr/bin/env python3
# -> from __future__ import annotations

🧭 Quick start

Show menu (branding + usage):

simlctl        # or: simlctl menu


Credits and environment check:

simlctl about

A) EVTX-only case
# Stage EVTX files into a case
simlctl intake --case siml-evtx1 /path/to/*.evtx

# Run full pipeline (SIML -> Chainsaw -> summarize -> append)
simlctl run /srv/inbox/siml-evtx1

B) PCAP-only case
# (Guard) Rejects PCAP > 1 GB unless you provide --bpf or --allow-big
simlctl intake --case plant01 --bpf 'host 10.0.0.5 or port 3389' /path/to/plant01.pcap
simlctl run /srv/inbox/plant01

C) PCAP + EVTX together
simlctl intake --case incident42 /cases/incident42.pcap /cases/logs/*.evtx
simlctl run /srv/inbox/incident42

Force full Suricata rules (slower)
simlctl run --full-rules /srv/inbox/incident42

Wipe artifacts
# remove one case
sudo simlctl wipe --case siml-evtx1

# show what would be deleted
sudo simlctl wipe --case plant01 --dry-run

# delete runs older than 14 days
sudo simlctl wipe --older-than 14

# nuke everything (prompts "DELETE ALL")
sudo simlctl wipe --all

📑 Outputs to review
RUN=$(ls -dt /srv/work/<case>-* | head -1)
ls -lh "$RUN/report.pdf" "$RUN/report_plus.pdf" \
       "$RUN/chainsaw/chainsaw_hits.csv" "$RUN/chainsaw/chainsaw.json"

# quick glance at detections
head -2 "$RUN/chainsaw/chainsaw_hits.csv"


chainsaw_hits.csv columns:

time, host, channel, event_id, record_id, subject_sid, subject_name, target_account, target_sid, rule_title, sigma_id, level, mitre

🧠 Sigma content & mapping

Point simlctl (via Chainsaw) at your Sigma tree and mapping:

/srv/content/active/sigma/
├─ sigmahq/rules/...
└─ mappings/sigma-event-logs-all.yml


You can add your own rules (e.g., rules/windows/security/custom_*.yml).
If you need a guaranteed “always-hit” for smoke tests, include a tiny rule for EventID 4794 (DSRM password change).

⚙️ Performance tips

4 vCPU / 16–32 GB RAM works; prefer BPF on large PCAPs to keep runs < 5 minutes:

simlctl intake --case plant01 --bpf 'host 192.0.2.10 or port 3389' plant01.pcap


Keep EVTX small and focused per case; large EVTX sets still parse quickly via Chainsaw, but reporting stays snappier with fewer files.

Appendix generation uses WeasyPrint; if you don’t need PDF merge, you can skip PyPDF2—HTML/CSV are still produced.

🧰 Troubleshooting

from: command not found / Python file runs as shell
→ The script had Windows CRLF line endings or a missing shebang.

sudo sed -i 's/\r$//' /usr/local/bin/simlctl
head -1 /usr/local/bin/simlctl  # should be #!/usr/bin/env python3


sudo simlctl not found / behaves differently than non-sudo
→ sudo often has a restricted secure_path excluding /usr/local/bin.

Fix one of:

# call absolutely
sudo /usr/local/bin/simlctl about

# OR add to secure_path
sudo visudo
# Defaults secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"

# OR symlink
sudo ln -sf /usr/local/bin/simlctl /usr/bin/simlctl


No appendix in report_plus.pdf
→ Install WeasyPrint (appendix creation) and PyPDF2 (merge):

sudo pip3 install --upgrade weasyprint PyPDF2


CSV has only a header row
→ No Sigma detections were produced for the EVTX. Keep a small known-good EVTX + a simple rule (e.g., EventID 4794) for health checks.

🔒 Security posture

Designed for air-gapped use; no network access required

Writes only within /srv/inbox and /srv/work

simlctl wipe removes case data from those locations (never touches /srv/content rules)

🧩 Roadmap / ideas

simlctl selftest (baked-in tiny EVTX + rule): one-shot health check

Stage timing metrics per stage (Zeek/Suricata/Chainsaw/Appendix) to a run_metrics.csv

FastAPI micro-UI for drop-upload and result download (still air-gapped)

Pluggable enrichment (ATT&CK mapping summaries, asset context)

Have you considered: pinning a Python venv in your OVA with WeasyPrint + PyPDF2 preinstalled, and adding a nightly cron to prune work/ older than N days?

🙌 Credits

Concept & engineering: Nico “Socks” Smith

Controller & summarizer: mini-AI engineering assist

Thanks to the authors of Sigma rules and the Chainsaw EVTX tool
