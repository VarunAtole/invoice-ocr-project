# FAQ: Custom Build and Additional Resources

This document addresses common issues, additional resources, and useful guides for building and managing the system using Docker, as well as solutions for specific challenges like email sending, LDAP authentication, and more.

## Table of Contents
1. [AWS Error](#aws-error)
2. [Sending Emails](#sending-emails)
3. [LDAP Authentication](#ldap-authentication)
3. [Set up Ollama](#set-up-ollama)
3. [Illegal instruction using lang ch in Paddle](#illegal-instruction-using-lang-ch-in-paddle)



## AWS Error

### No Space on Device:
This error indicates that your EBS (Elastic Block Store) volume is full. You need to increase the size of your EBS volume.

For detailed instructions, refer to this AWS knowledge center article:  
[Increase EBS Volume Size](https://repost.aws/knowledge-center/ebs-volume-size-increase)

### Ubuntu AWS instance reachability check failed

- Reboot instance
- Wait 1 2 mins
- Try access the instance via SSH
    
    ```shell
    ssh -i /path/to/your-key.pem username@public-ip
    ```
https://stackoverflow.com/a/77547382/25622773

---

## Sending Emails

To send emails using Python, follow this guide:  
[How to Send Emails with Python](https://viblo.asia/p/gui-mail-voi-python-bWrZn7Mrlxw)

### Gmail Setup:
1. **Set up an App Password in Gmail:**
   - Go to your Google Account.
   - Select **Security** on the left-hand side.
   - Under "Signing in to Google," if you have 2-Step Verification enabled, select **App Passwords**.
   - Create a new App Password and use this password instead of your regular Gmail password in the email script.

---

## LDAP Authentication

For LDAP authentication using FastAPI, explore the following resources:

- **LDAP3 FastAPI Authentication:**  
  A simple authentication implementation using FastAPI and LDAP:  
  [LDAP3 FastAPI Auth GitHub Repository](https://github.com/RetributionByRevenue/LDAP3-fastapi-auth-simple)

- **Online LDAP Test Server:**  
  Test your LDAP configuration using an online test server:  
  [Forumsys Online LDAP Test Server](https://www.forumsys.com/2022/05/10/online-ldap-test-server/)

---

## Set up Ollama

- ollama: https://ollama.com/blog/ollama-is-now-available-as-an-official-docker-image
- ollama github: https://github.com/ollama/ollama

1. To install Ollama on docker: follow the instruction here based on your hardware (the OS asn CPU or GPU): https://ollama.com/blog/ollama-is-now-available-as-an-official-docker-image
2. Run this command to download the model
``` bash
docker exec -it ollama ollama run llama3.1:8b
```

- All the models available [here](https://ollama.com/search)


## Illegal instruction using lang ch in Paddle

  ```shell
  GraphPatternDetector::PDNodeCompare, std::allocator<std::pair<paddle::framework::ir::PDNode* const, paddle::framework::ir::Node*> > > const&, paddle::framework::ir::Graph*)>)
  2024-10-03T07:43:01.546387878Z 
  2024-10-03T07:43:01.546391528Z ----------------------
  2024-10-03T07:43:01.546395211Z Error Message Summary:
  2024-10-03T07:43:01.546398806Z ----------------------
  2024-10-03T07:43:01.546403060Z FatalError: `Illegal instruction` is detected by the operating system.
  2024-10-03T07:43:01.546406784Z   [TimeInfo: *** Aborted at 1727941381 (unix time) try "date -d @1727941381" if you are using GNU date ***]
  2024-10-03T07:43:01.546410723Z   [SignalInfo: *** SIGILL (@0x7682e348331a) received by PID 7 (TID 0x76829a6006c0) from PID 18446744073227744026 ***]
  2024-10-03T07:43:01.546414527Z 
  2024-10-03T07:43:02.258236787Z Illegal instruction (core dumped)
  ```

  https://github.com/PaddlePaddle/PaddleOCR/issues/11597

  https://github.com/PaddlePaddle/PaddleOCR/blob/main/doc/doc_en/multi_languages_en.md

  Must use t3 instance

  ## How to take openAI key
  - Create account and add payment method for [OpenAI](https://platform.openai.com/)
  - Navigate to [API key](https://platform.openai.com/settings/organization/api-keys)
  - Click `Create new secret key` and add that key to `.env` file
  - OPENAI_API_KEY=`your-key`


 ## How to take Gmail key to send email

#### **1. Enable 2-Step Verification for Your Gmail Account**
Google requires 2-Step Verification to generate an App Password.
- Go to your [Google Account settings](https://myaccount.google.com/).
- Navigate to **Security** > **2-Step Verification**.
- Follow the prompts to enable it (e.g., using your phone number or authenticator app).

#### **2. Generate an App Password**
An App Password is a 16-character code that allows apps to access your Gmail account securely.
- In your Google Account settings, go to **Security** > **App Passwords** (you may need to sign in again).
- Select **App** > **Mail** and **Device** > **Other** (e.g., name it "SMTP App").
- Click **Generate**. Copy the 16-character password (e.g., `xxxx xxxx xxxx xxxx`) and save it securely.