<p align="center"><img src="assets/banner.svg" alt="Networking: Four Tickets Before Lunch" width="100%"></p>

| | |
|-|-|
| **Time** | 90 min |
| **Cost** | free |
| **You need** | Your Ubuntu environment (WSL or OrbStack machine) with sudo and Python 3 |

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission.
4. Answer the questions in [`SUBMISSION.md`](SUBMISSION.md). Where a question asks for output, paste it in a code block. No screenshots needed.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at your answers and any files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=fa93dec1" width="300" alt="One probe per ticket stops at a different layer: DNS, port, proxy timeout, or a service bound only to localhost"></p>

Exam week at the university. The campus cafe sells coffee to two thousand students who have not slept, and every order and receipt goes through Clippy links. At 09:40 the support channel looks like this:

```text
#support                                                      Tue 09:40
dara (library desk)   shop link is dead. students are queueing for nothing
ben (cafe manager)    the blog page says "bad gateway". is that bad?
lucia (finance)       reports takes forever and then dies. I need it for 11:00
tomas (it helpdesk)   admin panel unreachable. devs say "works on my machine"
cto                   four people, four messages, one word: DOWN. who has this?
```

*You do.* "Down" means four different things here. One name does not resolve. One route points at the wrong port. One service is too slow for its proxy. One is listening where nobody can reach it. Each needs a different tool, and guessing will waste your morning.

> [!IMPORTANT]
> **Your mission**
> - Reproduce each ticket and read the exact error
> - Use the **right tool for each layer** (DNS, port, process, HTTP) to find the real cause
> - Fix the cause, not the symptom, and write it down like a professional

**Time:** 90 min | **Cost:** free | **You need:** your Ubuntu environment with `sudo` and Python 3. The lab starts a few small local services, `sudo ./teardown.sh` removes them.

> [!NOTE]
> **New to networking?** You do not need to know the answers. This lab is about the **method**: look at the symptom, guess, test the guess with one command, conclude. Every ticket below gives you the first command and what it shows. Hints are hidden behind "Show a hint"; open them only when you are stuck.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Before you start: the journey of one request

When you type `curl http://orders.clippy.test:8080`, four things happen, in this order. Every ticket in this lab breaks a different step:

```text
1. NAME     orders.clippy.test  ->  which IP address?        (/etc/hosts or DNS)
2. CONNECT  127.0.0.1 port 8080                               (something must be listening there)
3. ASK      "GET /   Host: orders.clippy.test"                (the gateway reads the Host header)
4. FORWARD  the gateway looks up the host in routes.conf and calls the backend, waiting at most a few seconds
```

Your tools, one per step:

| Step | Command | What it tells you |
|------|---------|-------------------|
| 1. name | `getent hosts NAME` | the IP this machine finds for NAME, or nothing at all |
| 2. connect | `ss -ltnp` | every program **l**istening on a **t**cp port, with its **n**umber and **p**rocess |
| 3. ask | `curl -v URL` | the whole conversation: IP, port, request, answer (`-v` = verbose) |
| 4. forward | `cat /etc/clippy-lab/routes.conf` and `cat /tmp/clippy-lab/gateway.log` | where the gateway sends each host, and what happened |

**Status codes** you will meet: `200` all good, `404` the gateway has no route for that host, `502` the gateway could not reach the backend, `504` the backend was too slow.

**Editing a system file.** The fixes are edits to files owned by root. Open them with `sudo nano FILE`, change the text, then save and quit: `Ctrl+O`, `Enter`, `Ctrl+X`. The gateway re-reads `routes.conf` on every request, so a fix works the moment you save it.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 0 - Open the queue

Fork this repository, clone your fork, go into its folder and start the system:

```bash
cd devops-lab-network-tickets
sudo ./setup.sh
```

It ends with:

```text
Gateway listening on port 8080. Try:  curl http://orders.clippy.test:8080
orders: hello from the orders service
```

It started a **gateway** (a small reverse proxy on port 8080) and five **backend services**. Read the map of the whole system:

```bash
cat /etc/clippy-lab/routes.conf
```

Each block says: for this host name, call this `upstream` (IP and port), and wait at most `timeout` seconds.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 1 - Before the tickets: learn what "healthy" looks like

<p align="center"><img src="assets/gifs/recon.gif?v=d8ca1eee" width="640" alt="Terminal: the four tickets reproduced: orders answers 200, blog 502, reports 504 after the gateway gives up, and shop does not resolve"></p>

Start with the one that works:

```bash
curl -v http://orders.clippy.test:8080
```

You should see (trimmed). Lines with `*` are curl's notes, `>` is what curl sent, `<` is what came back:

```text
* Host orders.clippy.test:8080 was resolved.
* IPv4: 127.0.0.1
*   Trying 127.0.0.1:8080...
* Connected to orders.clippy.test (127.0.0.1) port 8080
> GET / HTTP/1.1
> Host: orders.clippy.test:8080
>
< HTTP/1.0 200 OK
< Content-Type: text/plain
<
orders: hello from the orders service
```

1. Find in that output the **resolved IP**, the **port**, the **request line** (`GET / HTTP/1.1`), the `Host` header and the **status code** (`200`). Those are steps 1 to 3 of the journey.
2. Now ask the same gateway without a name:

```bash
curl http://127.0.0.1:8080
```

It answers `gateway: no route for host '127.0.0.1'`. It connected, so why 404? Compare the `Host` header with the call above.

3. List what is listening on this machine:

```bash
sudo ss -ltnp
```

You should see six lines, the gateway and the five backends (pids differ):

```text
LISTEN 0  5    0.0.0.0:9101   0.0.0.0:*  users:(("python3",pid=8114,fd=3))
LISTEN 0  5    0.0.0.0:9102   0.0.0.0:*  users:(("python3",pid=8115,fd=3))
LISTEN 0  5    0.0.0.0:9103   0.0.0.0:*  users:(("python3",pid=8116,fd=3))
LISTEN 0  5  127.0.0.1:9104   0.0.0.0:*  users:(("python3",pid=8117,fd=3))
LISTEN 0  5    0.0.0.0:9105   0.0.0.0:*  users:(("python3",pid=8118,fd=3))
LISTEN 0  5    0.0.0.0:8080   0.0.0.0:*  users:(("python3",pid=8119,fd=3))
```

The fourth column is the **local address**: `0.0.0.0` means "on every network interface", `127.0.0.1` means "only from this machine". Which backend is different? Remember it.

4. Read the gateway's own story: `cat /tmp/clippy-lab/gateway.log`. One line per request: time, status, host, and where it went.

> [!NOTE]
> **Think** A browser sends `Host: orders.clippy.test` and so does `curl`. What would happen if two websites shared one IP address and one port, and the server did not look at the Host header?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 2 - The four tickets

Work each ticket the same way: **symptom, hypothesis, test, cause, fix**. Open `tickets.md` (it has an empty section per ticket) and fill it in as you go. Write your hypothesis *before* the next command, even a wrong one: a wrong guess you then disprove is real work.

### Ticket 1 - Dara: "shop link is dead"

```bash
curl -v http://shop.clippy.test:8080
```

It stops at once with `curl: (6) Could not resolve host: shop.clippy.test`. Look at the journey: which step failed?

> [!NOTE]
> **Predict** Gateway, backend, or something earlier? Which of `getent hosts`, `ss` and `curl --resolve` will confirm it fastest?

Test your guess, and compare with a name that works:

```bash
getent hosts shop.clippy.test
getent hosts orders.clippy.test
```

<details>
<summary>Show a hint</summary>

`getent hosts orders.clippy.test` prints `127.0.0.1  orders.clippy.test`; for shop it prints nothing. On this machine names come from `/etc/hosts` (look at the lines between `# clippy-lab begin` and `# clippy-lab end`). Add the missing line with `sudo nano /etc/hosts`, in the same format.

</details>

When it is fixed, `curl http://shop.clippy.test:8080` answers `shop: hello from the shop service`.

### Ticket 2 - Ben: "the blog says bad gateway"

```bash
curl http://blog.clippy.test:8080
```

It answers `gateway: could not reach upstream 127.0.0.1:9112 ([Errno 111] Connection refused)`. "Connection refused" means: nothing is listening on that port. Read the exact port in the message. Then ask the machine what is actually listening (`sudo ss -ltnp`, from Part 1) and compare.

<details>
<summary>Show a hint</summary>

The blog backend listens on a port that is almost, but not quite, the one in the message. The port the gateway uses comes from `routes.conf`. Fix it there with `sudo nano /etc/clippy-lab/routes.conf`.

</details>

### Ticket 3 - Lucia: "reports takes forever and then dies"

Time the request through the gateway, then time the backend directly, without the gateway (`time` measures how long a command takes, `-o /dev/null` throws the page away, `-w '%{http_code}'` prints only the status):

```bash
time curl -s -o /dev/null -w '%{http_code}\n' http://reports.clippy.test:8080
time curl -s http://127.0.0.1:9103
```

You should see `504` after about `0m2` seconds the first time, and the page after about `0m4` seconds the second time. What does the difference tell you about who is at fault, the backend or the gateway?

<details>
<summary>Show a hint</summary>

Look at the `[reports.clippy.test]` block in `routes.conf`: how long does the gateway wait? How long does the backend need?

</details>

Fix it in a way you could defend in a post-mortem, and write down in `tickets.md` what the *better* long-term fix would be.

### Ticket 4 - Tomas: "admin unreachable, works on my machine"

```bash
curl http://admin.clippy.test:8080
```

It answers `could not reach upstream 127.0.0.2:9104 ... Connection refused`. It looks like ticket 2. It is not: the port is right. Run `sudo ss -ltn` and read the **local address** column of port 9104 very carefully. Then read the route to admin in `routes.conf`. Compare the two addresses character by character.

> [!WARNING]
> **Break it** Do **not** fix this one by making the backend listen on `0.0.0.0`: `verify.sh` penalises that. Explain in your ticket why binding an admin interface to the whole network is a bad habit, and fix the route instead.

> [!TIP]
> **Stuck?**
>
> | You see | It means | Do this |
> |---------|----------|---------|
> | `Permission denied` when you save a file in nano | you opened it without `sudo` | `Ctrl+X`, answer `N`, then `sudo nano FILE` again |
> | `curl: (7) Failed to connect to ... port 8080` | the gateway is not running | `sudo ./setup.sh` starts everything again (it also undoes your fixes) |
> | your fix in `routes.conf` changed nothing | a typo, or you edited the wrong block | `cat /etc/clippy-lab/routes.conf` and `tail /tmp/clippy-lab/gateway.log` |
> | `ss` shows no process names | you ran it without `sudo` | `sudo ss -ltnp` |

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 3 - Prove it, then close the tickets

<p align="center"><img src="assets/gifs/verify.gif?v=8d7d7443" width="640" alt="Terminal: the checker passes 10 of 10 once all four faults are fixed at their cause and tickets.md is written"></p>

```bash
sudo ./verify.sh
```

Each line starts with `PASS` or `FAIL` and names the ticket it checks, for example `FAIL  Ticket: blog answers`. Keep going until it ends with **ALL CHECKS PASSED (10/10)**.

Then make sure `tickets.md` is a document the next person on call could use: for each ticket the symptom, the command that found the cause with a one-line interpretation, the cause, and the fix. That is your reply to the channel. (The checker wants at least 200 words in it, so the empty template is not enough.)

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Level up (optional)

- **Trace the layers.** For `orders`, capture the traffic: `sudo tcpdump -i lo -nn port 9101 -A -c 10` while you curl it. Find the request the gateway makes on your behalf.
- **Bypass DNS.** `curl --resolve shop.clippy.test:8080:127.0.0.1 http://shop.clippy.test:8080` works before you fix the hosts file. Why? In which real situations is this trick useful?
- **Check the status codes.** Which of 404, 502 and 504 mean "the proxy is fine, something behind it is not"?

<!-- teardown:start (generated by labs.py, do not edit) -->
## Tear down (mandatory)

<p align="center"><img src="assets/gifs/teardown.gif?v=6fc870b7" width="640" alt="Terminal: teardown removes the lab services and config, then verify-teardown prints TEARDOWN VERIFIED 11 of 11"></p>

Resources left behind cost money, keep doors open and pollute the next lab. Removing what you created is part of the job, so it is part of the submission: **you must prove it is gone**.

Do this **last**, after you have pasted your `verify` output into `SUBMISSION.md` (once you tear down, the lab can no longer be verified).

1. Run `sudo ./teardown.sh`. It stops the gateway and the five backends and removes `/etc/clippy-lab`, the `/etc/hosts` entries and the logs.
2. If you added a `shop.clippy.test` line to `/etc/hosts` by hand, `teardown.sh` removes that too.

Then run the proof:

```bash
sudo ./verify-teardown.sh
```

It prints a list of checks and must end with **TEARDOWN VERIFIED**. If it reports leftovers, remove them and run it again. Paste the full output in your submission.
<!-- teardown:end -->

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Answer the questions in `SUBMISSION.md` in **your fork** (paste output in code blocks where asked), push, then submit the **URL of your fork**.

**Files to commit**

- `tickets.md`: your diagnosis for each ticket (symptom, evidence, cause, fix), committed to the repo

**Questions to answer**

1. For each ticket, which tool gave you the answer, and which command? Why did the other tools you tried not help?
2. What is the difference between `Connection refused`, `Could not resolve host` and a timeout? Which layer of the stack does each point at?
3. Why did `curl http://127.0.0.1:8080` give a 404 while `curl http://orders.clippy.test:8080` worked? What is the Host header?
4. For the admin ticket, what did `ss -ltn` show, and what is the difference between binding to 127.0.0.1 and to 0.0.0.0? Why does it matter in production?
5. Paste the output of `sudo ./verify.sh`. It must end with **ALL CHECKS PASSED**.
6. **Tear down.** Paste the output of `sudo ./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.
<!-- submission:end -->
