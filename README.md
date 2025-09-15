## **Automating Website Deployment with Jenkins: A Continuous Integration Approach**

In this project, we will explore how to streamline our development workflow by automating routine tasks using Jenkins, a popular open-source automation server widely used for Continuous Integration and Continuous Deployment (CI/CD). We will enhance our existing architecture by integrating a Jenkins server and setting up an automated job. This job will deploy source code changes from Git to our NFS server whenever updates occur.

![jenkins!](/images/jenkins.png)

## Step 1: *Setting Up the Jenkins Server*

1. **Launch an EC2 Instance for Jenkins**

Let us start by creating an AWS EC2 instance based on Ubuntu Server 24.04 LTS. We will name this instance "Jenkins".

![jen32](/images/jen32.jpg)

2. **Install java development Kit(JDK)**

Jenkins is a Java-based application, so we need to install the JDK.

![jen](/images/jen.jpg)

Now, let's update the instance:

```bash
sudo apt update
```
Next, we will download the Jenkins key and add Jenkins repository:

```bash
sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \
https://pkg.jenkins.io/debian/jenkins.io-2023.key
echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc]" \
https://pkg.jenkins.io/debian binary/ | sudo tee \
/etc/apt/sources.list.d/jenkins.list > /dev/null
```
![jen2](/images/jen2.jpg)

Now, let us install Java. Jenkins requires a specific version, so we'll install OpenJDK 17:

```bash
sudo apt install fontconfig openjdk-17-jre
```
![jen3](/images/jen3.jpg)

3. **Install Jenkins**

First, let's update Ubuntu again:

```bash
sudo apt-get update
sudo apt-get install jenkins -y
```
![jen4](/images/jen4.jpg)

Let us make sure Jenkins is up and running:

```bash
sudo systemctl enable jenkins
sudo systemctl status jenkins
```
![jen5](/images/jen5.jpg)

4. **Configure Security Group**
Jenkins uses TCP port 8080 by default. We need to open this port by creating a new inbound rule in the EC2 Security Group.

![jen6](/images/jen6.jpg)

5. **Jenkins Setup**

Access Jenkins through your web browser at http://<Jenkins-Server-Public-IP-Address>:8080.

You will be prompted for an admin password. Retrieve it from the server:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```
![jen7](/images/jen7.jpg)

Next, we will be asked to choose plugins. Select the suggested plugins.

![jen8](/images/jen8.jpg)

![jen9](/images/jen9.jpg)

After the plugins are installed, create an admin user. You'll then see the Jenkins server address.

![jen10](/images/jen10.jpg)

![jen11](/images/jen11.jpg)

![jen12](/images/jen12.jpg)

## ** Step2: Configuring Jenkins for GitHub Integration

Now, we'll set up Jenkins to retrieve source code from GitHub using webhooks.

1. **Enable Github Webhooks**

In your GitHub repository:

- Go to Settings
- Click on Webhooks
- Click "Add webhook"

![jen13](/images/jen13.jpg)

![jen14](/images/jen14.jpg)

2. **Create a Jenkins Freestyle Project**

- In the Jenkins web console, click "New Item"
- Create a "Freestyle project"

To connect our GitHub repository, we need its URL, e.g:

```bash
https://github.com/heritageolaleye/tooling.git
```
![jen15](/images/jen15.jpg)

In the Jenkins project configuration, choose Git (repository) and provide the link to your Tooling GitHub repository along with your credentials.

![jen16](/images/jen16.jpg)

Run the build manually by clicking "Build Now". If everything is set up correctly, you should see a successful build (like Build #1 in the image).
![jen18](/images/jen18.jpg)

![jen19](/images/jen19.jpg)

3. ** Configure Automated Builds**

Let's set up automated builds triggered by GitHub webhooks:

- Click "Configure" for your job/project
- Set up "triggering the job from GitHub webhook"
- Configure "Post-build Actions" to "archive all the files"

![jen20](/images/jen20.jpg)

![jen21](/images/jen21.jpg)

Now, make a change in your GitHub repository (e.g., edit the README.MD file) and push it to the main branch

![jen22](/images/jen22.jpg)

We have now set up an automated Jenkins job that receives files from GitHub via webhook triggers. This method is considered a "push" because GitHub initiates the file transfer when changes are pushed.

By default, artifacts are stored locally on the Jenkins server:

```bash
ls /var/lib/jenkins/jobs/tooling_github/builds/<build_number>/archive/
```
![jen23](/images/jen23.jpg)

## **Step 3: Configuring Jenkins to Copy Files to NFS Server**

Now that we have our artifacts saved locally on the Jenkins server, let's set up Jenkins to copy them to our NFS server.

We will use the "Publish Over SSH" plugin for this task.

1. **Install the Publish Over SSH Plugin**

- On the main dashboard, go to "Manage Jenkins" > "Manage Plugins"
- Click on the "Available plugins" tab
- Search for "Publish over SSH" and install it without restarting.

![jen24](/images/jen24.jpg)

![jen25](/images/jen25.jpg)

2. **Configure Jenkins to Copy Artifacts to NFS Server**

- On the main dashboard, go to "Manage Jenkins" > "System"
- Scroll down to the "Publish over SSH" plugin configuration section

Configure the plugin to connect to your NFS server:

- Provide a private key (content of .pem file used to connect to NFS server via SSH)
- Enter the hostname (private IP address of your NFS server)
- Set the username as "ec2-user" (assuming your NFS server is an EC2 instance with RHEL 9)
- Set the remote directory as "/mnt/apps" (the mounting point for your web servers)

![jen26](/images/jen26.jpg)

![jen27](/images/jen27.jpg)

Configure it to send all files produced by the build to your previously defined remote directory. Use "**" to copy all files and directories.

![jen28](/images/jen28.jpg)

![jen29](/images/jen29.jpg)

Let's disable selinux from NFS server.

```bash
sudo vi /etc/sysconfig/selinux
```
![jen30](/images/jen30.jpg)

Run the build again from the Jenkins GUI. The webhook should trigger a new job, and you should see a success message in the Console Output:

```bash
SSH: Transferred 24 file(s)
Finished: SUCCESS
```
![jen31](/images/jen31.jpg)

If you see the changes you previously made in your GitHub repository, congratulations! Your Jenkins job is working as expected.

This setup now automatically deploys your code changes from GitHub to your NFS server, thus, streamlining your development workflow and enabling continuous integration.

