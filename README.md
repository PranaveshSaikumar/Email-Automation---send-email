# Exercise 10: Email Automation - send email

### Name: Pranavesh Saikumar
### Regno: 212223040149
### Date: 10-11-2025

## Aim:
To automate sending an email from a Gmail account using UiPath.

## Procedure:

Step 1: Open UiPath Studio and create a new process.

Step 2: Install necessary packages: Go to Manage Packages → Official → install UiPath.Mail.Activities.

Step 3: Drag and drop the “Send SMTP Mail Message” activity onto the workflow.

Step 4: Configure Gmail SMTP settings:

Server: smtp.gmail.com

Port: 587

Email: <your Gmail address>

Password: <your Gmail app password> 

SecureConnection: StartTls

Step 5: Fill in email details:

To: Recipient email address

Subject: Email subject

Body: Email content

Step 6: Run the workflow to send the email.

Step 7: Check the recipient’s inbox to verify that the email is sent successfully.

## Workflow:

<img width="934" height="499" alt="Screenshot 2025-11-10 092049" src="https://github.com/user-attachments/assets/5d1d1121-d530-4bcf-bd62-ca613d65c534" />

## Output:

<img width="638" height="378" alt="image" src="https://github.com/user-attachments/assets/d7d5ef50-147e-4994-9ec9-81afdd0d1525" />

## Result:
The email is sent successfully from the Gmail account to the recipient, and the recipient receives the email in their inbox.

