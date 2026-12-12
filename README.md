# Email Phishing Detector

A Python project that explains why an email may be suspicious. Analyze an `.eml` file locally or run a Mailpit inbox that adds risk tags and links to reports for incoming messages.

The local checks flag mismatched From and Reply-To domains, shortened links, numeric IP addresses in links, plain HTTP, and differences between displayed link text and the actual destination. They inspect URLs without opening them.

## Analyze an email locally

Run this from the repository root with Python 3.11 or later:

```sh
python3 email_checker.py path/to/message.eml
```

The CLI prints JSON with the risk rating and reasons for each finding.

## Run the Mailpit demo

With Docker and Docker Compose installed, run:

```sh
cd mailpit-jev-demo
docker compose up --build -d --wait
```

Open the [demo controls](http://localhost:8080/demo) and send the legitimate and phishing examples. Open the [Mailpit inbox](http://localhost:8026/) and select **View analysis** on a tagged message. The demo runs local checks by default.

## Connect your own Jev account

1. Create an API key in the [TypeSafe console](https://console.typesafe.ai/).
2. From `mailpit-jev-demo`, copy `.env.example` to `.env`. Set `TYPESAFE_API_KEY` in that private file.
3. Run `docker compose up -d --force-recreate analyzer` and send a fresh synthetic email. Its report includes Jev's phishing estimate and signal breakdown when the API responds.

With Jev enabled, the analyzer sends email headers, text and HTML bodies, attachment metadata, and local findings to TypeSafe. Attachment contents stay in Mailpit. Use a dedicated inbox with synthetic messages. To return to local-only mode, clear the key in `.env`, unset any exported `TYPESAFE_API_KEY`, and recreate the analyzer service. Saved reports retain their original analysis.

The [Mailpit demo guide](mailpit-jev-demo/README.md) covers demo controls, verdict thresholds, and fallback behavior. See the [TypeSafe API reference](https://api.typesafe.ai/redoc) for the hosted Jev API.

## Run the tests

From the repository root on macOS or Linux:

```sh
PYTHONPATH=.:mailpit-jev-demo python3 -m unittest discover -s mailpit-jev-demo/tests -v
```
