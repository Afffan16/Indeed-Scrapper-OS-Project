# 🖥️ OS-Based Job Extractor Engine on AWS

> An automated job market intelligence system built as an Operating Systems project for CSC-320. Extracts live job listings from Indeed Pakistan, processes them through a multi-stage ETL pipeline, persists results locally and on AWS S3, with full OS concept demonstrations including process management, mutex locking, CPU scheduling simulation, and cron-based automation.

---

## 📋 Project Overview

This project demonstrates core Operating Systems concepts through a production-ready job extraction pipeline deployed on AWS EC2:

- **Process Management**: Each pipeline stage runs as an independent OS process via fork-exec-wait
- **File I/O & System Calls**: POSIX-backed file operations with explicit file descriptor redirection
- **Synchronization**: `flock`-based mutex locking prevents race conditions
- **CPU Scheduling Simulation**: FCFS, SJF, and Round Robin algorithms with Gantt chart visualization
- **Process Scheduling**: `cron`-driven daily execution at 10:00 AM
- **Security**: Dedicated user with `chmod 700/600` permissions, credentials isolated in `.env`

---

## 📁 Final Project Structure

After completing all steps, your EC2 instance will have this structure:

```
/home/os_project_user/indeed_extractor/
├── scripts/
│   ├── indeed_extractor.py      # Main ETL logic (Extract → Transform → Load)
│   ├── cpu_scheduler.py          # CPU scheduling simulation with visualizations
│   └── run_pipeline.sh           # Shell runner with locking & cron support
├── data/
│   └── jobs_YYYY-MM-DD_HH-MM-SS.csv    # Extracted job data
├── logs/
│   ├── indeed_extractor_*.log    # Per-run logs from main script
│   ├── cron.log                  # stdout from run_pipeline.sh
│   ├── cron_error.log            # stderr from run_pipeline.sh
│   └── scheduler_*.json          # CPU scheduling JSON results
├── scheduling_output_YYYYMMDD_HHMMSS/    # PNG visualizations from scheduler
│   ├── gantt_FCFS_*.png
│   ├── gantt_SJF_*.png
│   ├── gantt_Round_Robin_*.png
│   ├── comparison_chart_*.png
│   └── scheduling_report_*.txt
├── locks/
│   └── pipeline.lock             # Mutex lock file (flock-based)
├── .env                          # AWS credentials (never committed)
├── requirements.txt              # Python dependencies
└── venv/                         # Python virtual environment
```

---

## 🚀 Step-by-Step EC2 Setup Guide

### Step 1: SSH into Your EC2 Instance

```bash
# From your local machine
ssh -i "your-key.pem" ubuntu@your-ec2-instance.compute-1.amazonaws.com
```

### Step 2: Update System and Install Required Packages

```bash
# Update package lists
sudo apt update && sudo apt upgrade -y

# Install required packages
sudo apt install -y \
    tree \
    awscli \
    python3 \
    python3-pip \
    python3-venv \
    cron \
    util-linux \
    git
```

### Step 3: Create Dedicated OS Project User

```bash
# Create the user (no password, no extra info)
sudo adduser --disabled-password --gecos "" os_project_user

# Add to sudo group (optional - for debugging only)
sudo usermod -aG sudo os_project_user

# Switch to the new user
sudo su - os_project_user
```

### Step 4: Create Project Directory Structure

```bash
# Create main project directory and subdirectories
mkdir -p ~/indeed_extractor/{scripts,data,logs,locks}

# Verify the structure
tree ~/indeed_extractor/

# Expected output:
# /home/os_project_user/indeed_extractor/
# ├── data
# ├── locks
# ├── logs
# └── scripts
```

### Step 5: Set Up Python Virtual Environment

```bash
# Navigate to project directory
cd ~/indeed_extractor

# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate

# Verify activation (should show (venv) in prompt)
which python3
# Should show: /home/os_project_user/indeed_extractor/venv/bin/python3
```

### Step 6: Create Requirements File

```bash
# Create requirements.txt
cat > requirements.txt << 'EOF'
apify-client>=1.7.0
pandas>=1.5.0
boto3>=1.34.0
python-dotenv>=1.0.0
matplotlib>=3.5.0
numpy>=1.24.0
EOF

# Install dependencies
pip install --upgrade pip
pip install -r requirements.txt

# Verify installations
pip list
```

### Step 7: Create Environment Configuration File

```bash
# Create .env file with your credentials
cat > .env << 'EOF'
# Indeed API Token (from Apify)
INDEED_API_TOKEN=apify_api_YOUR_TOKEN_HERE

# AWS Credentials
AWS_ACCESS_KEY_ID=AKIA_YOUR_ACCESS_KEY_HERE
AWS_SECRET_ACCESS_KEY=your_secret_key_here
AWS_S3_BUCKET=your-bucket-name-here
AWS_REGION=us-east-1

# Optional: Set to 'false' to disable S3 uploads
SAVE_TO_S3=true
EOF

# Secure the credentials file - only owner can read/write
chmod 600 .env

# Verify permissions
ls -la .env
# Should show: -rw------- 1 os_project_user os_project_user
```

### Step 8: Create the Main ETL Script

Create `scripts/indeed_extractor.py`:

```bash
# Create the file
nano scripts/indeed_extractor.py
```

**Copy the complete `indeed_extractor.py` code** (I'll provide the full code below - use the Apify-based version we created earlier with S3 upload functionality)

After pasting, save and exit:
- `Ctrl+O` to save
- `Enter` to confirm
- `Ctrl+X` to exit

### Step 9: Create the CPU Scheduler Script

Create `scripts/cpu_scheduler.py`:

```bash
nano scripts/cpu_scheduler.py
```

**Copy the complete `cpu_scheduler.py` code** (the enhanced version with matplotlib visualizations)

Save and exit.

### Step 10: Create the Shell Runner Script

Create `scripts/run_pipeline.sh`:

```bash
nano scripts/run_pipeline.sh
```

**Copy the complete `run_pipeline.sh` code** (the version with RUN_SCHEDULER flag)

Save and exit.

### Step 11: Set Execute Permissions for Scripts

```bash
# Make all scripts executable
chmod +x scripts/*.sh
chmod +x scripts/*.py

# Set strict permissions for the entire project
chmod -R 700 ~/indeed_extractor

# But ensure data and logs directories are writable
chmod 700 ~/indeed_extractor/data
chmod 700 ~/indeed_extractor/logs
chmod 700 ~/indeed_extractor/locks

# Verify permissions
ls -la scripts/
# Should show -rwx------ for .sh and .py files
```

### Step 12: Test the Pipeline Manually

```bash
# Navigate to project directory
cd ~/indeed_extractor

# Test the CPU scheduler first (faster, no API calls)
source venv/bin/activate
python scripts/cpu_scheduler.py

# Expected output:
# - Gantt charts for FCFS, SJF, Round Robin
# - Comparison chart
# - Text report
# - JSON output in logs/

# Check generated files
ls -la scheduling_output_*/
ls -la logs/

# Test the main extractor (this will call Apify API)
python scripts/indeed_extractor.py

# Expected output:
# - Connects to Apify
# - Extracts job listings for 5 job titles
# - Saves CSV to data/
# - Uploads to S3 if configured

# Test the complete pipeline with shell runner
bash scripts/run_pipeline.sh

# Expected output:
# - Shows mutex lock acquisition
# - Runs both extractor and scheduler
# - Saves all outputs
# - Displays summary
```

### Step 13: Verify File Descriptor Redirection

```bash
# Run pipeline and check logs
bash scripts/run_pipeline.sh

# Check that stdout and stderr are captured separately
ls -la logs/
# Should show:
# - cron.log (stdout)
# - cron_error.log (stderr)
# - indeed_extractor_*.log

# View the logs
tail -20 logs/cron.log
tail -20 logs/cron_error.log
```

### Step 14: Test Mutex Locking (Concurrent Run Prevention)

```bash
# Open TWO terminal sessions to your EC2

# Terminal 1: Run pipeline (will acquire lock)
cd ~/indeed_extractor
bash scripts/run_pipeline.sh

# While Terminal 1 is still running, in Terminal 2:
cd ~/indeed_extractor
bash scripts/run_pipeline.sh

# Terminal 2 should immediately exit with:
# "ERROR: Another pipeline instance is already running!"
```

### Step 15: Set Up Cron for Automated Daily Execution

```bash
# Edit crontab for os_project_user
crontab -e

# Add this line to run daily at 10:00 AM
# (Choose one of the following options)

# Option A: Run BOTH ETL and Scheduler (full OS demonstration)
0 10 * * * /home/os_project_user/indeed_extractor/scripts/run_pipeline.sh

# Option B: Run only ETL (faster)
0 10 * * * export RUN_SCHEDULER=false && /home/os_project_user/indeed_extractor/scripts/run_pipeline.sh

# Option C: Run ETL at 10:00 AM and Scheduler at 10:30 AM
0 10 * * * export RUN_SCHEDULER=false && /home/os_project_user/indeed_extractor/scripts/run_pipeline.sh
30 10 * * * cd /home/os_project_user/indeed_extractor && source venv/bin/activate && python scripts/cpu_scheduler.py

# Save and exit (Ctrl+O, Enter, Ctrl+X)
```

### Step 16: Verify Cron Setup

```bash
# List current crontab
crontab -l

# Check cron service status
sudo systemctl status cron

# Test cron with a 1-minute schedule (for testing only)
crontab -e
# Add: * * * * * /home/os_project_user/indeed_extractor/scripts/run_pipeline.sh

# Wait 2 minutes, then check logs
tail -f ~/indeed_extractor/logs/cron.log

# IMPORTANT: Remove the test cron line after verification!
crontab -e  # Delete the test line
```

### Step 17: Verify S3 Upload (If Configured)

```bash
# Check if files were uploaded to S3
aws s3 ls s3://your-bucket-name/jobs/ --recursive
aws s3 ls s3://your-bucket-name/logs/ --recursive
aws s3 ls s3://your-bucket-name/scheduling/ --recursive

# Download a file to verify content
aws s3 cp s3://your-bucket-name/jobs/2026-05-17/jobs_10-00-00.csv .

# View the content
head jobs_10-00-00.csv
```

### Step 18: Final Verification - All OS Concepts

```bash
# Run a complete test
cd ~/indeed_extractor
bash scripts/run_pipeline.sh

# Check all outputs
echo "=== Data Files ==="
ls -la data/

echo -e "\n=== Log Files ==="
ls -la logs/

echo -e "\n=== Scheduling Outputs ==="
ls -la scheduling_output_*/

echo -e "\n=== Lock File ==="
ls -la locks/

echo -e "\n=== Process Information ==="
ps aux | grep -E "(python|run_pipeline)"

echo -e "\n=== File Permissions ==="
ls -la
```

---

## 📊 OS Concepts Demonstration Checklist

After completing all steps, verify each OS concept:

| OS Concept | Verification Command | Expected Result |
|------------|---------------------|-----------------|
| **Process Creation** | `ps aux \| grep python` | Multiple Python processes with different PIDs |
| **File Descriptors** | `cat logs/cron.log` | Contains stdout output |
| **Mutex Locking** | Run pipeline twice simultaneously | Second instance exits with lock error |
| **CPU Scheduling** | `ls scheduling_output_*/` | PNG Gantt charts and text reports |
| **Process Scheduling** | `crontab -l` | Shows `0 10 * * *` entry |
| **File System** | `tree ~/indeed_extractor` | Proper directory hierarchy |
| **User Permissions** | `ls -la` | `drwx------` for all directories |
| **AWS S3 Integration** | `aws s3 ls s3://your-bucket/` | Files uploaded to proper folders |

---

## 🧪 Testing Scenarios

### Scenario 1: Normal Pipeline Execution

```bash
cd ~/indeed_extractor
bash scripts/run_pipeline.sh

# Expected:
# ✅ Mutex lock acquired
# ✅ Step 1 completed (job extraction)
# ✅ Step 2 completed (CPU scheduling)
# ✅ All files saved locally
# ✅ Files uploaded to S3 (if configured)
```

### Scenario 2: Concurrent Execution Prevention

```bash
# Terminal 1
bash scripts/run_pipeline.sh &  # Run in background

# Terminal 2 (immediately after)
bash scripts/run_pipeline.sh

# Expected: Second instance exits with lock error
```

### Scenario 3: Skip Scheduler

```bash
RUN_SCHEDULER=false bash scripts/run_pipeline.sh

# Expected: Only runs data extraction, skips CPU scheduler
```

### Scenario 4: Standalone Scheduler

```bash
cd ~/indeed_extractor
source venv/bin/activate
python scripts/cpu_scheduler.py

# Expected: Generates all visualizations without running extractor
```

### Scenario 5: Cron Execution Simulation

```bash
# Simulate what cron runs
/usr/bin/bash -c "cd /home/os_project_user/indeed_extractor && bash scripts/run_pipeline.sh"

# Expected: Same as manual execution
```

---

## 🐛 Troubleshooting Common Issues

### Issue 1: "Module not found" errors

```bash
# Reinstall dependencies
cd ~/indeed_extractor
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

### Issue 2: Permission denied

```bash
# Fix permissions
chmod -R 700 ~/indeed_extractor
chmod +x scripts/*.sh scripts/*.py
chmod 600 .env
```

### Issue 3: Cron not running

```bash
# Check cron service
sudo systemctl status cron
sudo systemctl restart cron

# Check cron logs
sudo tail -f /var/log/syslog | grep CRON
```

### Issue 4: S3 upload fails

```bash
# Test AWS credentials
aws sts get-caller-identity

# Check .env file
cat .env | grep AWS

# Verify bucket exists
aws s3 ls s3://your-bucket-name/
```

### Issue 5: Apify API token invalid

```bash
# Verify token is set
echo $INDEED_API_TOKEN
# Or check .env file
cat .env | grep INDEED_API_TOKEN

# Test token manually in Python
source venv/bin/activate
python -c "from apify_client import ApifyClient; client = ApifyClient('your_token'); print('OK')"
```

---

## 📈 Expected Output Examples

### Console Output from `run_pipeline.sh`:

```bash
================================================================================
🖥️  INDEED JOB EXTRACTOR PIPELINE STARTED
📅 Time: 2026-05-17 10:00:00
📊 Process ID (PID): 12345
👤 User: os_project_user
⚙️  Run Scheduler: true
================================================================================
✅ Mutex lock acquired successfully

--------------------------------------------------------------------------------
📊 STEP 1: Running Indeed Job Extractor (Data Extraction)
--------------------------------------------------------------------------------
[Main] Assigning 'Software Engineer' to Thread-1
[Main] Assigning 'Data Engineer' to Thread-2
...
✅ Step 1 completed successfully

--------------------------------------------------------------------------------
📊 STEP 2: Running CPU Scheduling Simulation
--------------------------------------------------------------------------------
📊 FCFS Scheduling - Average WT: 47.50s
📊 SJF Scheduling - Average WT: 35.25s
📊 Round Robin - Average WT: 52.33s
✅ CPU scheduling simulation completed

================================================================================
📊 PIPELINE EXECUTION SUMMARY
================================================================================
📊 Main Pipeline Exit Code: 0
📊 Scheduler Exit Code: 0
✅ PIPELINE COMPLETED SUCCESSFULLY
================================================================================
```

### Generated Files:

```bash
data/
└── jobs_2026-05-17_10-00-00.csv

logs/
├── cron.log
├── cron_error.log
├── indeed_extractor_2026-05-17_10-00-00.log
└── scheduler_20260517_100000.json

scheduling_output_20260517_100000/
├── gantt_FCFS_20260517_100000.png
├── gantt_SJF_20260517_100000.png
├── gantt_Round_Robin_q30s_20260517_100000.png
├── comparison_chart_20260517_100000.png
└── scheduling_report_20260517_100000.txt

locks/
└── pipeline.lock (created during execution, removed after)
```

---

## 📝 Group Members & Contributions

| Name | Enrollment No | Contributions |
|------|--------------|---------------|
| Syed Muhammad Hasan (Team Lead) | 02-131242-102 | EC2 provisioning, user setup, permissions, cron scheduling, integration testing, README documentation |
| Muhammad Affan bin Aamir | 02-131242-064 | ETL pipeline, shell script with flock/exec, S3 upload, cron integration, AWS setup |
| Waqas | 02-131242-122 | CPU Scheduling Simulator (FCFS, SJF, RR), Gantt charts, matplotlib visualizations, metrics reporting |
| Huzaifa Rehman | 02-131242-027 | Indeed scraping logic, link extraction, detail extraction, data cleaning |

---

## 📚 References & Resources

- [Operating Systems Concepts (10th Edition)](https://os-book.com/)
- [AWS EC2 Documentation](https://docs.aws.amazon.com/ec2/)
- [Apify Indeed Scraper API](https://apify.com/hmnsvpz3jnhgl5jkh/indeed-scraper)
- [Python `flock` Documentation](https://docs.python.org/3/library/fcntl.html)
- [Cron Documentation](https://man7.org/linux/man-pages/man5/crontab.5.html)

---

## ✅ Submission Checklist

Before submission, verify:

- [ ] All files copied to EC2 instance
- [ ] Virtual environment created and dependencies installed
- [ ] `.env` file configured with credentials
- [ ] Permissions set correctly (`chmod 700/600`)
- [ ] Pipeline runs manually without errors
- [ ] Mutex locking works (second instance fails)
- [ ] Cron job set up for daily execution
- [ ] S3 upload works (if configured)
- [ ] CPU scheduler generates visualizations
- [ ] All logs are being created
- [ ] Process tree shows proper fork-exec-wait

---

## 🎯 Conclusion

After following this guide, you will have a fully functional OS project demonstrating:

1. **Real OS Concepts** - Process management, file I/O, mutex locking, cron scheduling
2. **Production Deployment** - Running on AWS EC2 with proper security
3. **Automated Pipeline** - Daily job extraction and CPU scheduling simulation
4. **Visual Outputs** - Gantt charts and comparison graphs
5. **Cloud Backup** - Automatic S3 upload of all data and logs

The system is now ready for demonstration and evaluation! 🚀


---