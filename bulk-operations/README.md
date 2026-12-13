# Microsoft Entra ID Bulk Operations

## OVERVIEW<br>
Create & manage group memberships in Microsoft Entra ID using CSV files.

## OBJECTIVES

- Bulk create user accounts.
- Bulk delete user accounts.
- Create a security group.
- Import group members using a CSV file.
- Verify the results of bulk operations.

## IMPLEMENTATION

### 1. Bulk Create User Accounts

- Downloaded template and updated the CSV file with user account information.
- Uploaded the CSV file to create multiple users.
- Verified the accounts appeared in the Users directory.

<img width="1160" height="1752" alt="bulk-operations-01" src="https://github.com/user-attachments/assets/4de55074-c361-472b-b1ab-58fc9f70d673" />


### 2. Bulk Delete User Accounts

- Downloaded template and updated the bulk delete CSV file.
- Uploaded the CSV file to delete the selected account.
- Verified the account was removed from the active Users directory.

<img width="944" height="1166" alt="bulk-operations-02" src="https://github.com/user-attachments/assets/f7b90e45-93a1-4192-b72a-a7e1d81a68fc" />


### 3. Create a Security Group

- Created a group; selected "Security" as the Group Type.
- Verified the group was created.

<img width="853" height="1177" alt="bulk-operations-03" src="https://github.com/user-attachments/assets/0335fd08-bc23-47f8-b3e2-31c5f9b6ff58" />


### 4. Bulk Import Group Members

- Downloaded the group member import CSV template.
- Updated the template with user information.
- Uploaded the CSV file to import group members.
- Verified the imported members appeared in the group.

<img width="1321" height="1941" alt="bulk-operations-04" src="https://github.com/user-attachments/assets/03a7bd62-84d4-4d5e-be86-c86b2c9363d2" />


## SECURITY CONCEPTS

- **Bulk Provisioning:** Creating multiple user accounts
- **Bulk Deprovisioning:** Removing user accounts using
  a CSV-based operation.
- **Group Membership Management:** Managing user
  membership in security groups.
- **Data Accuracy:** Ensuring CSV files contain the
  correct user information before processing.
- **Verification:** Confirming administrative operations
  completed successfully.

## CHALLENGES & TROUBLESHOOTING

- **Error Submitting CSV**
  - Repeated submission errors occurred during the Microsoft Entra ID bulk user import using the appended CSV template, even though no syntax, header, or formatting discrepancies were present in the file.
     - Saved the file under a new filename to force a fresh file state/encoding check upon upload. The renamed CSV passed validation immediately and processed without further errors.


## LESSONS LEARNED

- When troubleshooting valid CSV templates that repeatedly fail portal validation, renaming or re-saving the file as a clean copy can resolve hidden file-lock, caching, or metadata conflicts.
