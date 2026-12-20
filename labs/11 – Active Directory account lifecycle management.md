# Lab 11 – Active Directory Account Lifecycle Management

I handled three account changes under HR ticket #4521 in Server Academy’s simulated domain. I used Active Directory Users and Computers on SADC01 to disable, enable and delete accounts.

## 1. Kevin Martinez – Disable the Account

I located Kevin in the Sales OU and disabled his account on his last day. Active Directory confirmed the change.

<img width="1043" height="784" alt="image" src="https://github.com/user-attachments/assets/094c7944-38da-44d6-b019-2b45de92c455" />

### Record the HR Request

I entered Disabled per HR ticket 4521 in the Description field on Kevin’s General tab. This gives the next technician a reference for the decision to disable the account.

<img width="1054" height="788" alt="image" src="https://github.com/user-attachments/assets/1e10a03c-5d2b-4f48-8668-1b37e6901c77" />

## 2. Sarah Thompson – Enable the Account

Sarah was returning from leave. I found her existing account in the Marketing OU, enabled it and checked the confirmation message.

<img width="1043" height="782" alt="image" src="https://github.com/user-attachments/assets/e558806d-0c46-4642-817f-16e432590b52" />

## 3. Brian Lee – Delete the Account

HR requested removal of Brian’s previously disabled account. I checked the Disabled Users OU and verified his name in the confirmation dialog before approving the deletion.

<img width="1055" height="788" alt="image" src="https://github.com/user-attachments/assets/f1d8f5d0-be9c-4d70-978e-b5065d28a80f" />

## Verification

The Disabled Users OU was empty after I removed Brian’s account. Server Academy marked all five steps complete.

<img width="1892" height="888" alt="image" src="https://github.com/user-attachments/assets/98a0d950-a9a6-44c2-b9e7-bf4b21c7580b" />

## What I Learned

Disabling an account preserves it for possible reactivation. Sarah’s return showed why that matters. For Brian, I checked both the HR request and the account name before deleting the directory object.
