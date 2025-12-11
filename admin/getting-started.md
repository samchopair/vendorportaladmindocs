# Getting Started - Admin Guide

**Navigation**: [Home](../README.md) > [Admin Documentation](./README.md) > Getting Started

Welcome to the Vendor Portal! This guide will help you get started as an administrator and familiarize you with the key features and navigation of the admin portal.

## Admin Role Overview

As an administrator, you are responsible for managing the entire Vendor Portal system. Your role includes:

### Key Responsibilities

- **Vendor Onboarding**: Creating organizations and user accounts for vendors
- **Product Review**: Reviewing and approving product submissions from vendors
- **Batch Management**: Approving or rejecting batches of products with feedback
- **System Configuration**: Managing categories, attributes, and attribute groups
- **Data Synchronization**: Syncing approved products to Catsy (Product Information Management system)
- **User Support**: Assisting vendors with questions and resolving issues
- **System Monitoring**: Tracking system activity, statistics, and performance

### Admin Capabilities

You have access to all features of the Vendor Portal, including:

- Full visibility into all organizations, users, products, and batches
- Ability to create, edit, and delete users and organizations
- Authority to approve or reject product batches
- Control over categories, attributes, and attribute groups
- Access to system-wide statistics and reports
- Ability to sync data with Catsy

## First-Time Login

### Accessing the Admin Portal

1. Open your web browser (Chrome, Firefox, Edge, or Safari)
2. Navigate to the Vendor Portal URL provided by your system administrator
3. You will see the sign-in page

### Signing In

1. Enter your **admin email address** in the Email field
2. Enter your **password** in the Password field
3. Click the **Sign In** button
4. You will be redirected to the Admin Dashboard

**Note**: If this is your first login, you may be prompted to change your password. Follow the on-screen instructions to set a new, secure password.

### Password Requirements

Your password must meet these security requirements:

- Minimum 8 characters in length
- At least one uppercase letter
- At least one lowercase letter
- At least one number
- At least one special character (e.g., !@#$%^&*)

### Forgot Password?

If you forget your password:

1. Click the **Forgot Password?** link on the sign-in page
2. Enter your email address
3. Check your email for password reset instructions
4. Follow the link in the email to create a new password

For more details, see the [Authentication Guide](../common/authentication.md).

## Navigation Overview

Once logged in, you'll see the admin interface with several key navigation elements:

### Sidebar Menu

The left sidebar provides access to all major sections:

- **Dashboard** - System overview with statistics and charts
- **Users** - Manage admin and vendor users
- **Organizations** - Manage vendor organizations
- **Products** - View and manage all submitted products
- **Batches** - Review and approve product batches
- **Categories** - Manage product categories synced from Catsy
- **Attributes** - Create and manage product attributes

### Top Navigation Bar

The top bar includes:

- **Vendor Portal** logo - Click to return to the dashboard
- **Notification bell** - View system notifications and alerts
- **User menu** - Access your profile, settings, and sign out option

### Notification Center

Click the bell icon in the top-right corner to:

- View recent notifications about batch submissions
- See product sync status updates
- Access system alerts and important messages
- Mark notifications as read

### User Menu

Click your name or avatar in the top-right corner to:

- View your profile information
- Access settings and preferences
- Sign out of the admin portal

## Understanding the Dashboard

The Admin Dashboard is your home base and provides a comprehensive overview of the system:

### Statistics Cards

Four key metrics displayed at the top:

- **Total Organizations** - Number of vendor organizations in the system
- **Total Products** - All products submitted by vendors
- **Approved Products** - Products approved and ready for Catsy sync
- **Pending Review** - Batches awaiting your review (action required)

### Pending Batches Widget

Shows batches that need your attention:

- Batch number and filename
- Vendor organization name
- Number of products in the batch
- Upload date and time
- Quick action button to review

**Action**: Click on a batch to open the detailed review page.

### Product Categories Tree

Visual representation of the category hierarchy:

- Expandable/collapsible tree structure
- Shows category relationships
- Displays product count per category
- Synced from Catsy

### Charts and Analytics

Two key charts provide insights:

1. **Organization Activity** - Weekly submissions and approvals by organization
2. **Catsy Sync Status** - Daily sync performance and success rates

### Recent Submissions

List of the most recent product submissions:

- Product name and SKU
- Vendor organization
- Submission date
- Current status

For more details, see the [Dashboard Guide](./dashboard.md).

## Key Concepts

Before diving into specific tasks, familiarize yourself with these important concepts:

### Organizations

A vendor company entity that has one or more vendor users. Each organization represents a separate vendor business.

- Organizations are created by admins
- Vendor users are assigned to organizations
- Products are associated with organizations
- Each organization can have custom attribute group assignments

### Users and Roles

The system has different user roles with varying permissions:

- **Admin** - Full system access (you)
- **Vendor User** - Can submit products and view their own submissions
- **Internal Reviewer** - Can review products but not manage users or organizations

### Products

Individual items submitted by vendors for approval:

- Products contain basic information (name, SKU, description)
- Products have attributes (color, size, material, etc.)
- Products are assigned to categories
- Products go through approval workflow

### Batches

A collection of products uploaded together via Excel file:

- Vendors upload products in batches using Excel templates
- Each batch has a unique batch number
- Batches can be approved or rejected as a whole
- Batch status: Pending, Approved, or Rejected

### Categories

Hierarchical classification system for organizing products:

- Categories are synced from Catsy
- Categories have parent-child relationships
- Products must be assigned to a category
- Category tree helps vendors select appropriate classifications

### Attributes

Product characteristics or properties:

- Attributes define what information can be captured (e.g., Color, Size, Material)
- Attributes have data types (text, number, date, etc.)
- Attributes can be required or optional
- Attributes are organized into groups

### Attribute Groups

Collections of related attributes:

- Group attributes by product type or vendor needs
- Assign attribute groups to specific vendors
- Controls which attributes vendors see when building templates
- Helps organize and manage large numbers of attributes

### Catsy

External Product Information Management (PIM) system:

- Approved products are synced to Catsy
- Categories are synced from Catsy to the Vendor Portal
- Catsy is the source of truth for product categories
- Sync status is tracked for each product

## Quick Start Checklist

Follow these steps to get started as an admin:

### Initial Setup

- [ ] **Complete your first login** and change your password if required
- [ ] **Explore the dashboard** to familiarize yourself with the layout
- [ ] **Review the navigation menu** and understand where each section is located
- [ ] **Check the notification center** to see how alerts are displayed

### System Configuration

- [ ] **Sync categories from Catsy** to populate the category tree
  - Go to Categories page
  - Click "Sync from Catsy" button
  - Wait for sync to complete

- [ ] **Review existing attributes** or create new ones as needed
  - Go to Attributes page
  - Review the list of available attributes
  - Create attribute groups if needed

### Vendor Onboarding

- [ ] **Create your first vendor organization**
  - Go to Organizations page
  - Click "Create Organization" button
  - Fill in organization details
  - Save the organization

- [ ] **Create vendor users** for the organization
  - Go to Users page
  - Click "Create User" button
  - Select "Vendor User" role
  - Assign to the organization
  - Assign appropriate attribute groups
  - Save the user

- [ ] **Notify vendors** of their credentials and provide access to vendor documentation

### Daily Operations

- [ ] **Check the dashboard** for pending batches requiring review
- [ ] **Review and approve/reject batches** submitted by vendors
- [ ] **Sync approved products to Catsy** regularly
- [ ] **Monitor notifications** for important system events

## Common First Tasks

### Task 1: Create a Vendor Organization

1. Click **Organizations** in the sidebar
2. Click the **Create Organization** button
3. Enter the organization name (e.g., "Acme Products Inc.")
4. Enter the contact email
5. Set status to **Active**
6. Click **Save**

See [Organization Management](./organization-management.md) for details.

### Task 2: Create a Vendor User

1. Click **Users** in the sidebar
2. Click the **Create User** button
3. Enter the user's email address
4. Generate or enter a temporary password
5. Select **Vendor User** as the role
6. Select the organization from the dropdown
7. Assign attribute groups (if applicable)
8. Click **Save**
9. Provide the credentials to the vendor user

See [User Management](./user-management.md) for details.

### Task 3: Sync Categories from Catsy

1. Click **Categories** in the sidebar
2. Click the **Sync from Catsy** button
3. Wait for the sync process to complete
4. Review the category tree to ensure categories loaded correctly

See [Category Management](./category-management.md) for details.

### Task 4: Review Your First Batch

1. Go to the **Dashboard**
2. Look at the **Pending Batches** widget
3. Click on a pending batch to open the detail view
4. Review the products in the batch
5. Click **Approve** if everything looks good, or **Reject** with feedback if there are issues

See [Batch Management](./batch-management.md) for details.

## Navigation Tips

### Keyboard Shortcuts

- **Ctrl+K** (or **Cmd+K** on Mac) - Open quick search (if available)
- **Esc** - Close modals and dialogs
- **Tab** - Navigate between form fields

### Filtering and Searching

Most list pages include filtering options:

- Use the **search box** to find specific items by name or ID
- Use **filter dropdowns** to narrow results by status, organization, date, etc.
- Click **Clear Filters** to reset and view all items

### Breadcrumbs

Some pages show breadcrumb navigation at the top:

- Shows your current location in the system
- Click any breadcrumb to navigate back to that level

### Pagination

Long lists are paginated:

- Use **Previous** and **Next** buttons to navigate pages
- Select **items per page** to control how many items are displayed
- Jump to a specific page using the page number buttons

## Best Practices

### Security

- **Never share your admin credentials** with anyone
- **Use a strong, unique password** for your admin account
- **Sign out** when you're done or stepping away from your computer
- **Review user access** regularly and deactivate accounts that are no longer needed

### Workflow Efficiency

- **Check the dashboard daily** to stay on top of pending items
- **Use filters** to quickly find what you need
- **Batch similar tasks** together (e.g., review all pending batches at once)
- **Set up notification preferences** to stay informed without being overwhelmed

### Data Quality

- **Review batches thoroughly** before approving
- **Provide clear feedback** when rejecting batches so vendors know what to fix
- **Keep categories synced** with Catsy to ensure consistency
- **Organize attributes** into logical groups for easier management

### Vendor Support

- **Respond to vendor questions promptly**
- **Provide clear instructions** when rejecting batches
- **Direct vendors to documentation** for common questions
- **Be patient and helpful** - vendors may be new to the system

## Getting Help

### Documentation Resources

- **[Dashboard Guide](./dashboard.md)** - Detailed dashboard documentation
- **[User Management](./user-management.md)** - Creating and managing users
- **[Batch Management](./batch-management.md)** - Reviewing and approving batches
- **[Troubleshooting](../common/troubleshooting.md)** - Common issues and solutions

### Support

If you need assistance:

- **Email**: support@vendorportal.com
- **Response Time**: Within 24 hours on business days
- **Include**: Screenshots, error messages, and steps to reproduce any issues

## Related Topics

### Next Steps
- **[Dashboard](./dashboard.md)** - Learn about all dashboard features and widgets
- **[User Management](./user-management.md)** - Master user creation and management
- **[Organization Management](./organization-management.md)** - Set up vendor organizations
- **[Batch Management](./batch-management.md)** - Review and approve product submissions
- **[Product Management](./product-management.md)** - Manage products and sync to Catsy

### Core Admin Tasks
- **[Category Management](./category-management.md)** - Sync and manage product categories
- **[Attribute Management](./attribute-management.md)** - Create and organize attributes
- **[Notifications](./notifications.md)** - Manage your notification preferences
- **[Settings](./settings.md)** - Update profile and system settings

### Common Documentation
- **[Authentication](../common/authentication.md)** - Sign-in and security information
- **[Notifications System](../common/notifications-system.md)** - How notifications work
- **[Troubleshooting](../common/troubleshooting.md)** - Common issues and solutions

### Understanding Vendor Workflow
- **Vendor Getting Started** - See what vendors experience
- **Template Builder** - How vendors create templates
- **Product Upload** - How vendors upload products

---

**Questions?** Check the [Troubleshooting Guide](../common/troubleshooting.md) or contact support.
