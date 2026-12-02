# CI/CD & Deployment on AWS Ubuntu (Beginner Projector Guide)

**Made by Ali AI Trainer**  
**Role:** AI Engineer & Technical Trainer  
**Student Level:** Complete Beginners (VS Code, Git/GitHub, Linux, AWS)  
**Goal:** Understand *what* CI/CD is, *why* each step exists, and watch code move automatically from **VS Code -> GitHub -> Automated Tests (CI) -> Live AWS Ubuntu Server (CD)** using free-tier-friendly tools.

---

## 0. Trainer Mindset: Two Hats We Wear Today

As AI & software engineers, we never just "write code and hope." On every step, we wear two hats:
1. **Coder Hat:** We write clean, small, understandable code and configuration.
2. **Tester Hat:** We immediately verify that what we built works *right now*—before moving to the next step. Catching bugs early is cheaper and easier than debugging at the end.

### What is CI/CD in Plain English?
* **CI (Continuous Integration):** Every time you push code to GitHub, a cloud computer automatically downloads your code and runs tests (`pytest`) to prove nothing is broken.
* **CD (Continuous Deployment):** If those tests pass, GitHub automatically logs into your AWS Ubuntu server, pulls the new code, and restarts the running app—no manual copy-pasting needed.

### Free Tier Note (Important for Students)
* **GitHub Actions:** Standard GitHub-hosted runners on **public repositories** are free, and accounts also include monthly compute allowances for private repositories (watch usage in settings if using private repos).
* **AWS Free Tier / Free Plan:** Depending on when the AWS account was created and the plan selected, AWS provides free-tier-eligible compute (such as EC2 Ubuntu instances), onboarding credits, and monthly free allowances. **Always stop or terminate your EC2 instance after class** so credits or usage limits are not consumed unnecessarily.

---

## 1. Project Architecture & File Map

We are building a tiny **Flask web API** with a home endpoint (`/`) and a health check endpoint (`/health`), plus automated unit tests and a GitHub Actions workflow.

```text
cicd-demo/
├── .github/
│   └── workflows/
│       └── deploy.yml     # CI/CD pipeline: runs tests, then deploys to Ubuntu via SSH
├── .gitignore             # Tells Git which temporary/secret files NOT to upload
├── app.py                 # Main web application (Coder writes this)
├── requirements.txt       # Python libraries needed to run & test the app
└── test_app.py            # Automated tests (Tester writes this)
```

---

## 2. Step 1: Create Project Folder & Open in VS Code

### Why we do this
Grouping all files inside one folder (`cicd-demo`) keeps our code, tests, Git history, and deployment pipeline organized in one place.

### Where to run
Open **Terminal** (macOS/Linux) or **Git Bash / PowerShell** (Windows).

### Commands to type
```bash
mkdir cicd-demo
cd cicd-demo
code .
```
* **Tester Check:** Confirm VS Code opens and the left Explorer sidebar shows the folder name `cicd-demo`.

---

## 3. Step 2: Create a Virtual Environment & `requirements.txt`

### Why we do this
A **virtual environment (`venv`)** isolates this project's Python packages from other projects on your laptop so versions do not clash. `requirements.txt` records the exact packages needed so both your laptop, GitHub Actions, and AWS Ubuntu install the exact same versions.

### Where to create the file
In VS Code Explorer, click **New File**, name it `requirements.txt`, and paste the following:

```text
flask==3.1.0
pytest==8.3.4
```

### Commands to type (in VS Code integrated terminal: `Ctrl + ~` or `Cmd + ~`)
**macOS / Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

**Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

* **Tester Check:** Your terminal prompt should now show `(venv)` at the beginning of the line. Run `pytest --version`—it should print a `pytest` version with no errors.

---

## 4. Step 3: Write the Application Code (`app.py`) [Coder Hat]

### Why we do this
We need a lightweight web server that responds quickly and provides a `/health` route. In real deployments, health endpoints let monitoring tools and deployment scripts check whether the app is alive.

### Where to create the file
In the root folder `cicd-demo/`, create a file named `app.py` and paste:

```python
from flask import Flask, jsonify

app = Flask(__name__)


@app.route("/")
def home():
    return jsonify({
        "status": "ok",
        "message": "Hello from CI/CD on AWS Ubuntu!",
        "version": "1.0"
    }), 200


@app.route("/health")
def health():
    return jsonify({"status": "healthy"}), 200


if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```
*Note on `host="0.0.0.0"` and `port=5000`: Binding to `0.0.0.0` allows external requests (like your browser visiting the EC2 public IP on port `5000`) to reach the Flask server.*

### Tester Check (Run & Verify Locally Right Now)
1. Start the app in your terminal (with `(venv)` active):
   ```bash
   python app.py
   ```
2. Open a **second terminal** (or open your browser to `http://127.0.0.1:5000` and `http://127.0.0.1:5000/health`) and test:
   ```bash
   curl http://127.0.0.1:5000/
   curl http://127.0.0.1:5000/health
   ```
3. You should see JSON responses with `"status": "ok"` and `"status": "healthy"`.
4. Go back to the terminal running `python app.py` and press **`Ctrl + C`** to stop the server cleanly.

---

## 5. Step 4: Write Automated Tests (`test_app.py`) [Tester Hat]

### Why we do this
Manual browser clicking does not scale. Automated tests let a machine verify your routes in less than a second before code ever reaches production.

### Where to create the file
In the root folder `cicd-demo/`, create `test_app.py` and paste:

```python
from app import app


def test_home_route():
    client = app.test_client()
    response = client.get("/")
    assert response.status_code == 200
    data = response.get_json()
    assert data["status"] == "ok"


def test_health_route():
    client = app.test_client()
    response = client.get("/health")
    assert response.status_code == 200
    assert response.get_json()["status"] == "healthy"
```

### Tester Check (Run `pytest` Locally)
In your `(venv)` terminal inside `cicd-demo/`:
```bash
pytest -v
```
* **Expected Result:** Both `test_home_route` and `test_health_route` show **`PASSED`**. Never push broken tests to GitHub!

---

## 6. Step 5: Add `.gitignore` and Push Project to GitHub

### Why we do this
We must never upload virtual environments (`venv/`), cache files (`__pycache__/`), or private SSH keys (`*.pem`) to GitHub. Pushing to GitHub makes our code the **single source of truth** that triggers CI/CD.

### Where to create `.gitignore`
In the root folder `cicd-demo/`, create `.gitignore` and paste:

```text
__pycache__/
*.pyc
.pytest_cache/
venv/
.env
*.pem
```

### GitHub Repository Setup (In Browser)
1. Log in to **GitHub.com**.
2. Click **+** (top right) -> **New repository**.
3. Name it `cicd-demo`, choose **Public** (free standard GitHub-hosted runner usage), do **not** check "Add a README", and click **Create repository**.
4. Copy the repository URL shown (for example: `https://github.com/YOUR_USERNAME/cicd-demo.git`).

### Commands to type (in VS Code terminal)
```bash
git init
git add .
git commit -m "Initial Flask app and unit tests"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/cicd-demo.git
git push -u origin main
```
*(Replace `YOUR_USERNAME` with your actual GitHub username.)*

* **Tester Check:** Refresh your GitHub repository page in the browser and verify `app.py`, `test_app.py`, `requirements.txt`, and `.gitignore` appear—and `venv/` does **not** appear.

---

## 7. Step 6: Launch an AWS EC2 Ubuntu Instance

### Why we do this
An **EC2 instance** is a virtual Linux computer running in AWS's cloud where our app will stay running and serve traffic over the internet.

### Where to do this
1. Log in to the **AWS Management Console** (use a non-root IAM user or follow your course's AWS account instructions; check your billing/credit dashboard so you stay within free-tier / credit limits).
2. Search for **EC2** in the top search bar and open **EC2**.
3. Click **Launch instance**.
4. Configure each section carefully:
   * **Name:** `cicd-ubuntu-server`
   * **Application and OS Images (Amazon Machine Image):** Select **Ubuntu** (e.g., Ubuntu Server 24.04 LTS or 22.04 LTS—pick the option marked **Free tier eligible**).
   * **Instance type:** Select a **Free tier eligible** size (such as `t2.micro` or `t3.micro`, depending on what is eligible in your region/account).
   * **Key pair (login):** Click **Create new key pair** -> Name: `cicd-key` -> Key pair type: **RSA** -> Private key file format: **.pem** -> Click **Create key pair**. Move the downloaded `cicd-key.pem` into a safe folder (e.g., `~/.ssh/cicd-key.pem` on Mac/Linux or `C:\Users\YourName\.ssh\cicd-key.pem` on Windows).
   * **Network settings -> Firewall (security groups):**
     * Allow **SSH traffic from** -> **My IP** (recommended) or Anywhere for classroom demo.
     * Click **Add security group rule** -> Type: **Custom TCP** -> Port range: **5000** -> Source type: **Anywhere (0.0.0.0/0)** (so students can open `http://<PUBLIC_IP>:5000` in a browser during the demo).
5. Click **Launch instance**, then click **View all instances** and wait until **Instance state** says **Running**.
6. Copy the **Public IPv4 address** (let's call it `<EC2_PUBLIC_IP>`).

* **Tester Check:** Confirm the instance state is **Running** and you have both `<EC2_PUBLIC_IP>` and `cicd-key.pem`.

---

## 8. Step 7: Connect to Ubuntu & Prepare the Server Manually First

### Why we do this
As a professional engineer, you always verify a deployment **manually once** on the target server before automating it in CI/CD. If manual setup fails, automated CI/CD will fail too.

### Connect via SSH from your laptop terminal
**macOS / Linux:**
```bash
chmod 400 ~/.ssh/cicd-key.pem
ssh -i ~/.ssh/cicd-key.pem ubuntu@<EC2_PUBLIC_IP>
```

**Windows (PowerShell):**
```powershell
ssh -i C:\Users\YourName\.ssh\cicd-key.pem ubuntu@<EC2_PUBLIC_IP>
```
*(Type `yes` if asked about host authenticity.)*

### Commands to type INSIDE the Ubuntu server (`ubuntu@...:~$`)
```bash
sudo apt update && sudo apt install -y python3-pip python3-venv git
git clone https://github.com/YOUR_USERNAME/cicd-demo.git
cd cicd-demo
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pytest -v
nohup python app.py > app.log 2>&1 &
```

### Tester Check (Verify Live on the Internet!)
1. While still on Ubuntu, check the log and local health endpoint:
   ```bash
   cat app.log
   curl http://localhost:5000/health
   ```
2. On your **laptop browser**, open:
   `http://<EC2_PUBLIC_IP>:5000/`
   You should see the JSON response:
   `{"message": "Hello from CI/CD on AWS Ubuntu!", "status": "ok", "version": "1.0"}`
3. Type `exit` in the Ubuntu terminal to return to your laptop terminal.

---

## 9. Step 8: Store Deployment Secrets in GitHub

### Why we do this
Never paste server IPs or private SSH keys directly into YAML code files—anyone viewing the repository could read them. **GitHub Actions Secrets** encrypt sensitive values and inject them safely only during workflow runs.

### Where to add secrets
1. Open your `cicd-demo` repository on **GitHub**.
2. Click **Settings** (top tab of the repo).
3. In the left sidebar, expand **Secrets and variables** -> click **Actions**.
4. Click **New repository secret** and add these three secrets:
   * **Name:** `EC2_HOST`  
     **Secret:** `<EC2_PUBLIC_IP>` (for example, `54.123.45.67`)
   * **Name:** `EC2_USER`  
     **Secret:** `ubuntu`
   * **Name:** `EC2_SSH_KEY`  
     **Secret:** Open `cicd-key.pem` in a text editor (like Notepad or `cat ~/.ssh/cicd-key.pem`), copy the **entire** contents including `-----BEGIN RSA PRIVATE KEY-----` and `-----END RSA PRIVATE KEY-----`, and paste it here.

* **Tester Check:** Confirm all three secrets (`EC2_HOST`, `EC2_USER`, `EC2_SSH_KEY`) are listed under **Repository secrets**.

---

## 10. Step 9: Create the GitHub Actions CI/CD Workflow

### Why we do this
This YAML file is our **pipeline recipe**. Whenever someone pushes to `main`, GitHub spins up a fresh runner, installs dependencies, runs `pytest -v` (CI), and—only if tests pass—SSHes into Ubuntu to pull updates and restart the app (CD).

### Where to create the file
In VS Code, create nested folders `.github/workflows/` and inside it create a file named `deploy.yml`. Paste this exact content:

```yaml
name: CI/CD Pipeline - Test and Deploy to AWS Ubuntu

on:
  push:
    branches:
      - main

jobs:
  test-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository code
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run automated tests (CI Gate)
        run: pytest -v

      - name: Deploy to AWS EC2 Ubuntu (CD)
        env:
          EC2_HOST: ${{ secrets.EC2_HOST }}
          EC2_USER: ${{ secrets.EC2_USER }}
          EC2_SSH_KEY: ${{ secrets.EC2_SSH_KEY }}
        run: |
          mkdir -p ~/.ssh
          echo "$EC2_SSH_KEY" > ~/.ssh/id_rsa
          chmod 600 ~/.ssh/id_rsa
          ssh -o StrictHostKeyChecking=no -i ~/.ssh/id_rsa "$EC2_USER@$EC2_HOST" << 'EOF'
            set -e
            cd ~/cicd-demo
            git pull origin main
            source venv/bin/activate
            pip install -r requirements.txt
            pkill -f "python app.py" || true
            nohup python app.py > app.log 2>&1 &
            sleep 2
            curl -f http://localhost:5000/health
          EOF
```

### Push `deploy.yml` to GitHub
Run in VS Code terminal:
```bash
git add .github/workflows/deploy.yml
git commit -m "Add CI/CD workflow for AWS Ubuntu deployment"
git push origin main
```

### Tester Check (Watch the Pipeline Run!)
1. On GitHub, click the **Actions** tab.
2. Click the running workflow (`CI/CD Pipeline - Test and Deploy to AWS Ubuntu`).
3. Watch each step turn **green**: Checkout -> Set up Python -> Install dependencies -> Run automated tests -> Deploy to AWS EC2 Ubuntu.

---

## 11. Step 10: Live End-to-End CI/CD Demonstration

### Why we do this
Students truly "get" CI/CD when they change a line of code locally, push once, and watch the live URL update automatically without touching the server.

### Coder Action (Edit `app.py` in VS Code)
Update the `home()` function in `app.py` so `"message"` and `"version"` change:

```python
@app.route("/")
def home():
    return jsonify({
        "status": "ok",
        "message": "CI/CD pipeline worked automatically!",
        "version": "2.0"
    }), 200
```

### Push the Change
```bash
git add app.py
git commit -m "Update app message and version to 2.0"
git push origin main
```

### Tester Check (Verify Automatic Update)
1. Watch **GitHub Actions** run `pytest -v` and deploy to EC2.
2. Refresh `http://<EC2_PUBLIC_IP>:5000/` in your browser—it now shows `"version": "2.0"` and `"CI/CD pipeline worked automatically!"`.
3. *(Optional Teaching Moment)* Break an `assert` in `test_app.py`, push to `main`, and show students that **CI blocks deployment** when tests fail!

---

## 12. Step 11: End-of-Class Cleanup (Protect Free Tier / Credits)

### Why we do this
Leaving EC2 instances running when no one is using them wastes free-tier hours or AWS credits.

### Steps in AWS EC2 Console
1. Select `cicd-ubuntu-server`.
2. Click **Instance state** -> **Stop instance** (or **Terminate instance** if you are completely done with the lab).

---

## 13. Quick Troubleshooting Cheat Sheet for Trainers

| Symptom | Most Likely Cause | Quick Fix |
| :--- | :--- | :--- |
| Browser cannot open `http://<IP>:5000` | Port `5000` not open in EC2 Security Group or `app.py` stopped | Add Custom TCP `5000` (`0.0.0.0/0`) to Security Group; check `cat ~/cicd-demo/app.log` on server |
| `Permission denied (publickey)` during SSH or deploy | Wrong key, wrong `chmod 400`, or key pasted with extra spaces into `EC2_SSH_KEY` | Re-copy `cicd-key.pem` cleanly into `EC2_SSH_KEY` secret and verify `EC2_USER` is `ubuntu` |
| `pytest` fails in GitHub Actions | Typo in `app.py` or `test_app.py`, or missing package in `requirements.txt` | Run `pytest -v` locally first, fix the error, commit, and push again |
| `git pull` fails on EC2 | Local edits were made directly on the Ubuntu server | Always make code edits in VS Code and push to `main`; keep server changes clean |

---

*Made by Ali AI Trainer*