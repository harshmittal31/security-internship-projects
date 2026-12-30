# CodeAlpha Cyber Security Internship

| Task | What it is | Location |
|---|---|---|
| 1. Network sniffer | Captures IP packets with Scapy and prints protocol, addresses, ports and a hex payload preview | [task1.py](task1.py) |
| 2. Phishing awareness | Training slide deck | [task2.pptx](task2.pptx) |
| 3. Secure code review | Audit of a deliberately vulnerable Flask app, with a remediated version | [task3/](task3/) |

## Run the sniffer

```bash
pip install scapy
sudo python task1.py --count 20 --filter tcp
```

Only capture traffic on networks you are authorised to monitor.

`task3/vulnerable_app/app.py` is intentionally insecure. Do not deploy it.
