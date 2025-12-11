# Organization Management

**Navigation**: [Home](../README.md) > [Admin Documentation](./README.md) > Organization Management

## Overview

Organizations represent vendor companies in the Vendor Portal system. Each organization can have multiple vendor users who submit products on behalf of their company. As an administrator, you manage all aspects of organizations including creation, editing, status management, and deletion.

## Key Concepts

- **Organization**: A vendor company entity that has one or more vendor users
- **Organization Status**: Indicates whether an organization is Active (can submit products) or Inactive (cannot submit products)
- **Organization Type**: Defines the organization category (Standard or Vendor-Specific)
- **Contact Email**: Primary email address for organization communications

## Accessing Organization Management

1. Sign in to the Vendor Portal as an administrator
2. Click **Organizations** in the left sidebar navigation
3. The Organization Management page displays all organizations in a searchable table

## Organization List View

The organization list displays the following information for each organization:

- **Organization Name**: The company name
- **Email**: Primary contact email address
- **Status**: Active or Inactive badge
- **Type**: Organization type (Standard or Vendor-Specific)
- **Created**: Date when the organization was created
- **Actions**: Edit and Delete buttons

### Searching Organizations

Use the search bar at the top of the list to filter organizations:

1. Click in the search field
2. Type the organization name or email address
3. The list automatically filters as you type
4. Clear the search to view all organizations again

## Creating a New Organization

Follow these steps to set up a new vendor organization:

### Prerequisites

- Administrator access to the Vendor Portal
- Organization name and contact email address

### Steps

1. Click the **Add Organization** button in the top-right corner
2. The "Add New Organization" modal opens
3. Fill in the required fields:
   - **Organization Name**: Enter the company name (e.g., "Acme Corporation")
   - **Email**: Enter the primary contact email address
   - **Status**: Select Active or Inactive
     - **Active**: Organization can submit products and users can log in
     - **Inactive**: Organization is disabled and users cannot log in
4. Click **Save** to create the organization
5. A success message confirms the organization was created
6. The new organization appears in the organization list

### Organization Fields Explained

- **Organization Name** (Required): The official company name that will be displayed throughout the system
- **Email** (Required): Must be a valid email address format; used for organization-level communications
- **Status** (Required): Controls whether the organization and its users are active in the system
- **Type**: Automatically set to "Standard" for new organizations

## Editing an Organization

Update organization details when information changes:

### Steps

1. Locate the organization in the list (use search if needed)
2. Click the **Edit** button (pencil icon) in the Actions column
3. The "Edit Organization" modal opens with current information
4. Modify any of the following fields:
   - Organization Name
   - Email address
   - Status (Active/Inactive)
5. Click **Save** to apply changes
6. A success message confirms the update
7. The organization list refreshes with updated information

### Common Edit Scenarios

**Changing Organization Status**:
- Set to **Inactive** to temporarily disable an organization without deleting it
- Inactive organizations cannot submit products and their users cannot log in
- Set back to **Active** to re-enable the organization

**Updating Contact Information**:
- Update the email address when the primary contact changes
- Ensure the email format is valid before saving

## Managing Organization Status

Organization status controls access and functionality:

### Active Status

When an organization is Active:
- Vendor users can log in to the portal
- Users can submit products and batches
- Products appear in the admin review queue
- All organization features are enabled

### Inactive Status

When an organization is Inactive:
- Vendor users cannot log in
- No new products can be submitted
- Existing products remain in the system
- Organization data is preserved

### Changing Status

1. Click **Edit** on the organization
2. Change the **Status** dropdown to Active or Inactive
3. Click **Save**
4. The status badge updates immediately in the list

## Deleting an Organization

Delete organizations that are no longer needed. Use caution as this action cannot be undone.

### Prerequisites

- Ensure the organization has no active users or products, or understand that deletion will affect related data
- Confirm with stakeholders before deleting

### Steps

1. Locate the organization in the list
2. Click the **Delete** button (trash icon) in the Actions column
3. A confirmation modal appears with the message:
   "Are you sure you want to delete '[Organization Name]'? This action cannot be undone."
4. Review the organization name carefully
5. Click **Delete** to confirm, or **Cancel** to abort
6. If confirmed, the organization is permanently removed
7. A success message confirms deletion
8. The organization list refreshes without the deleted entry

### Important Considerations

- Deletion is permanent and cannot be reversed
- Consider setting the organization to Inactive instead of deleting if you may need the data later
- Deleting an organization may affect associated users and products
- Ensure you have proper authorization before deleting organizations

## Viewing Organization Users

To see which users belong to an organization:

1. Navigate to **User Management** in the sidebar
2. Use the search or filter to find users by organization
3. The user list shows each user's associated organization

For detailed user management, see [User Management](user-management.md).

## Tips and Best Practices

### Organization Naming

- Use the official company name for consistency
- Avoid abbreviations unless they are the official name
- Use proper capitalization (e.g., "Acme Corporation" not "acme corporation")

### Email Management

- Use a general company email (e.g., contact@company.com) rather than personal emails
- Ensure the email address is monitored for important notifications
- Update the email promptly when contacts change

### Status Management

- Use Inactive status for temporary suspensions rather than deleting
- Document the reason for inactivating an organization (in external notes)
- Regularly review inactive organizations to determine if they should be reactivated or deleted

### Before Deleting

- Export any important data associated with the organization
- Notify relevant stakeholders
- Consider the impact on historical data and reporting
- Use Inactive status as an alternative to deletion when appropriate

## Common Issues

### Cannot Create Organization

**Problem**: Save button doesn't work or shows an error

**Solutions**:
- Verify all required fields are filled in
- Check that the email address is in valid format (e.g., user@domain.com)
- Ensure the organization name doesn't already exist
- Check your internet connection

### Cannot Delete Organization

**Problem**: Delete operation fails or shows an error

**Solutions**:
- Check if the organization has active users (may need to delete or reassign users first)
- Verify you have administrator permissions
- Try setting the organization to Inactive instead
- Contact system support if the issue persists

### Organization Not Appearing in List

**Problem**: Newly created organization doesn't show up

**Solutions**:
- Refresh the page (F5 or Ctrl+R)
- Clear any active search filters
- Check if you're viewing the correct page
- Verify the organization was successfully created (check for success message)

## Related Topics

### Core Management Features
- **[User Management](./user-management.md)** - Managing users within organizations
- **[Batch Management](./batch-management.md)** - Managing product submissions by organization
- **[Product Management](./product-management.md)** - Reviewing products from organizations
- **[Attribute Management](./attribute-management.md)** - Assigning attribute groups to organizations

### Getting Started
- **[Getting Started](./getting-started.md)** - Admin role overview and first steps
- **[Dashboard](./dashboard.md)** - Viewing organization statistics and activity
- **[Notifications](./notifications.md)** - Manage notification preferences
- **[Settings](./settings.md)** - Update profile and system settings

### Common Documentation
- **[Troubleshooting](../common/troubleshooting.md)** - Solutions for organization issues

### Understanding Vendor Experience
- **Vendor Getting Started** - What vendor users see in their organization
- **Vendor Dashboard** - Organization-level statistics for vendors

---

**Back to**: [Admin Documentation](./README.md) | [Home](../README.md)
