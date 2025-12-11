# Batch Management

**Navigation**: [Home](../README.md) > [Admin Documentation](./README.md) > Batch Management

## Overview

Batch management is a core admin function that allows you to review, approve, or reject product submissions from vendors. When vendors upload products via Excel files, those products are grouped into batches that require admin review before being approved for synchronization to Catsy.

This page covers how to view batches, review batch details, approve or reject batches, and download batch data.

## Key Concepts

### What is a Batch?

A **batch** is a collection of products uploaded together by a vendor through a single Excel file. Each batch:

- Has a unique batch number for tracking
- Contains one or more products
- Belongs to a specific vendor organization
- Has a status: Pending, Approved, or Rejected
- Maintains a complete timeline of events

### Batch Statuses

- **Pending**: Awaiting admin review and decision
- **Approved**: All products in the batch have been approved and are ready for Catsy sync
- **Rejected**: Batch was rejected with feedback provided to the vendor

### Batch Lifecycle

1. **Upload**: Vendor uploads Excel file with products
2. **Validation**: System validates data format and required fields
3. **Pending Review**: Batch appears in admin queue for review
4. **Admin Decision**: Admin approves or rejects the batch
5. **Notification**: Vendor receives notification of the decision
6. **Next Steps**: Approved products sync to Catsy; rejected batches can be corrected and resubmitted

## Accessing Batch Management

From the admin sidebar, click **Batches** to access the batch management interface.

## Batch List View

The batch list displays all batches from all vendors with key information at a glance.

### Batch List Columns

- **Batch Number**: Unique identifier for the batch (e.g., BATCH-20241111-001)
- **Vendor**: The organization that submitted the batch
- **Filename**: Original Excel filename uploaded by the vendor
- **Upload Date**: When the batch was submitted
- **Product Count**: Number of products in the batch
- **Status**: Current batch status with color-coded badge

### Status Indicators

Batches are highlighted based on their status:

- **Pending batches**: Light yellow background to draw attention
- **Approved batches**: Green status badge
- **Rejected batches**: Red status badge

### Filtering Batches

Use the status filter dropdown to narrow down the batch list:

1. Click the **Status** dropdown in the top-right corner
2. Select a status:
   - **All Statuses**: Show all batches
   - **Pending**: Show only batches awaiting review
   - **Approved**: Show only approved batches
   - **Rejected**: Show only rejected batches
3. The list updates automatically

### Pagination

For large numbers of batches, use the pagination controls at the bottom:

- View current page and total pages
- Click **Previous** or **Next** to navigate
- Shows "Showing X to Y of Z batches" for context

### Opening a Batch

Click anywhere on a batch row to open the detailed batch review page.

## Batch Detail View

The batch detail page provides comprehensive information about a specific batch and allows you to take action.

### Batch Information Section

Displays key metadata about the batch:

- **Batch Number**: Unique identifier
- **Filename**: Original uploaded file name
- **Vendor**: Organization name or ID
- **Upload Date**: Full timestamp of submission
- **Product Count**: Total products in batch
- **Status**: Current status with badge

### Status Information Section

Shows approval/rejection details:

- **Status**: Current batch status
- **Approved/Rejected Date**: When the decision was made (if applicable)
- **Rejection Reason**: Detailed feedback if batch was rejected

### Batch Timeline

The timeline shows a chronological history of all batch events:

- **Batch Created**: Initial upload timestamp
- **Batch Approved**: Approval timestamp and admin user (if approved)
- **Batch Rejected**: Rejection timestamp, admin user, and reason (if rejected)

The timeline helps track the complete lifecycle of the batch for audit purposes.

### Products Table

Lists all products included in the batch with key details:

- **SKU**: Product identifier
- **Name**: Product name
- **Category**: Product category hierarchy
- **Price**: Product retail price
- **Cost**: Product cost

You can review all products before making an approval decision.

## Reviewing and Approving Batches

### Step-by-Step: Approving a Batch

1. **Navigate to Batches**
   - Click **Batches** in the admin sidebar
   - The batch list loads with all batches

2. **Filter for Pending Batches** (optional)
   - Click the status dropdown
   - Select **Pending** to see only batches awaiting review

3. **Open a Batch**
   - Click on a pending batch row
   - The batch detail page opens

4. **Review Batch Information**
   - Check the vendor organization
   - Note the upload date and product count
   - Review the filename for context

5. **Review Products**
   - Scroll to the Products Table
   - Verify product details (SKU, name, category, pricing)
   - Ensure all products meet quality standards

6. **Approve the Batch**
   - Click the **Approve Batch** button (green button with checkmark)
   - A confirmation modal appears

7. **Confirm Approval**
   - Review the batch number and product count in the modal
   - Click **Approve** to confirm
   - The system processes the approval

8. **Approval Complete**
   - Success notification appears
   - Batch status updates to "Approved"
   - Vendor receives a notification
   - Products are now ready for Catsy sync

### What Happens When You Approve?

- All products in the batch are marked as approved
- The batch status changes to "Approved"
- Your admin user ID and approval timestamp are recorded
- The vendor receives a real-time notification
- Products become eligible for synchronization to Catsy

## Rejecting Batches with Feedback

### Step-by-Step: Rejecting a Batch

1. **Navigate to Batches**
   - Click **Batches** in the admin sidebar

2. **Open a Batch**
   - Click on the batch you want to reject
   - The batch detail page opens

3. **Review Products**
   - Identify issues with the products
   - Note specific problems for feedback

4. **Reject the Batch**
   - Click the **Reject Batch** button (red button with X icon)
   - A rejection modal appears

5. **Provide Rejection Reason**
   - Enter a clear, detailed reason in the text area
   - Be specific about what needs to be corrected
   - Examples:
     - "Missing required attributes: Color and Size for all products"
     - "Invalid category assignments - products should be in Electronics > Accessories"
     - "Pricing errors: Cost exceeds price for SKUs 12345, 12346"
     - "Duplicate SKUs found: SKU-001 appears 3 times"

6. **Confirm Rejection**
   - Click **Reject Batch** in the modal
   - The system processes the rejection

7. **Rejection Complete**
   - Success notification appears
   - Batch status updates to "Rejected"
   - Rejection reason is saved
   - Vendor receives notification with your feedback

### Best Practices for Rejection Feedback

- **Be Specific**: Clearly identify which products or fields have issues
- **Be Constructive**: Explain what needs to be fixed
- **Provide Examples**: Reference specific SKUs or values when possible
- **Be Professional**: Maintain a helpful, collaborative tone
- **Include Next Steps**: Guide the vendor on how to correct and resubmit

### What Happens When You Reject?

- All products in the batch are marked as rejected
- The batch status changes to "Rejected"
- Your rejection reason is stored and visible to the vendor
- Your admin user ID and rejection timestamp are recorded
- The vendor receives a notification with your feedback
- The vendor can correct the issues and resubmit

## Downloading Batch Data

You can download any batch as an Excel file for offline review or record-keeping.

### Step-by-Step: Downloading a Batch

1. **Open a Batch**
   - Navigate to the batch detail page

2. **Click Download**
   - Click the **Download Excel** button in the top-right corner
   - The button shows a download icon

3. **Wait for Generation**
   - The button shows "Downloading..." with a spinner
   - The system generates the Excel file

4. **File Downloads**
   - The Excel file downloads to your device
   - Filename format: `batch_[BATCH-NUMBER]_[ORIGINAL-FILENAME].xlsx`
   - Success notification appears

### Downloaded File Contents

The Excel file includes:

- **All products** from the batch
- **Standard columns**: SKU, Name, Category, Description, Price, Cost
- **Attribute columns**: All product attributes with their values
- **Formatted headers**: Bold headers with gray background
- **Auto-sized columns**: Columns adjusted for readability

### Use Cases for Downloading

- **Offline Review**: Review batch details without internet access
- **Record Keeping**: Archive batch data for compliance
- **Comparison**: Compare with original upload to verify changes
- **Reporting**: Include batch data in reports or analysis
- **Vendor Communication**: Share specific product details with vendors

## Batch Management Tips

### Prioritizing Reviews

- Use the status filter to focus on **Pending** batches first
- Pending batches have a yellow highlight for visibility
- Check the dashboard for pending batch count

### Efficient Reviewing

- Review products in the table before making a decision
- Look for common issues across multiple products
- Use the timeline to understand batch history

### Quality Feedback

- Provide detailed rejection reasons to help vendors improve
- Reference specific SKUs or fields when identifying issues
- Suggest corrections rather than just pointing out problems

### Batch Timeline Usage

- Check who uploaded the batch and when
- Review previous approval/rejection history
- Use for audit trails and compliance

### Download for Complex Reviews

- Download batches with many products for detailed offline review
- Use Excel features (sorting, filtering) for analysis
- Compare downloaded file with vendor's original submission

## Common Scenarios

### Scenario 1: Approving a Clean Batch

**Situation**: Vendor submits a well-formatted batch with all required data.

**Steps**:
1. Open the batch
2. Quickly scan the products table
3. Verify category assignments look correct
4. Click **Approve Batch**
5. Confirm approval

**Result**: Batch approved, vendor notified, products ready for Catsy sync.

### Scenario 2: Rejecting Due to Missing Attributes

**Situation**: Products are missing required attributes like Color or Size.

**Steps**:
1. Open the batch
2. Review products and identify missing attributes
3. Click **Reject Batch**
4. Enter reason: "Missing required attributes: Color and Size are required for all products in the Apparel category. Please add these attributes and resubmit."
5. Confirm rejection

**Result**: Batch rejected with clear feedback, vendor can correct and resubmit.

### Scenario 3: Partial Issues in Large Batch

**Situation**: Large batch with issues in only a few products.

**Steps**:
1. Open the batch
2. Download the Excel file
3. Review offline and identify problematic SKUs
4. Return to batch detail page
5. Click **Reject Batch**
6. Enter reason: "Issues found with the following SKUs: 12345 (invalid category), 12346 (cost exceeds price), 12347 (missing description). Please correct these products and resubmit the batch."
7. Confirm rejection

**Result**: Vendor receives specific guidance on which products need correction.

### Scenario 4: Reviewing Resubmitted Batch

**Situation**: Vendor resubmits a previously rejected batch after corrections.

**Steps**:
1. Open the new batch
2. Check the batch timeline (if available from previous submission)
3. Review the products that were previously problematic
4. Verify corrections were made
5. Approve if issues are resolved

**Result**: Corrected batch approved, maintaining quality standards.

## Troubleshooting

### Batch Not Loading

**Issue**: Batch detail page shows an error or doesn't load.

**Solutions**:
- Click the **Retry** button
- Check your internet connection
- Verify the batch ID in the URL is correct
- If error persists, the batch may have been deleted

### Cannot Approve or Reject

**Issue**: Approve/Reject buttons are disabled or missing.

**Possible Causes**:
- Batch is already approved or rejected (check status badge)
- You don't have admin permissions
- Batch is being processed by another admin

**Solutions**:
- Verify batch status - only pending batches can be approved/rejected
- Check your user role and permissions
- Refresh the page to see current status

### Download Fails

**Issue**: Excel download doesn't start or fails.

**Solutions**:
- Check your browser's download settings
- Ensure pop-ups are not blocked
- Try again - click **Download Excel** button
- Check available disk space on your device

### Missing Products in Batch

**Issue**: Product count shows a number but products table is empty.

**Solutions**:
- Refresh the page
- Check if products were deleted
- Contact system administrator if issue persists

## Related Topics

### Core Management Features
- **[Dashboard](./dashboard.md)** - View pending batches widget and quick access to reviews
- **[Product Management](./product-management.md)** - Manage individual products after batch approval
- **[Organization Management](./organization-management.md)** - Manage vendor organizations submitting batches
- **[User Management](./user-management.md)** - Manage vendor users who submit batches

### Configuration & Setup
- **[Category Management](./category-management.md)** - Verify product categories during batch review
- **[Attribute Management](./attribute-management.md)** - Understand product attributes in batches

### Getting Started
- **[Getting Started](./getting-started.md)** - Admin role overview and first steps
- **[Notifications](./notifications.md)** - Receive notifications about new batch submissions
- **[Settings](./settings.md)** - Update profile and system settings

### Common Documentation
- **[Troubleshooting](../common/troubleshooting.md)** - Solutions for batch review issues

### Understanding Vendor Experience
- **Vendor Product Upload** - How vendors create and submit batches
- **Vendor Batch Tracking** - How vendors track batch status
- **Vendor Template Builder** - How vendors prepare batch data

---

**Back to**: [Admin Documentation](./README.md) | [Home](../README.md)

## Support

If you encounter issues with batch management or need assistance:

- Contact your system administrator
- Report bugs or issues through your support channel
- Refer to the troubleshooting section above for common problems
