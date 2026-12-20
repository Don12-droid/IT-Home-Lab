# Lab 10 – Active Directory password resets and account unlocks

I resolved three simulated help desk tickets in Active Directory Users and Computers (ADUC) on Server Academy’s SADC01 domain controller. I checked each account’s lockout status and whether the user remembered their password before choosing a fix.

| Ticket | Organizational unit | Reported issue | Action taken |
| --- | --- | --- | --- |
| James Wilson | Sales | Knew his password but was locked out | Unlocked the account |
| Emily Davis | Marketing | Forgot her password and was still unlocked | Reset the password |
| Robert Johnson | Accounting | Forgot his password and was locked out | Reset the password, then unlocked the account |

## 1. James Wilson — Account unlock

I opened **Properties → Account** and confirmed that the domain controller reported a lockout. James still knew his password, so I selected **Unlock account** and clicked **OK** to keep his existing password.

![James Wilson’s Account tab showing a lockout with Unlock account selected before saving](images/lab-10/01-james.webp)

## 2. Emily Davis — Password reset

The **Reset Password** dialog showed that Emily’s account was already unlocked. I set a temporary password and kept **User must change password at next logon** selected. I left the unlock box unchecked.

![Emily Davis’s password reset dialog with masked fields, unlocked status and a required password change](images/lab-10/02-emily.webp)

## 3. Robert Johnson — Password reset followed by an unlock

I reset Robert’s password first. Active Directory confirmed the change, but that message only verified the password reset.

![Active Directory confirming Robert Johnson’s password change](images/lab-10/03-robert-reset.webp)

I reopened **Properties → Account** and found that Robert was still locked out. I selected **Unlock account**, kept the required password change at next logon enabled and clicked **OK**.

![Robert’s Account tab after the reset, showing the remaining lockout and both options selected before saving](images/lab-10/04-robert-unlock.webp)

## Verification

Server Academy marked all five steps complete and confirmed that all three simulated tickets were closed.

![Server Academy completion screen showing all five steps in green](images/lab-10/05-completion.webp)

## What I learned

A password reset changes the credential. An unlock clears the lockout. Robert’s ticket showed why I need to check both conditions before closing a sign-in issue. When both actions are needed, ADUC also lets me select **Unlock the user’s account** in the password reset dialog.
