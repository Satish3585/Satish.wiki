Welcome to the Satish wiki!

# Day 1

hii rwx-u rwx-g rwx-o chmod u+rwx,g+rwx,o+rwx TEXT.txt chmod u-rwx,g-rwx,o-rwx TEXT.txt

ls -a: Displays hidden files. Hidden files start with a period (.) at the beginning.

ls -l: Displays permissions to files and directories. Also display other additional information, including owner name, group, file size, and the time of last modification.

ls -la: Displays permissions to files and directories, including hidden files. This is a combination of the other two options.

# Day 2

**Docker** --> Docker is an operating system for containers

mkdir myapp --> Make the directory of myapp
cd myapp
touch Dockerfile --> To create dockerfile

FROM alpine
RUN apk add --no-cache curl
CMD ["echo", "Hello from Docker!"]

cat Dockerfile

docker build -t my-alpine-app. -->Convert to image
docker run my-alpine-app

rm filename -->to remove the file

mkdir myapp && cd myapp
touch dockerfile --> To create a app.py file

FROM python:3
WORKDIR /app
COPY . /app
RUN pip install flask
CMD ["python", "app.py"]

touch app.py
past in file to created app.py
from flask import Flask
app = Flask(__name__)

@app.route("/")
def index():
    return "Hello, Web from Docker!"

if __name__ == "__main__":
    app.run(host="0.0.0.0")

docker build -t flask-app . -->build the application (convert to image)
docker run -p 5000:5000 flask-app --> run in port 5000

# Day 3

SSH commands on cmd

ssh --> to check the ssh present in computer
ssh-key1 --> Name of the ssh file
leave the Password
ssh -i sshkey1 ip172-18-0-26-d1ibu8a91nsg009ivgq0@direct.labs.play-with-docker.com --> to take the docker in command front
 
_**Git and GitHub**_

git --> version control system is a tool that helps to track changes in code.
    --> Git is a version control system.

GitHub --> website that allows develops to store and mange their code using git.

inurl --> click
insite

**# pusing in GitHub using command front**
C:\Users\admin>git
usage: git [-v | --version] [-h | --help] [-C <path>] [-c <name>=<value>]
           [--exec-path[=<path>]] [--html-path] [--man-path] [--info-path]
           [-p | --paginate | -P | --no-pager] [--no-replace-objects] [--no-lazy-fetch]
           [--no-optional-locks] [--no-advice] [--bare] [--git-dir=<path>]
           [--work-tree=<path>] [--namespace=<name>] [--config-env=<name>=<envvar>]
           <command> [<args>]

These are common Git commands used in various situations:

start a working area (see also: git help tutorial)
   clone      Clone a repository into a new directory
   init       Create an empty Git repository or reinitialize an existing one

work on the current change (see also: git help everyday)
   add        Add file contents to the index
   mv         Move or rename a file, a directory, or a symlink
   restore    Restore working tree files
   rm         Remove files from the working tree and from the index

examine the history and state (see also: git help revisions)
   bisect     Use binary search to find the commit that introduced a bug
   diff       Show changes between commits, commit and working tree, etc
   grep       Print lines matching a pattern
   log        Show commit logs
   show       Show various types of objects
   status     Show the working tree status

grow, mark and tweak your common history
   backfill   Download missing objects in a partial clone
   branch     List, create, or delete branches
   commit     Record changes to the repository
   merge      Join two or more development histories together
   rebase     Reapply commits on top of another base tip
   reset      Reset current HEAD to the specified state
   switch     Switch branches
   tag        Create, list, delete or verify a tag object signed with GPG

collaborate (see also: git help workflows)
   fetch      Download objects and refs from another repository
   pull       Fetch from and integrate with another repository or a local branch
   push       Update remote refs along with associated objects

'git help -a' and 'git help -g' list available subcommands and some
concept guides. See 'git help <command>' or 'git help <concept>'
to read about a specific subcommand or concept.
See 'git help git' for an overview of the system.

C:\Users\admin>git -v
git version 2.48.1.windows.1

C:\Users\admin>mkdir Satish

C:\Users\admin>cd Satish

C:\Users\admin\Satish>notepad index.htlm app.css

C:\Users\admin\Satish>copy > index.html

C:\Users\admin\Satish>copy > app.css

C:\Users\admin\Satish>git init
Initialized empty Git repository in C:/Users/admin/Satish/.git/

C:\Users\admin\Satish>git add .

C:\Users\admin\Satish>git commit -m 'Hi'
[master (root-commit) 6ec0b8f] 'Hi'
 2 files changed, 2 insertions(+)
 create mode 100644 app.css
 create mode 100644 index.html

C:\Users\admin\Satish>git config --global user.name Satish-10

C:\Users\admin\Satish>git config --global user.email 'satish3585yadav@gmail.com'

C:\Users\admin\Satish>del index.html

C:\Users\admin\Satish>dir
 Volume in drive C is Windows
 Volume Serial Number is F0EF-B0F7

 Directory of C:\Users\admin\Satish

02-07-2025  14:28    <DIR>          .
02-07-2025  14:27    <DIR>          ..
02-07-2025  14:26                41 app.css
               1 File(s)             41 bytes
               2 Dir(s)  879,467,671,552 bytes free

C:\Users\admin\Satish>copy
The syntax of the command is incorrect.

C:\Users\admin\Satish>copy > 1 index.html

C:\Users\admin\Satish>copy > index.html

C:\Users\admin\Satish>dir
 Volume in drive C is Windows
 Volume Serial Number is F0EF-B0F7

 Directory of C:\Users\admin\Satish

02-07-2025  14:28    <DIR>          .
02-07-2025  14:27    <DIR>          ..
02-07-2025  14:28                44 1
02-07-2025  14:26                41 app.css
02-07-2025  14:28                41 index.html
               3 File(s)            126 bytes
               2 Dir(s)  879,467,667,456 bytes free

C:\Users\admin\Satish>git commit -m 'delete'
On branch master
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        1

nothing added to commit but untracked files present (use "git add" to track)

C:\Users\admin\Satish>git add .

C:\Users\admin\Satish>git commit -m 'delete'
[master 110baca] 'delete'
 1 file changed, 1 insertion(+)
 create mode 100644 1

C:\Users\admin\Satish>git log
commit 110bacad8c63dc24f05f760ef6237c60c37315aa (HEAD -> master)
Author: Satish-10 <satish3585yadav@gmail.com>
Date:   Wed Jul 2 14:29:41 2025 +0530

    'delete'

commit 6ec0b8f71da97d6338c1351782a1dafce67454a5
Author: Satish-10 <satish3585yadav@gmail.com>
Date:   Wed Jul 2 14:26:53 2025 +0530

    'Hi'

C:\Users\admin\Satish>git remote add origin https://github.com/Satish3585/Satish.git

C:\Users\admin\Satish>git branch
* master

C:\Users\admin\Satish>git branch -M master

C:\Users\admin\Satish>git push -u origin master
remote: Permission to Satish3585/Satish.git denied to Swagatpawar.
fatal: unable to access 'https://github.com/Satish3585/Satish.git/': The requested URL returned error: 403

play with Docker swan (Connecting one node to another using command fromt and IP address to link the another notes)
1) docker container run -d --name nginx-1 -p 80:80 nginx
2) docker container ls
3) docker swarm init --advertise-addr=192.168.0.23
4) Copy the Swan command prompted!
5) Copy paste the swan command new instances
 to copy the swan command take in cmd and link with command with ssh .
ssh-keygen
sshkey1 --> name of the file in ssh
like the password
copy the IP address

docker container run -d --name nginx-1 -p 80:80 nginx
docker container ls
docker swarm init --advertise-addr=192.168.0.23 (last two number enter owner IP number)

6) docker node ls 

# Day 4

Virtualization --> It is the process of creating virtual instances of computing resource , such as operating system, serves, or storage on a single physical hardware system using a hypervisor.

Container --> It is a lightweight portable and isolated environment that run a piece of software and all its dependencies. Unlike virtual machine, container share the host OS kernel, making them faster and more resource-efficient.

hypervisor --> It is a software layer that enable the creation and management of virtual machine by allocating physical resource to each VM.` 

# Day 5

 https://kubernetes.io/releases/download/
 https://community.chocolatey.org/courses/installation/installing?method=installing-chocolatey

Go to docker hub & login 

docker pull hello-world
docker images
docker run hello-world 

Search "busybox" in Docker Hub 

docker pull busybox:1.32.0
docker images 
docker run busybox:latest

docker pull elmsln/haxcms
docker run -p 80:80 elmsln/haxcms

[2:33 pm, 4/7/2025] Satish Raju Yadav: docker network create --driver overlayer vote 

docker network ls

docker node ls

docker service create --network vote --name voteapp --replicas 6 -p 8080:80 docker/example-voting-app-vote


docker service ls 

docker service ps voteapp 


Loginto Ngrok 

docker run --name supergrok -d jpetazzo/supergrok 

docker logs supergrok

docker run --net host -ti jpetazzo/ngrok https 10.0.3.5:8000


docker service create --name redis --network vote redis 

docker service ls 


docker run --net host -ti jpetazzo/ngrok https 10.0.3.3:8000

Node 2* last ngrok
cat <<EOF > ngrok.yml
authtoken: YOUR_NGROK_AUTHTOKEN
tunnels:
  myapp:
    proto: http
    addr: 192.168.0.67:8000
EOF

Updated Code
Day 4 After creating Swarm:

docker network create --driver overlay vote 

docker network ls

docker node ls

docker service create --network vote --name voteapp --replicas 6 -p 8080:80 docker/example-voting-app-vote


docker service ls 

docker service ps voteapp 



docker run --name supergrok -d jpetazzo/supergrok 


docker logs supergrok



docker service create --name redis --network vote redis 

docker service ls

# Day 6

Step 1:conect cmd and swarm (using docker)



![1](https://github.com/user-attachments/assets/ab03e991-8276-44e8-8b98-5744652f54c3)
![2](https://github.com/user-attachments/assets/ae350ae8-d29a-4170-ae01-feb005c932e5)
![3](https://github.com/user-attachments/assets/3084d1ce-9d9f-4f29-aca6-71b93f25cb46)
![4](https://github.com/user-attachments/assets/8fe16d81-c64e-47da-8e35-31048d9a83ce)
![5](https://github.com/user-attachments/assets/f7379029-3f83-4c0c-aa08-c3aa9c626b7c)

GITHUB COMMANDS

1. Initializes a new Git repository in your local folder. Run this inside the folder that
contains your webpage.

git init

2. Sets your Git identity. Required once per machine.

git config --global user.name "Your Name"
git config --global user.email "you@example.com"

3. Adds all modified/created files to the staging area (prepares them to be committed).
git add .

4. Commits the changes with a message (a snapshot of your current work)
git commit -m "Your commit message"

5. Links your local repo to GitHub remote repo. Replace with your actual repo URL.
git remote add origin https://github.com/yourusername/your-repo.git

6. Verifies the connected remote repository.
git remote -v

7. Pushes your local code to GitHub’s main branch for the first time (the -u links your
local and remote branch).
git push -u origin main

8. Pushes changes after the initial -u is set.
git push

9. Pulls the latest code from GitHub into your local project. Resolves if others have
updated the repo.
git pull

10. Downloads a GitHub repo to your local system.
git clone https://github.com/username/repo.git

11. Shows the status of your files (tracked, modified, untracked).
git status

12. Shows commit history.
git log

13. Shows the changes between commits or your working directory and the last commit.
git diff

14. Lists all branches and highlights the current one.
git branch

15. Creates a new branch.
git branch branch_name

16. Switches to another branch.
git checkout branch_name

17. Merges another branch into your current branch.
git merge branch_name

18. Discards changes in the working directory (uncommitted).
git restore filename

19. Unstages a file (removes it from staging area)
git reset HEAD filename

20. Resets the entire project to the last commit (DANGEROUS!).

Example Flow to Upload Your Webpage to GitHub
cd your-project-folder
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/username/repo-name.git
git branch -M main
git push -u origin main
GitHub Container Registry (GHCR) using GitHub

Actions

Docker file:
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]

git reset --hard

21. Temporarily saves your work and resets working directory.
git stash

22. Restores the saved stash.
git stash pop

23. Tags a version release (useful in production).
git tag v1.0

# app.py
from flask import Flask, jsonify
import datetime
import random
app = Flask(name)
@app.route("/")
def home():
return "
🚀 DevOps Dashboard API
Try /status to see CI/CD pipeline info.
@app.route("/status")
def status():
stages = ["Build", "Test", "Deploy"]
results = ["Success", "Failed", "Running", "Queued"]
if name == "main":
app.run(host="0.0.0.0", port=5000)

# requirements.txt

Flask==2.3.2

# .github/workflows/docker-buid.yml

pipeline_data = {
"pipeline_id": random.randint(1000, 9999),
"project": "DevOps-Demo",
"status": random.choice(results),
"last_run": datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
"stages": {
stage: random.choice(results) for stage in stages
}
}
return jsonify(pipeline_data)
name: Docker CI/CD
on:
push:
branches: [main] # Triggers when pushing to the main branch
jobs:
build-and-push:
runs-on: ubuntu-latest
Save Docker name and password in Secrets
Secret Name Value
DOCKER_USERNAME uname
DOCKER_PASSWORD (your Docker password or token)
steps:
- name: Checkout source code
uses: actions/checkout@v3
- name: Set up Docker Buildx
uses: docker/setup-buildx-action@v3
- name: Log in to Docker Hub
uses: docker/login-action@v3
with:
username: ${{ secrets.DOCKER_USERNAME }} # -> tenet00
password: ${{ secrets.DOCKER_PASSWORD }} # -> DOCKER?/TENET^NOTREALLY (as
secret)
- name: Build and push Docker image
uses: docker/build-push-action@v5
with:
context: .
push: true
tags: tenet00/testforactions:latest

Hosting :

https://railway.app
https://render.com

# Day 7

CI (Continuous Integration) --> A development practice where developers frequently merge code changes into a shared
repository. Each merge triggers automated builds and tests to detect issues early.

CD (Continuous Deployment / Continuous Delivery) --> 
Continuous Delivery: Automatically prepares code for release to production but
requires manual approval.

Continuous Deployment: Automatically releases every successful change to
production without human intervention.

Pipeline --?> A set of automated steps to build, test, and deploy code. It defines the flow from code
commit to production deployment, often consisting of multiple stages (build → test →deploy).

Docker Hub --> A cloud-based registry service by Docker where users can find, share, store, and manage
Docker container images.

Private Registries --> Docker image repositories that are not public. Organizations use them to securely store
and distribute proprietary images (e.g., Amazon ECR, GitHub Container Registry, Harbor).

Pushing and Pulling Images --> Push: Upload a local Docker image to a remote registry.
Pull: Download a Docker image from a registry to your local machine.

🏗️ Multi-Stage Builds --> A Dockerfile technique where multiple FROM instructions are used to create cleaner,
smaller images by separating build and runtime environments. Great for optimizing image
size and security.

GitHub Actions Basics --> Workflows: YAML files that define automated processes (CI/CD).
                          Jobs: A group of steps that run in the same environment.
                          Steps: Individual tasks like checking out code, installing dependencies, or running tests.
                          Triggers: Events that initiate workflows, like push , pull_request , or schedule .

Docker Deployment Methods --> Local Deployment: Running Docker containers on your development machine or onprem
servers.
Cloud Deployment: Deploying containers on cloud platforms (AWS, Azure, GCP)
using services like ECS, AKS, GKE, or AppRunner.

Blue-Green Deployment --> Maintains two environments (Blue and Green). One is live while the other is idle. You
deploy to the idle one and switch traffic to it once verified, ensuring zero downtime.

Canary Deployment --> Releases new updates to a small subset of users before rolling it out to everyone. It’s a
way to test in production without impacting all users.

Rolling Deployment --> Updates instances in batches without downtime. Gradually replaces old versions with
new ones, reducing risk while keeping the system available.

**Cloud Provisioning Basics**

EC2 (Elastic Compute Cloud): A virtual server in AWS used to run applications.
Firewall Rules: Security rules that control inbound/outbound traffic to instances.
Ports: Communication endpoints (e.g., port 80 for HTTP, 443 for HTTPS, 22 for SSH)
that must be open for specific services to work.

# Day 8

Installation on Portswigger using link :- https://portswigger.net/burp/communitydownload 

![7](https://github.com/user-attachments/assets/f6251fec-d001-4757-a6fd-7d265fcfbc78)

# Day 9

Study about Security in Github 

Step 1: Creating repository with Name CodeQL and add some files 

 
![8](https://github.com/user-attachments/assets/b36f8ad1-e228-44ec-9287-492e85a711b5)

.github/workflows/codeql-analysis.yml

Code : name: "CodeQL"

on:
  push:
    branches: [ "main" ]
  pull_request:
    # The branches below must be a subset of the branches above
    branches: [ "main" ]
  schedule:
    - cron: '0 3 * * 1'  # every Monday at 3 AM

jobs:
  analyze:
    name: Analyze
    runs-on: ubuntu-latest

    permissions:
      actions: read
      contents: read
      security-events: write

    strategy:
      fail-fast: false
      matrix:
        language: [ 'python' ]

    steps:
    - name: Checkout repository
      uses: actions/checkout@v4

    - name: Initialize CodeQL
      uses: github/codeql-action/init@v3
      with:
        languages: ${{ matrix.language }}

    - name: Autobuild
      uses: github/codeql-action/autobuild@v3

    - name: Perform CodeQL Analysis
      uses: github/codeql-action/analyze@v3

crypto_script.py

Code : from cryptography.fernet import Fernet

# Generate and save a key
def generate_key():
    key = Fernet.generate_key()
    with open("secret.key", "wb") as key_file:
        key_file.write(key)

# Load the previously generated key
def load_key():
    return open("secret.key", "rb").read()

# Encrypt a message
def encrypt_message(message: str, key: bytes) -> bytes:
    f = Fernet(key)
    encrypted = f.encrypt(message.encode())
    return encrypted

# Decrypt a message
def decrypt_message(encrypted_message: bytes, key: bytes) -> str:
    f = Fernet(key)
    decrypted = f.decrypt(encrypted_message)
    return decrypted.decode()

if __name__ == "__main__":
    generate_key()
    key = load_key()

    original_message = "TopSecret123"
    encrypted = encrypt_message(original_message, key)
    print(f"Encrypted: {encrypted}")

    decrypted = decrypt_message(encrypted, key)
    print(f"Decrypted: {decrypted}")

flawed.py

Code : from Crypto.Cipher import AES
import hashlib

# 🚫 Hardcoded secret key
SECRET_KEY = 'my_weak_secret'  # CodeQL will detect this as hardcoded secret

# 🚫 Weak hash function (MD5)
def get_md5_hash(data):
    return hashlib.md5(data.encode()).hexdigest()

# 🚫 Using ECB mode (Electronic Codebook)
def encrypt_message(message):
    key = SECRET_KEY.ljust(16)[:16].encode()  # force to 16 bytes
    cipher = AES.new(key, AES.MODE_ECB)
    padded_message = message + ' ' * (16 - len(message) % 16)  # naive padding
    encrypted = cipher.encrypt(padded_message.encode())
    return encrypted

def decrypt_message(encrypted):
    key = SECRET_KEY.ljust(16)[:16].encode()
    cipher = AES.new(key, AES.MODE_ECB)
    decrypted = cipher.decrypt(encrypted).decode().strip()
    return decrypted

if __name__ == "__main__":
    message = "SensitiveData123"
    
    # Hashing (bad practice: MD5)
    print("MD5 Hash:", get_md5_hash(message))

    # Encryption (bad practice: ECB mode, hardcoded key)
    encrypted = encrypt_message(message)
    print("Encrypted:", encrypted)

    decrypted = decrypt_message(encrypted)
    print("Decrypted:", decrypted)

Ste 2 : Going to security and inside Code scanning

![9](https://github.com/user-attachments/assets/78981175-f85f-4d3c-a59a-36113060be70)
