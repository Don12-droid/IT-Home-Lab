# Lab 13 – Moving users and computers between Active Directory OUs

I used Active Directory Users and Computers (ADUC) in Server Academy’s simulated domain to move three user accounts and one computer account. I also created an organizational unit (OU) for interns.

## 1. Transfer Tom Baker to Marketing

I selected Tom’s account in **Sales**, chose **Move** and selected **Marketing** under Server Academy.

<img width="1047" height="785" alt="image" src="https://github.com/user-attachments/assets/0a64157d-e7db-43a3-9f36-f2249aabd1c7" />

### Verify the transfer

I opened the Marketing OU and confirmed that Tom Baker appeared as a user. Liam Nguyen was also listed here before I moved him to the new Interns OU later in the lab.

<img width="1046" height="784" alt="image" src="https://github.com/user-attachments/assets/949f9404-0af1-49b6-b496-5f61fcd0865d" />

## 2. Relocate Nina Rossi’s disabled account

Nina’s account was already disabled when I found it in **Accounting**. I moved it to **Disabled Users** to keep former employees’ accounts together. An OU named Disabled Users does not disable accounts on its own.

<img width="1052" height="785" alt="image" src="https://github.com/user-attachments/assets/f755d197-43ab-47c9-bbd5-2a4069c21205" />

## 3. Move the laptop to Workstations

I located the computer account **WS-SALES-07** in **New Computers** and selected **Workstations** as its destination. I used the lab’s workstation OU even though the laptop’s name included Sales.

<img width="1043" height="785" alt="image" src="https://github.com/user-attachments/assets/087e2f24-8b24-4a05-8734-c07c53f5e28d" />

## 4. Create an OU for interns

I created **Interns** directly under **Server Academy**. I checked the directory tree to confirm that Interns appeared alongside Marketing and Sales before moving Liam’s account.

<img width="1039" height="781" alt="image" src="https://github.com/user-attachments/assets/c244e09e-41e0-471a-bfb3-b83185233c69" />

## 5. Move Liam Nguyen and verify completion

I moved Liam from **Marketing** to **Interns**, opened the new OU and confirmed that his account appeared there. Server Academy marked all six steps complete.

<img width="1880" height="897" alt="image" src="https://github.com/user-attachments/assets/57ea3dc3-56d7-43cb-af1b-bd0b3624de02" />

## What I learned

Tom’s transfer involved two separate changes. In Lab 12, I removed his Sales Team membership. In this lab, I moved his account to Marketing. The move can affect which Group Policies apply, but it does not automatically add him to the Marketing Team security group.
