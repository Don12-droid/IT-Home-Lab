# Lab 10 – Active Directory password resets and account unlocks

I resolved three simulated help desk tickets in Active Directory Users and Computers (ADUC) on Server Academy’s SADC01 domain controller. I checked each account’s lockout status and whether the user remembered their password before choosing a fix.

## 1. James Wilson — Account unlock

I opened **Properties → Account** and confirmed that the domain controller reported a lockout. James still knew his password, so I selected **Unlock account** and clicked **OK** to keep his existing password.

<img width="1046" height="783" alt="image" src="https://github.com/user-attachments/assets/dad55d06-9018-4826-afeb-4f8797da51c0" />

## 2. Emily Davis — Password reset

The **Reset Password** dialog showed that Emily’s account was already unlocked. I set a temporary password and kept **User must change password at next logon** selected. I left the unlock box unchecked.

<img width="1041" height="786" alt="image" src="https://github.com/user-attachments/assets/64e82ce8-5379-4074-9634-dcfc4af30c38" />

## 3. Robert Johnson — Password reset

I reset Robert’s password first. Active Directory confirmed the change, but that message only verified the password reset.

<img width="1043" height="783" alt="image" src="https://github.com/user-attachments/assets/30748f0d-132b-40d4-a4fc-c43a6c47580c" />

### Follow-up — Account unlock

I reopened **Properties → Account** and found that Robert was still locked out. I selected **Unlock account**, kept the required password change at next logon enabled and clicked **OK**.

<img width="1052" height="785" alt="image" src="https://github.com/user-attachments/assets/1a4da52d-1941-4e13-9224-e1d3f0c797a2" />

## Verification

Server Academy marked all five steps complete and confirmed that all three simulated tickets were closed.

<img width="1876" height="898" alt="image" src="https://github.com/user-attachments/assets/48f1a02f-3730-4229-9cfd-94d2f65201f7" />

## What I learned

A password reset changes the credential. An unlock clears the lockout. Robert’s ticket showed why I need to check both conditions before closing a sign-in issue. When both actions are needed, ADUC also lets me select **Unlock the user’s account** in the password reset dialog.






