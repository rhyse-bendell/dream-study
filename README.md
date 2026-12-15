# DreamLab

A lightweight, offline-capable browser diary for a prospective longitudinal study of sleep, dream recall and dream phenomenology. Protocol v1.0 uses separate participant-night records, standardized evening and morning questionnaires, optional narratives and camera observations, revision history and research exports.

## Run

Download `index.html` and open it in a modern browser, or serve the repository root with `python -m http.server 8000` and visit `http://localhost:8000`. No build or dependencies required.

For mobile access via GitHub Pages, open repository Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save. The expected URL after deployment is https://rhyse-bendell.github.io/dream-study/.

## Daily procedure (survey-first UI v1.1; protocol v1.0 unchanged)

1. Choose participant R or J and the date the sleep session began.
2. Complete Before bed; save the entry.
3. On waking, independently dictate any dream narrative in your private study chat before discussing dreams or reviewing footage. Complete Morning survey and save, including on nights with no recall.
4. Use Copy note header for ChatGPT to attach the selected night ID, participant and report timestamp to dictated narratives, camera observations, experiments and reflections. Optional in-app text fields remain available; do not enter narratives twice. Describe observable behavior rather than infer sleep stage. The daily progress indicators count saved core answers; structured supplementary questions are expanded by default. Morning opens by default before noon, evening afterward.
5. Export a full JSON backup regularly; use CSVs for analysis and Copy for ChatGPT for discussion.

Unknown, not applicable, zero and unrecorded are distinct. No recalled experience does not establish absence of dreaming. The custom dream questionnaire is exploratory, not a validated scale. Keep the protocol version stable during collection and document changes.

The UI update preserves the original questionnaire fields, scoring anchors, protocol version, storage key and export schema. Chat notes are not synchronized automatically; export or preserve them privately for later linkage by night ID and participant.

## Privacy and storage

This public repository contains application code only. Participant labels are generic. Never commit participant records, recordings, bedroom footage, transcripts, backups or sensitive notes. The app stores entries in browser localStorage, not GitHub; localStorage is not encrypted or protected by an app login. Devices, browsers and origins have separate stores. Export before switching from a local file to a hosted page, clearing browsing data or changing devices; import backups as appropriate. Keep backups in a private, access-controlled location outside this repository. There is no server-side data collection or automatic cross-device merge. Optional backups described below send complete local snapshots only to an explicitly connected private GitHub repository. Obtain both participants' consent for any recordings, review, retention or sharing; either may exclude private material. Do not upload intimate footage to this repository.

## Research limitations

Two participants in a shared environment constitute an exploratory dyadic case study. Self-reports and camera observations do not verify sleep stages or establish the presence or absence of subjective experience. Obtain institutional guidance before formal human-subjects research where applicable.

## Durable backups (UI v1.2)

The survey and protocol remain v1.0. Existing browser records are preserved. The public application repository must never hold study data.

1. Create a separate **private** repository named `dream-study-data` under your GitHub account (initialize with a README). Do not enable Pages or change its visibility to public.
2. In GitHub Settings → Developer settings → Personal access tokens → Fine-grained tokens, generate a token restricted to that repository with Contents: Read and write (Metadata read is implicit). Use a limited expiration. Do not send the token in chat or commit it. If both participants use separate GitHub accounts, each needs authorized access and their own token.
3. Open DreamLab → Records / backup → Private GitHub backup. Enter repository owner/name and token, and connect. Both participants must consent to uploading the locally stored records, including notes and previous revisions. The connection immediately backs up existing saved data and queues a new immutable JSON snapshot on every subsequent save while connected. The app checks private visibility before every upload; the token stays in page memory only and must be reentered after reopening or refreshing. Check the confirmed status and link before assuming data is backed up. A failed upload can be retried with Back up now; this creates a fresh complete snapshot, not a duplicate of an individual event.
4. On supported desktop Chrome/Edge browsers, optionally choose a local backup folder outside the public code repository. Each save writes a uniquely named JSON file while connected. Reconnect after reopening. On other devices use Download full JSON backup.
5. GitHub files are organized under `backups/<device-id>/`, preserving independent device snapshots. To consolidate, download the latest confirmed snapshot from each device and use Import backup JSON (merge); conflicts retain the current local value and archive the imported version in revision history. This is backup, not live bidirectional synchronization. Avoid merging every historical snapshot unnecessarily.

Private repositories are access-controlled, not end-to-end encrypted; Git retains historical copies, including records removed from the app later. Do not include intimate footage or information you would not want retained there. For deletion requests, local deletion does not delete GitHub history or exported files. Keep your backup repository private and access restricted. Browser storage is retained as the first save destination; credentials are never written to backups, localStorage, or the code repository. A browser/network close can interrupt an upload, so verify confirmation or download a JSON copy before leaving. GitHub backup and local folder features require initial user setup and have not been tested against a live private data repository.
