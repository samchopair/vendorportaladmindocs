# Product Management

**Navigation**: [Home](../README.md) > [Admin Documentation](./README.md) > Product Management

## Overview

The Product Management section provides comprehensive tools for managing products synced from Catsy PIM and uploading vendor-submitted products to Catsy. This interface is organized into four main tabs: Synced Products, Pending Approval, Unsynced Products, and Upload History.

## Key Concepts

- **Synced Products**: Products that have been synchronized from Catsy PIM to the Vendor Portal
- **Unsynced Products**: Vendor-submitted products that have been approved but not yet uploaded to Catsy
- **Pending Products**: Vendor-submitted products awaiting admin approval
- **Catsy Sync**: The process of fetching product data from Catsy PIM
- **Product Upload**: The process of sending approved vendor products to Catsy PIM
- **Completeness Score**: A percentage indicating how complete a product's data is (0-100%)
- **Upload History**: A record of all product upload operations to Catsy

## Accessing Product Management

1. Sign in to the Vendor Portal as an admin user
2. Click **Products** in the left sidebar navigation
3. The Product Management page opens with four tabs

## Synced Products Tab

### Overview

The Synced Products tab displays all products that have been synchronized from Catsy PIM. This is your primary view for monitoring product data from Catsy.

### Product List View

The product list displays the following information:

- **SKU**: Product stock keeping unit (unique identifier)
- **Name**: Product name
- **Status**: Catsy status (Active, Inactive, etc.)
- **Category**: Product category hierarchy
- **Completeness**: Visual progress bar showing data completeness (0-100%)
- **Last Updated**: Date when the product was last updated in Catsy

### Filtering Products

Use the filter controls above the product list to narrow down results:

1. **Search**: Enter SKU or product name to search
   - Type in the search box
   - Results update automatically as you type

2. **Category**: Filter by product category
   - Click the Category dropdown
   - Select a category from the list
   - Choose "All Categories" to clear the filter

3. **Clear Filters**: Click the X icon in any filter field to clear it

### Viewing Product Details

To view detailed information about a product:

1. Click on any product row in the table
2. The Product Detail Modal opens with three tabs:

#### Details Tab

Displays core product information:

- **Product Information**:
  - SKU
  - Name
  - Status badge (Active/Inactive)
  - Completeness score with progress bar
  - Catsy ID
  - Category

- **Timestamps**:
  - Created At: When the product was first created
  - Updated At: Last update in the portal
  - Last Synced: When the product was last synced from Catsy
  - Catsy Updated: Last update timestamp from Catsy

- **Description**: Full product description (if available)

#### Category Tab

Shows the complete category hierarchy for the product, displaying all category levels and relationships.

#### Raw Data Tab

Displays the complete JSON data received from Catsy, useful for:
- Debugging sync issues
- Viewing all available product attributes
- Technical troubleshooting

### Pagination

Navigate through large product lists:

- **Page Size Selector**: Choose 25, 50, or 100 products per page
- **Previous/Next Buttons**: Navigate between pages
- **Page Indicator**: Shows current page and total pages
- **Results Counter**: Displays "Showing X to Y of Z products"

## Syncing Products from Catsy

### Starting a Sync

To synchronize products from Catsy:

1. Navigate to the **Synced Products** tab
2. Click the **Sync from Catsy** button in the top-right corner
3. A sync progress indicator appears below the header
4. The sync runs in the background - you can continue working

### Sync Progress

While a sync is running:

- A progress card displays the current status
- Shows sync type (Full or Incremental)
- Displays items created and updated counts
- Updates in real-time

### Incremental vs Full Sync

- **Incremental Sync**: Only fetches products updated since the last sync (faster)
- **Full Sync**: Fetches all products (used for first sync or after long periods)
- The system automatically determines which type to use

### Last Sync Information

Below the page header, you'll see:
- Last synced timestamp
- Number of products created
- Number of products updated

### Sync Status

The sync can have the following statuses:

- **Pending**: Sync has been queued
- **Running**: Sync is in progress
- **Completed**: Sync finished successfully
- **Failed**: Sync encountered an error

### Troubleshooting Sync Issues

If a sync fails:

1. Check the error message displayed in the progress card
2. Verify Catsy API credentials are configured correctly
3. Check network connectivity
4. Contact support if the issue persists

Common sync issues:

- **Authentication Failed**: Catsy credentials are incorrect or expired
- **Network Timeout**: Connection to Catsy timed out - try again
- **Rate Limit**: Too many requests - wait a few minutes and retry

## Pending Approval Tab

### Overview

The Pending Approval tab shows vendor-submitted products awaiting admin review and approval. This is where you review new product submissions before they can be uploaded to Catsy.

### Pending Products List

Each pending product displays:

- **SKU**: Product identifier
- **Name**: Product name
- **Category**: Assigned category
- **Organization**: Vendor organization that submitted the product
- **Batch**: Associated batch ID (if uploaded via Excel)
- **Created**: Submission date

### Reviewing Pending Products

To review a pending product:

1. Click on the product row to view details
2. Review the product information, attributes, and category assignment
3. Choose to approve or reject:

#### Approving a Product

1. Click the **Approve** button next to the product
2. Confirm the approval
3. The product moves to "approved" status and becomes available in the Unsynced Products tab

#### Rejecting a Product

1. Click the **Reject** button next to the product
2. Provide a rejection reason (required)
3. Confirm the rejection
4. The vendor receives a notification with your feedback

### Filtering Pending Products

Use the filter options to narrow down pending products:

- **Category**: Filter by product category
- **Organization**: Filter by vendor organization
- **Batch**: Filter by batch ID

### Bulk Actions

Currently, products must be approved or rejected individually. Batch approval features may be added in future updates.

## Unsynced Products Tab

### Overview

The Unsynced Products tab displays approved vendor-submitted products that haven't been uploaded to Catsy yet. This is where you select and upload products to Catsy PIM.

### Unsynced Products List

Each unsynced product shows:

- **Checkbox**: Select for upload
- **SKU**: Product identifier
- **Name**: Product name
- **Category**: Product category
- **Organization**: Vendor who submitted the product
- **Created**: Date the product was created

### Filtering Unsynced Products

Filter the unsynced products list by:

1. **Status**: 
   - Approved (default): Products ready for upload
   - All: Include draft and rejected products

2. **Category**: Filter by product category

3. **Organization**: Filter by vendor organization

4. **Batch**: Filter by batch ID

### Selecting Products for Upload

#### Individual Selection

- Click the checkbox next to each product you want to upload
- Selected products are highlighted

#### Select All

- Click the checkbox in the table header to select all products on the current page
- Click again to deselect all

#### Selection Summary

A blue banner at the bottom shows:
- Number of products selected
- "X products selected"

### Uploading Products to Catsy

#### Prerequisites

Before uploading:
- Products must have "approved" status
- Products must have all required attributes
- Products must be assigned to a valid category

#### Upload Process

1. Select one or more products (1-100 maximum)
2. Click the **Upload to Catsy** button in the top-right corner
3. Review the confirmation dialog:
   - Number of products to upload
   - Warning about the operation being irreversible
4. Click **Confirm Upload** to proceed
5. An upload progress modal appears

#### Upload Progress

During upload:
- Progress modal shows upload status
- Real-time progress updates
- Cannot be cancelled once started

#### Upload Results

After upload completes:
- Results modal displays summary:
  - **Successful**: Products successfully created in Catsy
  - **Failed**: Products that failed to upload
  - **Skipped**: Products that were skipped (e.g., already exist)

- For failed products:
  - Error message explaining the failure
  - Product SKU and name
  - Suggested actions

#### After Upload

Successfully uploaded products:
- Receive a Catsy ID
- Appear in the Synced Products tab after the next sync
- Are removed from the Unsynced Products list

### Upload Limitations

- **Maximum**: 100 products per upload operation
- **Minimum**: 1 product required
- **Timeout**: Large uploads may take several minutes

### Troubleshooting Upload Issues

Common upload errors:

**Authentication Failed**
- Cause: Invalid Catsy credentials
- Solution: Contact system administrator to verify Catsy API configuration

**Product Already Exists**
- Cause: Product with same SKU already exists in Catsy
- Solution: Product is skipped automatically

**Missing Required Attributes**
- Cause: Product missing required Catsy attributes
- Solution: Edit product to add missing attributes, then retry

**Category Not Found**
- Cause: Product category doesn't exist in Catsy
- Solution: Sync categories from Catsy, then retry upload

**Network Timeout**
- Cause: Connection to Catsy timed out
- Solution: Retry the upload with fewer products

## Upload History Tab

### Overview

The Upload History tab provides a complete record of all product upload operations to Catsy, including success/failure statistics and detailed results.

### History List View

Each upload record displays:

- **Upload ID**: Unique identifier for the upload operation
- **Date & Time**: When the upload was performed
- **Uploaded By**: Admin user who initiated the upload
- **Success Count**: Number of products successfully uploaded (green badge)
- **Failed Count**: Number of products that failed (red badge)
- **Skipped Count**: Number of products skipped (gray badge)
- **View Details Button**: Opens detailed results

### Viewing Upload Details

To view detailed results for an upload:

1. Click the **View Details** button on any upload record
2. The Upload History Detail Modal opens

#### Upload History Detail Modal

The detail modal shows:

**Summary Section**:
- Upload ID
- Upload date and time
- Admin user who performed the upload
- Total products processed
- Success, failed, and skipped counts

**Product Results Table**:
- Lists all products included in the upload
- Shows status for each product (Success, Failed, Skipped)
- Displays error messages for failed products
- Includes product SKU, name, and Catsy ID (if successful)

**Filtering Results**:
- Filter by status (All, Success, Failed, Skipped)
- Search by SKU or product name

### Understanding Upload Results

**Successful Upload**:
- Product created in Catsy
- Catsy ID assigned
- Product now appears in Synced Products

**Failed Upload**:
- Product not created in Catsy
- Error message explains the reason
- Product remains in Unsynced Products
- Can be retried after fixing the issue

**Skipped Upload**:
- Product already exists in Catsy
- No action taken
- Product may already be synced

### Downloading Upload Results

To download upload results:

1. Open the upload detail modal
2. Click the **Download Results** button (if available)
3. Excel file downloads with complete results

### History Pagination

- Default: Shows 20 most recent uploads
- Use pagination controls to view older uploads
- Sorted by date (newest first)

## Best Practices

### Product Sync

1. **Regular Syncing**: Sync products from Catsy at least daily to keep data current
2. **Monitor Sync Status**: Check the last sync timestamp to ensure syncs are completing
3. **Incremental Syncs**: Let the system use incremental syncs for efficiency
4. **Full Sync**: Perform a full sync if you notice data discrepancies

### Product Approval

1. **Review Thoroughly**: Check all product attributes before approving
2. **Verify Categories**: Ensure products are assigned to correct categories
3. **Provide Clear Feedback**: When rejecting, explain what needs to be corrected
4. **Timely Reviews**: Review pending products promptly to avoid vendor delays

### Product Upload

1. **Start Small**: Upload a few products first to verify the process
2. **Batch Uploads**: Group related products for easier tracking
3. **Verify Results**: Always check upload results for failures
4. **Fix and Retry**: Address failed uploads promptly
5. **Monitor History**: Review upload history regularly for patterns

### Data Quality

1. **Completeness Scores**: Aim for high completeness scores (80%+)
2. **Required Attributes**: Ensure all required attributes are populated
3. **Category Assignment**: Verify products have appropriate categories
4. **Duplicate Prevention**: Check for existing products before uploading

## Common Issues and Solutions

### Products Not Appearing After Sync

**Problem**: Products synced from Catsy don't appear in the list

**Solutions**:
- Wait for sync to complete (check progress indicator)
- Refresh the page
- Check filters - you may be filtering out the products
- Verify products exist in Catsy

### Upload Fails for All Products

**Problem**: All products fail during upload to Catsy

**Solutions**:
- Check Catsy API credentials with system administrator
- Verify network connectivity
- Check Catsy service status
- Review error messages for specific issues

### Products Stuck in Pending

**Problem**: Products remain in pending status indefinitely

**Solutions**:
- Ensure you're on the Pending Approval tab
- Check if products need admin approval
- Verify products aren't filtered out
- Refresh the page

### Completeness Score Low

**Problem**: Products have low completeness scores

**Solutions**:
- Review product attributes in detail view
- Identify missing required attributes
- Work with vendors to provide complete data
- Update products in Catsy if needed

### Upload History Not Showing

**Problem**: Upload history is empty or missing records

**Solutions**:
- Verify uploads have been performed
- Check date range filters (if applicable)
- Refresh the page
- Contact support if history is missing

## Related Topics

### Core Management Features
- **[Batch Management](./batch-management.md)** - Review vendor batch submissions before approval
- **[Category Management](./category-management.md)** - Manage product categories synced from Catsy
- **[Attribute Management](./attribute-management.md)** - Manage product attributes
- **[Organization Management](./organization-management.md)** - Manage vendor organizations submitting products

### Getting Started
- **[Getting Started](./getting-started.md)** - Admin role overview and first steps
- **[Dashboard](./dashboard.md)** - View product statistics and metrics
- **[Notifications](./notifications.md)** - Receive notifications about product uploads
- **[Settings](./settings.md)** - Update profile and system settings

### Common Documentation
- **[Troubleshooting](../common/troubleshooting.md)** - Solutions for sync and upload issues

### Understanding Vendor Experience
- **Vendor Product Upload** - How vendors submit products
- **Vendor Product Management** - How vendors view their products
- **Vendor Batch Tracking** - How vendors track submissions

---

**Back to**: [Admin Documentation](./README.md) | [Home](../README.md)

## Tips

- Use the search function to quickly find specific products by SKU
- Monitor the completeness score to identify products needing more data
- Review upload history regularly to track upload success rates
- Keep categories synced from Catsy to avoid upload failures
- Approve pending products promptly to maintain vendor satisfaction
- Upload products in smaller batches for easier troubleshooting
