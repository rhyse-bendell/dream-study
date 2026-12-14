# DreamLab

A lightweight, offline-capable browser diary for a prospective longitudinal study of sleep, dream recall and dream phenomenology. Protocol v1.0 uses separate participant-night records, standardized evening and morning questionnaires, optional narratives and camera observations, revision history and research exports.

## Run

Download `index.html` and open it in a modern browser, or serve the repository root with `python -m http.server 8000` and visit `http://localhost:8000`. No build or dependencies required.

For mobile access via GitHub Pages, open repository Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save. The expected URL after deployment is https://rhyse-bendell.github.io/dream-study/.

## Daily procedure

1. Choose participant R or J and the date the sleep session began.
2. Complete Before bed; save the entry.
3. On waking, independently record recall and any narrative before discussing dreams or reviewing footage. Complete Morning report and save.
4. Append optional observations, camera events, experiments and reflections as separate notes. Describe observable behavior rather than infer sleep stage.
5. Export a full JSON backup regularly; use CSVs for analysis and Copy for ChatGPT for discussion.

Unknown, not applicable, zero and unrecorded are distinct. No recalled experience does not establish absence of dreaming. The custom dream questionnaire is exploratory, not a validated scale. Keep the protocol version stable during collection and document changes.

## Privacy and storage

This public repository contains application code only. Participant labels are generic. Never commit participant records, recordings, bedroom footage, transcripts, backups or sensitive notes. The app stores entries in browser localStorage, not GitHub; localStorage is not encrypted or protected by an app login. Devices, browsers and origins have separate stores. Export before switching from a local file to a hosted page, clearing browsing data or changing devices; import backups as appropriate. Keep backups in a private, access-controlled location outside this repository. There is no server-side data collection or automatic sync. Obtain both participants' consent for any recordings, review, retention or sharing; either may exclude private material. Do not upload intimate footage to this repository.

## Research limitations

Two participants in a shared environment constitute an exploratory dyadic case study. Self-reports and camera observations do not verify sleep stages or establish the presence or absence of subjective experience. Obtain institutional guidance before formal human-subjects research where applicable.
