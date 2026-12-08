# HiHi Career Agent

A local, browser-based workspace for job discovery, application tracking, and interview preparation. It is informed by the local **Career Agent** chat.

## Run it

From this folder, run:

```bash
python3 server.py
```

Then open [http://127.0.0.1:8000](http://127.0.0.1:8000). Stop the server with `Ctrl+C`.

The app needs no package install or account. Job and interview records are saved in this browser's local storage. Use **Export backup** to download a JSON copy or **Import backup** to restore one. This data is local to the browser profile and is not synced to other devices.

Job listings are added by you; this app does not scrape job boards or submit applications. Use the curated links to search LinkedIn, Indeed, and employers' own career pages. Review and submit each application yourself.
