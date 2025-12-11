# User Management

**Navigation**: [Home](../README.md) > [Admin Documentation](./README.md) > User Management

## Overview

The User Management interface allows administrators to create, manage, and approve user accounts in the Vendor Portal. This includes managing user roles, organization assignments, approval workflows, and attribute group permissions.

## Key Concepts

- **User Roles**: Define what a user can access and do in the system
  - **Admin**: Full system access to manage all aspects of the portal
  - **Vendor User**: Limited access to submit products for their assigned organization
  - **Internal Reviewer**: Can review and approve products (future role)

- **User Approval**: New users must be approved by an admin before they can log in
- **Organization Assignment**: Vendor users must be assigned to an organization
- **Attribute Groups**: Control which product attributes a vendor user can edit
- **User Status**: Users can be active or inactive, affecting their ability to access the system

## Accessing User Management

1. Log in as an admin user
2. Click **Users** in the left sidebar navigation
3. The User Management page displays all users in the system

## User List Overview

The user list shows:
- **User**: Name and email address
- **Role**: User's role badge (Admin, Vendor User, Internal Reviewer)
- **Organization**: Assigned organization (for vendor users)
- **Status**: Approval and active status
- **Attribute Groups**: Number of assigned attribute groups
- **Created**: Account creation date
- **Actions**: Quick action buttons

### Status Indicators

- **Approved** (green): User is approved and can log in
- **Pending Approval** (yellow): User needs admin approval before logging in
- **Inactive** (gray): User account is disabled

### Pending Approvals Badge

A red badge in the top-right corner shows the number of users awaiting approval, making it easy to identify pending actions.

## Filtering and Searching Users

### Search Bar

Use the search bar to find users by:
- Email address
- Name

Simply type in the search field, and the list updates automatically.

### Status Filter

Filter users by approval status:
- **All Status**: Show all users
- **Approved**: Show only approved users
- **Pending Approval**: Show only users awaiting approval

### Role Filter

Filter users by role:
- **All Roles**: Show all users
- **Admin**: Show only admin users
- **Vendor User**: Show only vendor users
- **Internal Reviewer**: Show only internal reviewers

## Creating a New User

### Step-by-Step: Creating a Vendor User

1. Click the **Create User** button in the top-right corner
2. The Create New User modal opens
3. Fill in the required fields:
   - **Email**: User's email address (required, must be unique)
   - **Password**: Initial password (required, minimum 8 characters)
   - **Name**: User's full name (optional but recommended)
4. Select **Role**: Choose "Vendor User" from the dropdown
5. Select **Organization**: Choose the organization this user belongs to
6. Set user status:
   - Check **Active** to enable the account immediately
   - Check **Approved** to allow the user to log in immediately (or leave unchecked for manual approval later)
7. Assign **Attribute Groups** (optional):
   - Scroll through the list of available attribute groups
   - Check the boxes for groups this user should access
   - This controls which product attributes the user can edit when uploading products
8. Click **Save Changes**

The new user is created and appears in the user list.

### Step-by-Step: Creating an Admin User

1. Click the **Create User** button
2. Fill in the required fields:
   - **Email**: Admin's email address
   - **Password**: Initial password
   - **Name**: Admin's full name
3. Select **Role**: Choose "Admin" from the dropdown
4. Set user status:
   - Check **Active** to enable the account
   - Check **Approved** to allow immediate login
5. Click **Save Changes**

Note: Admin users do not need organization or attribute group assignments.

### Password Requirements

When creating a user, the password must meet these requirements:
- Minimum 8 characters long
- At least one uppercase letter
- At least one lowercase letter
- At least one digit

## Approving Pending Users

When users self-register through the sign-up page, they appear as "Pending Approval" and cannot log in until approved by an admin.

### Step-by-Step: Approving a User

1. Locate the user with "Pending Approval" status in the user list
2. Click the **Approve** button (green checkmark icon) in the Actions column
3. The user's status changes to "Approved"
4. The user can now log in to the system

### Quick Approval from List

The Approve button appears directly in the user list for pending users, allowing quick approval without opening the edit modal.

## Editing User Details

### Step-by-Step: Editing a User

1. Find the user you want to edit in the user list
2. Click the **Edit** button (pencil icon) in the Actions column
3. The Edit User modal opens with current user information
4. Modify any of the following fields:
   - **Name**: Update the user's name
   - **Role**: Change the user's role (Admin, Vendor User, Internal Reviewer)
   - **Organization**: Change organization assignment (for vendor users)
   - **Active**: Toggle account active status
   - **Approved**: Toggle approval status
   - **Attribute Groups**: Add or remove attribute group assignments
5. Click **Save Changes**

The user's information is updated immediately.

### Changing User Role

When changing a user's role:
- **Changing to Admin**: Organization and attribute group fields disappear (not needed for admins)
- **Changing to Vendor User**: Organization and attribute group fields appear
- **Changing from Vendor User**: Consider whether to keep or remove organization assignment

### Managing Active Status

- **Active**: User can log in and use the system
- **Inactive**: User cannot log in; existing sessions are terminated

Use inactive status to temporarily disable accounts without deleting them.

## Assigning Attribute Groups to Users

Attribute groups control which product attributes a vendor user can see and edit when building templates and uploading products.

### Step-by-Step: Assigning Attribute Groups

1. Click the **Edit** button for a vendor user
2. Scroll to the **Allowed Attribute Groups** section
3. Review the list of available attribute groups
4. Check the boxes for groups this user should access:
   - Each group shows its name and visibility level
   - Users can access multiple groups
5. Uncheck boxes to remove access to specific groups
6. Click **Save Changes**

### Attribute Group Visibility

Attribute groups display their visibility level:
- **Public**: Available to all users
- **Private**: Restricted to specific users
- **Organization**: Available to users in specific organizations

### Best Practices for Attribute Groups

- Assign only the attribute groups relevant to the user's products
- Review attribute group assignments when users change roles or organizations
- Use attribute groups to control data quality by limiting which fields users can modify

## Deleting Users

### Step-by-Step: Deleting a User

1. Find the user you want to delete in the user list
2. Click the **Delete** button (trash icon) in the Actions column
3. A confirmation modal appears: "Are you sure you want to delete [email]? This action cannot be undone."
4. Click **Delete** to confirm, or **Cancel** to abort

The user is permanently deleted from the system.

### Important Notes About Deletion

- Deletion is permanent and cannot be undone
- Consider using "Inactive" status instead of deletion to preserve user history
- Deleting a user does not delete their submitted products or batches
- Products and batches remain associated with the user's organization

## User Management Workflows

### Workflow: Onboarding a New Vendor

1. **Create Organization** (if not already exists)
   - Go to Organization Management
   - Create the vendor's organization

2. **Create Vendor User**
   - Click Create User
   - Enter email and temporary password
   - Select "Vendor User" role
   - Assign to the vendor's organization
   - Assign relevant attribute groups
   - Check "Active" and "Approved"
   - Save

3. **Communicate Credentials**
   - Send the user their email and temporary password
   - Instruct them to change their password on first login

### Workflow: Handling Self-Registered Users

1. **Review Pending Approvals**
   - Check the pending approvals badge
   - Filter by "Pending Approval" status

2. **Verify User Information**
   - Review the user's email and name
   - Verify they should have access

3. **Assign Organization and Permissions**
   - Click Edit on the pending user
   - Assign to appropriate organization
   - Assign relevant attribute groups
   - Ensure "Active" is checked

4. **Approve User**
   - Check "Approved" in the edit modal, or
   - Click the Approve button in the user list

5. **Notify User**
   - User receives notification that they can now log in

### Workflow: Revoking User Access

1. **Temporary Revocation**
   - Edit the user
   - Uncheck "Active"
   - Save changes
   - User cannot log in but account is preserved

2. **Permanent Revocation**
   - Click Delete on the user
   - Confirm deletion
   - User account is permanently removed

## Common Issues and Solutions

### Issue: User Cannot Log In

**Possible Causes:**
- User is not approved
- User account is inactive
- Incorrect password

**Solutions:**
1. Check user's approval status - approve if pending
2. Check user's active status - activate if inactive
3. Have user reset password using "Forgot Password" link

### Issue: Vendor User Cannot See Expected Attributes

**Possible Causes:**
- User not assigned to correct attribute groups
- Attribute groups not configured correctly

**Solutions:**
1. Edit the user
2. Review assigned attribute groups
3. Assign missing attribute groups
4. Verify attribute group configuration in Attribute Management

### Issue: User Assigned to Wrong Organization

**Solution:**
1. Edit the user
2. Change organization assignment in the dropdown
3. Save changes
4. User's products remain with original organization

### Issue: Cannot Delete User

**Possible Causes:**
- User has active sessions
- System restrictions

**Solutions:**
1. Set user to inactive first
2. Wait for sessions to expire
3. Try deletion again
4. Contact system administrator if issue persists

## Tips and Best Practices

### User Creation

- Always assign vendor users to an organization before approval
- Use descriptive names to make user identification easier
- Assign attribute groups based on the user's product categories
- Create users as "Pending Approval" if you need to verify information first

### User Management

- Regularly review pending approvals to avoid delays
- Use filters to quickly find specific user groups
- Keep user information up to date (names, organizations)
- Document why users are set to inactive in external notes

### Security

- Enforce strong password requirements
- Regularly audit admin user accounts
- Remove inactive users who no longer need access
- Review attribute group assignments periodically

### Organization

- Use consistent naming conventions for user names
- Group users by organization for easier management
- Maintain a separate list of admin users for reference
- Document special permissions or attribute group assignments

## Related Topics

### Core Management Features
- **[Organization Management](./organization-management.md)** - Managing vendor organizations that users belong to
- **[Attribute Management](./attribute-management.md)** - Creating and managing attribute groups assigned to users
- **[Batch Management](./batch-management.md)** - Review batches submitted by vendor users
- **[Product Management](./product-management.md)** - View products submitted by users

### Getting Started
- **[Getting Started](./getting-started.md)** - Admin role overview and first steps
- **[Dashboard](./dashboard.md)** - Admin dashboard overview
- **[Notifications](./notifications.md)** - Manage notification preferences
- **[Settings](./settings.md)** - Update profile and system settings

### Common Documentation
- **[Authentication](../common/authentication.md)** - Password requirements and security
- **[Troubleshooting](../common/troubleshooting.md)** - Solutions for user access issues

### Understanding Vendor Experience
- **Vendor Getting Started** - What vendor users see after creation
- **Template Builder** - How attribute groups affect template building

---

**Back to**: [Admin Documentation](./README.md) | [Home](../README.md)
