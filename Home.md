### ************CloudGenius Node.js CI/CD Pipeline with EKS & Docker 🚀*** 
### Welcome to the CloudGenius Node.js Continuous Integration/Continuous Deployment (CI/CD) pipeline. This project demonstrates a fully automated, production-ready pipeline using Jenkins, Amazon Elastic Kubernetes Service (EKS), and Docker to deploy and manage Node.js applications.

This project offers speed, scalability, and reliability, making it an ideal template for high-performing development teams and cloud-based projects. Whether you're a student or an enterprise client, our solution combines the latest DevOps practices to deliver excellence.

<img width="847" alt="nodejs" src="https://github.com/user-attachments/assets/e00dc785-cd76-4e41-84ce-be4c1968d4d3">



Example pipeline in action

✨ Features
Seamless Git Integration: Pulls code from GitHub and builds on every commit.
Dockerized Builds: Automates the containerization of your Node.js app.
EKS Cluster Management: Automatically provisions and manages a scalable EKS cluster.
AWS Tooling: Integrated AWS CLI and eksctl for efficient cluster and resource management.
Multi-stage Pipeline: Clean, install, build, and deploy phases for smooth and efficient deployment.
Kubernetes Deployment: Applies manifests to EKS for rapid, scalable app deployment.


📋 Pipeline Breakdown
1. Clone Repository
The source code is pulled from the GitHub repository: [CloudGeniuses/NodeJs](https://github.com/CloudGeniuses/NodeJs.git) using Jenkins' Git integration.
2. List Files After Checkout
Ensures that the correct files are fetched from the repository.
3. Clean Up Old Installations
Any previously installed versions of AWS CLI and eksctl are removed to avoid conflicts.
4. Install Tools
Automatically installs the required AWS CLI and eksctl tools for managing EKS clusters.
5. Create EKS Cluster
Verifies the existence of the EKS cluster.
Creates a new EKS cluster with autoscaling capabilities if not already present.
6. Build Docker Image
Builds a Docker image using the Dockerfile in the repository, creating a portable environment for the Node.js app.
7. Push Docker Image
Publishes the Docker image to DockerHub for easy access and deployment.
8. Configure AWS CLI and kubectl
Updates the kubeconfig for interacting with the Kubernetes cluster.
Runs necessary AWS CLI and kubectl commands to verify the cluster status.
9. Deploy to EKS
Deploys the app using Kubernetes manifests to the EKS cluster for scalable and reliable access.
⚙️ Environment Configuration
The pipeline uses the following environment variables:

yaml
Copy code
AWS_REGION: us-east-2
EKS_CLUSTER_NAME: my-eks-genius
DOCKER_IMAGE: cloudgeniuslab/cloudgenius-app
DOCKER_CREDENTIALS: dockerhub-cred
AWS_CREDENTIALS: Aws-cred
AWS_CLI_VERSION: 2.17.46
EKSCTL_VERSION: 0.190.0
DOCKER_PATH: C:\Program Files\Docker\Docker\resources\bin
KUBECONFIG: C:\Users\Isaac\.kube\config
These ensure that the right versions of AWS and Docker are used, and the correct paths and credentials are provided for automation.

🛠️ Prerequisites
Jenkins: Set up with Docker and Kubernetes plugins.
AWS Account: Credentials with appropriate permissions for EKS and Docker.
DockerHub Account: For pushing Docker images.
Kubernetes: For EKS cluster management and app deployment.

🔥 Quickstart Guide
Fork the Repository: Clone the project from [GitHub](https://github.com/CloudGeniuses/NodeJs.git).
Set Up Jenkins: Configure Jenkins with required plugins and credentials.
Run the Pipeline: Start the Jenkins pipeline to watch your app move through the stages of deployment.
Access the App: Once deployed, your app will be live on the EKS cluster, managed through Kubernetes.

🎯 Perfect For

Developers & DevOps Engineers: Automate deployments and scale apps effortlessly with Kubernetes and Docker.
Students & Learners: Gain hands-on experience with cloud-native deployment, Jenkins, and CI/CD pipelines.
Enterprises: Achieve rapid, secure, and scalable deployments using this proven DevOps setup.

🌍 Expanding the Project
This pipeline is easily extendable! You can:

Add security scans before deploying.
Include automated tests to ensure app functionality.
Integrate with Slack or Teams for real-time build notifications.
👥 Contributors
Built with ❤️ by CloudGeniuses to help developers and teams get up and running with modern CI/CD techniques.

🏆 Awards
This pipeline solution is designed to be production-ready and has been recognized for its:

Excellence in DevOps Automation
Best Student Project for simplifying cloud-native deployment.
📧 Contact Us
If you’re interested in working with us or using this setup in your organization, don’t hesitate to get in touch! Whether you’re a student looking to learn or a business looking for the best DevOps practices, we’re here to help!
