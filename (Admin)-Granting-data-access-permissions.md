Users must first be added to the Microsoft Azure organization (the "organization" is the Microsoft Azure subscription service). Once a user has been invited (even if they have not yet accepted the invitation), their data access privileges can be modified.

## 1. Granting user access to Microsoft Azure organization

1. Login to the Microsoft Azure portal.
2. In the left-side menu bar, select "All services".
3. Find the service "Microsoft Entra ID".
4. In the left-side menu, navigate to "Manage" -> "Users".
5. In the main pane, click "+ New User" -> "Invite external user".
6. Fill out the information in the "Basics" tab. The email address must be a Microsoft email address, whether a personal email address or an enterprise email address (work / school, etc). Optionally, under the "Properties" tab, modify the User Type between Guest and Member. Click "Review + Invite" when done.

## 2. Assigning data access permissions

1. Return to "All services" via the left-side menu bar.
2. Find the service "Storage accounts".
3. Select the storage account (`cbspeeches1`). Proceed to Step 4 to grant permissions for the **storage account**. To only grant permissions for the specific **storage container** (`cbspeeches`), navigate to "Data storage" -> "Containers" -> `cbspeeches` before proceeding to Step 4.
4. In the new left-side menu, navigate to "Access Control (IAM)".
5. Click the "Role Assignments" tab to view all members and their role assignments.
6. To modify a user's role assignment, click "+ Add" -> "Add role assignment".
7. The role to be assigned will usually be one of:
    - Storage Blob Data Reader: Allows for read access to Azure Storage blob containers and data.
    - Storage Blob Data Contributor: Allows for read, write _**and**_ delete access to Azure Storage blob containers _**and**_ data.
    - Select the appropriate role, then click "Next".
8. Next to the "Members" heading, click "+ Select members" to select the appropriate users.
9. Click "Review + Assign" to finalise.