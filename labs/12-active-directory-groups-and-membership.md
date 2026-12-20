# Lab 12 – Active Directory groups and membership

I used Active Directory Users and Computers on Server Academy’s simulated domain controller to create a group for Marketing and update Sales Team membership after two staffing changes.

## 1. Create the Marketing Team group

In the Groups organizational unit (OU), I created **Marketing Team** with **Global** scope and **Security** type. This lets an administrator assign permissions to the group.

<img width="1038" height="781" alt="image" src="https://github.com/user-attachments/assets/fd9b5e85-c427-4d74-aa7b-b5fea59c996c" />

## 2. Verify Marketing Team membership

I added Aisha Patel and Emily Davis to Marketing Team. Under **Marketing Team → Properties → Members**, I checked both names and their directory locations. The group was in the Groups OU while both user accounts remained in the Marketing OU.

<img width="1040" height="786" alt="image" src="https://github.com/user-attachments/assets/b5f2ecb1-756e-4bb6-b7ae-a7ba55384786" />

## 3. Add Maria Garcia to Sales Team

Maria joined Sales, so I added her to the existing **Sales Team** group. I checked the Members tab and found Maria alongside Olivia Brown and Tom Baker. This screenshot shows the list before Tom’s removal.

<img width="1040" height="782" alt="image" src="https://github.com/user-attachments/assets/c06e6638-2688-4493-a63d-9bc07912415d" />

## 4. Remove Tom Baker from Sales Team

Tom changed roles. I checked his name in the removal prompt and confirmed the change. Removing his membership kept his domain account available for his new role.

<img width="1041" height="787" alt="image" src="https://github.com/user-attachments/assets/30891944-3759-416a-b1f8-8ffac4dab20d" />

## Verification

Server Academy marked all six steps complete. The final screen shows Tom’s account still listed in the Sales OU. To check his direct group membership, I would open **Sales Team → Properties → Members**.

<img width="1886" height="894" alt="image" src="https://github.com/user-attachments/assets/fed4a5e7-750b-45de-9fa7-0f75117e6833" />

## What I learned

An OU tells me where an account sits in the directory. A security group can grant access to resources. During a role change, I need to check which groups the person still belongs to and whether another group or a direct permission also grants access.
