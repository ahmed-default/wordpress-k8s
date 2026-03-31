#  WordPress Deployment with GitLab CI/CD & S3 Bucket Backup

A simple and automated project to run a WordPress site on a Kubernetes cluster (K3s). It includes a database, persistent storage, and automatic backups everyday.


![WordPress project](./images/wp_photo.PNG)



##  What this project does:
1.  **Automation:** Deploys the entire website automatically using GitLab CI/CD.
2.  **Auto-Scaling (HPA):** Uses **HorizontalPodAutoscaler** to handle traffic.
    * **Min Replicas:** 2 pods.
    * **Max Replicas:** 5 pods.
    * **Target:** Scales up when CPU usage reaches 70%.
3.  **Storage:** Uses a Persistent Volume (PVC) so your database data is never lost.
4.  **Security:** All passwords and AWS keys are hidden in GitLab Secrets.
5.  **Backup:** A daily task (CronJob) uploads your database to AWS S3 Bucket.

---

##  Infrastructure Components

* **Namespace:** `wordpress-ns` (keeps everything organized).
* **Database:** MariaDB 10.6 (connected via `db-service`).
* **Application:** WordPress (connected via `wp-service`).
* **Ingress:** Traefik (makes the site reachable at `wp.local`).
* **Scaling:** `wp-hpa` for automatic pod management.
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
2.  Deploy the MariaDB Database.
3.  Deploy the WordPress Website.

---

##  Verification
To see your website:
1. The Deployment Pipeline
When you push to the main branch, the GitLab pipeline will automatically start. This ensures a consistent and repeatable deployment process.



![GitLab Pipeline Success](./images/wp3.PNG)




2.  Accessing the Site (Login Page)
After the pipeline finishes, add the entry to your hosts file ([Master-IP] wp.local). Then, you can access the standard WordPress login page.



![WordPress Login Page](./images/wp.PNG)




3.  Successful Login (The Dashboard)
Use the credentials you configured to log in. You will then see the WordPress Dashboard, meaning the application is connected to the database and working correctly.



![WordPress Dashboard](./images/wp2.PNG)



4.  Database Backups (AWS S3)
To ensure data safety, the system performs a daily backup. You can verify that the SQL dumps are being uploaded correctly to your S3 bucket. 



![AWS S3 Database Backups](./images/s3.PNG)



---
