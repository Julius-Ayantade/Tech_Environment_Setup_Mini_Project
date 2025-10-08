# Tech Environment Setup
***

## Introduction


This project provides detailed instructions for installing essential software tools such as Git, Visual Studio Code (VScode), Virtual box, etc, alongside creating necessary accounts such as AWS and GitHub. Each section is carefully linked to official sources for downloads and account setups, ensuring both ease access and security.


## Project Prerequisites

+ Completion of Tech Environment Setup Courses.
  
+ **Internet Connection:** Required for accessing cloud services, documentation, and online repositories.
  
+ **Computer:** Adequate performance to run virtual machines and containers (minimum 8GB RAM recommended). 64 bit Architecture is highly recommended.
  

## Tools needed to be installed

1. Visual Studio Code (VScode).
   
2. Git.
   
3. Virtual box.
   
4. Ubuntu on Virtual box (Windows).
   

## Accounts to be created

1. GitHub account.
   
2. AWS (Amazon Web Services).
   

## Installing Software Tool (Windows)

#### 1. Visual Studio Code (VScode)


VScode is a poerful, lightweight, and versatile code editor developed by Microsoft. It is designed for a wide range of programming languages and development tasks. Its vast extension marketplace allows users to customize the editor with additional tools, debuggers, and themes, making it adaptable to various development workflows. VScode is available across Windows, macOS, and Linux. It is widely prasied for its speed, flexibility, and robust features, making it a top choice among developers.


+ Download vscode: log in to https://code.visualstudio.com



![sudo](./img/1.vscode_download.png)



+ Click "Download for Windows"
  
+ **Run Installer** by locating the downloaded.exe file, double-click to run the installer.
  
+ **Wizard:** Click "Next" through the installation wizard. Click next to all the remaining prompt.
  
+ **Install:** Lastly, click install to complete the installation. When installation is complete, click "Finish" to complete the installation.
  
+ **Launching VScode:** Open from Start Menu or search for VScode from the windows app.

If your installation is successful, it will have the following look after launching. It might be slightly different, but does not matter.



![sudo](./img/2.vscode_launching.png)



#### 2. Git Installation on Windows


+ Download Git: log in to https://git-scm.com

+ Click "Download" to download the Git Installer for Windows.



![sudo](./img/3.git_download.png)



+ **Run Installer:** Locate the downloaded.exe file, double-click to run the installer.
  
+ **Install:** follow the "Next" prompt and finally click install to complete the installation. When installation is complete, click "Finish" to complete the installation.

+ **Launch Git:** Open terminal and type git --version and press "Enter" to verify that git has been installed.

If your installation is successful, it will have the following look or slightly different after launching it.



![sudo](./img/4.git_launching.png)



#### 3. Virtual Box


+ Log in to https://www.virtualbox.org/wiki/Downloads
  
+  On the web page, click "Download" and select the windows hosts version.



![sudo](./img/5.virtualbox_download.png)

  

+ **Run Installer:** Locate the downloaded.exe file, double-click to run the installer.
  
+ **Wizard:** Click "Next" through the installation. Click "Next" to all the remaining prompt and leave every option to "default".

+ **Install Virtual box:** Lastly, click install to complete the installation. When installation is complete, click "Finish".
  
+ **Launching Virtual box:** Open from the Start Menu or use the desktop shortcut to search for Virtual box.

If your instalation is successful, it will have the following look or slightly different after launching it.



![sudo](./img/6.virtualbox_launching.png)



#### 4. Ubuntu (Linux Distro) on Virtual box


+ Log in to https://ubuntu.com/download/desktop
  
+ On the web page, click download Ubuntu desktop ISO file.



![sudo](./img/7.ubuntu_download.png)



+ **Virtual box:** Launch your already installed virtual box.
  
+ **Create a New Virtual Machine:** To create a new VM, click on NEW or Plus symbol at the top center of the virtual box window.
  
+ **Configure the virtual machine:** Choose Linux as the type, and Ubuntu as the version. Allocate at least 2GB of RAM for the virtual machine. Create a virtual hard disk, choosing either dynamic or fixed size but "dynamic" is recommended.
  
+ **Select on Installation file:** Choose the ubuntu.iso file that you downloaded from ubuntu website.
  
+ **Start the Virtual Machine:** Launch the virtual machine and start the ubuntu installation process.
  
+ **Install Ubuntu:** Follow the on-screen instructions to install Ubuntu, configuring language, keyboard, user account, etc.
  
+ **Complete Installation:** Remove the installation media when prompted. Power off the virtual machine and ubuntu will boot to desktop as shown below. You can then enter the login credentials that you created during the installation.



![sudo](./img/8.ubuntu_complete_installation.png)




## Creating GitHub and AWS Account


Please note that account creation has nothing to do with the type of OS that you use, since you are dealing with third-party website.


## GitHub Account


+ Log in to https://github.com



![sudo](./img/9.github_account.png)



+ **Sign Up:** On the GitHub homepage, click on "sign up for GitHub" button.
  
+ **Enter Your Information:** Fill out the required information on the sign up page. This typically includes your username, email address, and password. Choose a strong and secured password.
  
+ **Verify Your Email:** After entering your information, GitHub will ask you to verify your email address. Check your email inbox for a verification message from GitHub and click on the verification link.
  
+ **Complete the CAPTCHA:** GitHub may ask to complete a CAPTCHA to ensure that you are not a robot. Follow the instructions to prove you are a human.
  
+ **Choose a Plan:** GitHub offers free plans for public repositories and paid plans for private repositories. Choose the plan that best suits your needs. For beginners, the free plan is usually sufficient.
  
+ **Tailor Your Experience (Optional):** GitHub may ask you to answer a few questions to tailor your experience. You can choose to answer them or skip this step.
  
+ **Welcome to GitHub:** Once you have completed the above steps, you should be redirected to your new GitHub account. Congratulations! You now have a GitHub account.
  
+ **Explore GitHub:** Take some time to explore the GitHub platforms. Familiarize yourself with the interface, and you can start by creating a new repository if you have a project in mind.



![sudo](./img/10.github_dashboard.png)



## Amazon Web Services (AWS) Account


+ **Visit the AWS Free Tier Page:** Log on to <mark>AWS website to learn about the services available in the free tier and start the signup process.



![sudo](./img/11.aws_account.png) 



+ **Click "Create an AWS Account":** On the AWS Free Tier page, click on the "Create a free account" button.

Sign in or Create a new account. If you already have an Amazon account, you can proceed to sign in. If not, you will need to create a new account.

+ **Provide account information:** Fill in the necessary account information, including your contact information and payment details. Note that you will be required to provide valid credit/debit card information, even though you won't be charged unless you exceed the free tier limits. You will be required to have a minimum of 1 usd in your card.

+ **Verify Your Identity:** Follow the steps to verify your identity. This may involve receiving a phone call or entering a verification code sent to your email or phone.
  
+ **Choose a support plan:** AWS offers a free support plan, but you can choose to upgrade to a paid plan if you prefer. For the free tier, the basic suport plan is usually sufficient.
  
+ **Enter payment information:** As part of the account setup, you'll need to enter a valid credit/debit card information. AWS uses this for identity verification and to prevent abuse of the free tier resources.
  
+ **Review and confirm:** Review the information you provided, read the terms and conditions, and confirm your agreement.
  
+ **Wait for approval:** It might take a short while for your account to be approved. Once approved, you'll receive a confirmation email.
  
+ **Access the AWS Management Console:** After receiving confirmation, log in to the AWS Management Console using your new account credentials.
  
+ **Explore the AWS Free Tier services:** AWS offers a variety of services within the free tier, including EC2 (Elastic Compute Cloud), S3 (Simple Storage Service), and more. Make sure to explore and understand the limitations of each service within the free tier.
  
+ **Account Security:** Always keep your account secure using options such as Passkey or security key, Authenticator app, or using a hardware TOTP Token.



![sudo](./img/12.aws_account_creation_success.png)



![sudo](./img/13.aws_sign_in.png)



![sudo](./img/14.aws_security.png)








