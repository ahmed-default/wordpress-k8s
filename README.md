#  WordPress Deployment with GitLab CI/CD & S3 Bucket Backup

A simple and automated project to run a WordPress site on a Kubernetes cluster (K3s). It includes a database, persistent storage, and automatic backups everyday.

##  What this project does:
1.  **Automation:** Deploys the entire website automatically using GitLab CI/CD.
2.  **Scalability:** Runs 2 WordPress containers to handle more traffic.
3.  **Storage:** Uses a Persistent Volume (PVC) so your database data is never lost.
4.  **Security:** All passwords and AWS keys are hidden in GitLab Secrets.
5.  **Backup:** A daily task (CronJob) uploads your database to AWS S3 Bucket.

---

##  Infrastructure Components

* **Namespace:** `wordpress-ns` (keeps everything organized).
* **Database:** MariaDB 10.6 (connected via `db-service`).
* **Application:** WordPress (connected via `wp-service`).
* **Ingress:** Traefik (makes the site reachable at `wp.local`).
* **Backup Script:** Uses `amazon/aws-cli` to dump and upload data.

---

##  How to Setup

### 1. GitLab Variables
Add these variables in **Settings > CI/CD > Variables**:
* `KUBE_CONFIG`: Your cluster access file (Insecure mode).
* `DBSECRETS`: File containing MySQL passwords.
* `AWS_SECRETS`: File containing AWS Access Key and Secret Key.

### 2. GitLab Runner
Make sure you have a **Kubernetes Runner** installed in your cluster with the tag `k8s-runner`.

### 3. Run the Pipeline
Just **Push** your code to the `main` branch. GitLab will:
1.  Setup the Namespace and Secrets.
2.  Start the MariaDB Database.
3.  Start the WordPress Website.

---

##  Verification
To see your website:
1.  Wait for the Pipeline to finish (Green status).
2.  Check the Pods: `kubectl get pods -n wordpress-ns`.
3.  Add the domain to your PC:
    * Open `hosts` file.
    * Add: `[Master-IP] wp.local`.

---
**Happy Deploying! **
