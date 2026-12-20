# Lab 14 – Active Directory onboarding and offboarding

I completed two simulated HR tickets in Server Academy’s Active Directory lab without a step-by-step walkthrough. I provisioned a new sales representative and disabled a departing employee’s account while retaining the directory record.

## Ticket 1 – Onboard Carlos Rivera

I created **crivera** in the **Sales** organizational unit (OU). I set a temporary password and required Carlos to change it at first sign-in. The wizard summary shows the destination, logon name and password setting.

<img width="1057" height="786" alt="image" src="https://github.com/user-attachments/assets/97620fb8-7224-4289-a082-92c8ca6fa778" />

### Assign and verify group memberships

I set Carlos’s job title to **Sales Representative** and added him to **Sales Team** and **VPN Users**. I opened **Member Of** to verify both groups against the request. Carlos’s account was in Sales, while the two groups were in the Groups OU.

<img width="1054" height="786" alt="image" src="https://github.com/user-attachments/assets/2c8c49fd-5ed3-4b39-999a-392615aa5c7d" />

## Ticket 2 – Offboard Kevin Martinez

I located Kevin’s account in Sales and selected **Disable Account**. Active Directory confirmed that it disabled Kevin Martinez. I retained the account as requested.

<img width="1044" height="782" alt="image" src="https://github.com/user-attachments/assets/eec6de4b-09fd-4c80-b905-28d7134ec87a" />

### Remove VPN group membership

I opened Kevin’s **Member Of** tab, selected **VPN Users** and removed that membership. The screenshot shows the selection immediately before removal. The project completion screen records the lab’s validation of the requested changes.

<img width="1045" height="788" alt="image" src="https://github.com/user-attachments/assets/99b843f3-bfc0-4e44-b1ac-30395b172361" />

### Document the departure

I entered **Left the company** in the Description field on the General tab. This made the reason for the account change visible in the directory listing.

<img width="1048" height="789" alt="image" src="https://github.com/user-attachments/assets/e814893c-432c-41cb-a458-10773cbc577c" />

### Verify the account location

I moved Kevin’s account from **Sales** to **Disabled Users**. I opened the destination OU and checked the account name and description together.

<img width="1049" height="787" alt="image" src="https://github.com/user-attachments/assets/3d59b6cc-8cce-4e17-8129-6ef0de2a589a" />

## Verification and lessons learned

Server Academy marked all 10 project checks complete. I verified directory settings in the simulation. The exercise did not include a live VPN connection test.

<img width="1876" height="896" alt="image" src="https://github.com/user-attachments/assets/3ee54876-ea61-4aa4-864f-d2e24133baca" />

The two tickets showed why I check account status, group membership and OU placement separately. Carlos needed two explicit group assignments. Kevin’s account remained in the directory after I disabled it, removed the requested membership and moved it.
