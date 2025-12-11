# Category Management

**Navigation**: [Home](../README.md) > [Admin Documentation](./README.md) > Category Management

## Overview

The Category Management interface allows administrators to view and synchronize product categories from Catsy. Categories provide a hierarchical classification system that helps organize products into logical groups, making it easier for vendors to classify their products and for you to manage your product catalog.

Categories are synchronized from Catsy's Product Information Management (PIM) system and stored locally in the Vendor Portal database. This ensures that vendors always have access to the current category structure when building templates and uploading products.

## Key Concepts

**Category**: A classification label used to organize products into logical groups (e.g., "Electronics", "Furniture", "Apparel")

**Category Hierarchy**: A tree structure where categories can have parent-child relationships, creating a multi-level classification system

**Category Tree**: A visual representation of the category hierarchy showing parent categories and their subcategories

**Catsy Sync**: The process of fetching the latest category data from Catsy and updating the local database

**Incremental Sync**: A sync operation that only updates categories that have changed since the last sync, improving performance

**Full Sync**: A complete sync operation that fetches all categories from Catsy, typically used for the first sync or after major changes

## Accessing Category Management

1. Log in as an admin user
2. Click **Categories** in the left sidebar navigation
3. The Category Management page displays the category tree and sync controls

## Category Tree Overview

The category tree displays all categories in a hierarchical structure, showing the relationships between parent and child categories.

### Tree Structure

- **Root Categories**: Top-level categories with no parent (displayed at the first level)
- **Subcategories**: Child categories nested under their parent categories
- **Expandable Nodes**: Categories with children show an expand/collapse icon
- **Category Names**: Each node displays the category name
- **Category IDs**: Catsy category IDs are stored but not displayed in the tree view

### Navigating the Tree

1. **Expand Categories**: Click the arrow icon or category name to expand and view subcategories
2. **Collapse Categories**: Click the arrow icon again to collapse and hide subcategories
3. **Scroll**: The tree is scrollable if it exceeds the visible area (max height: 600px)
4. **Search**: Use your browser's find function (Ctrl+F or Cmd+F) to locate specific categories

### Tree States

#### Loading State
- **What you see**: Spinning loader icon in the center
- **What it means**: Categories are being fetched from the database
- **What to do**: Wait a few seconds for the data to load

#### Empty State
- **What you see**: "No categories found in the database" message
- **What it means**: No categories have been synced from Catsy yet
- **What to do**: Click the "Sync Categories" button to fetch categories from Catsy

#### Error State
- **What you see**: Red error icon with error message
- **What it means**: Failed to load categories from the database
- **What to do**: 
  - Refresh the page
  - Check your internet connection
  - Contact system administrator if error persists

#### Success State
- **What you see**: Full category tree with expandable nodes
- **What it means**: Categories loaded successfully
- **What to do**: Browse the tree to view category structure

## Syncing Categories from Catsy

Categories must be synchronized from Catsy to populate the Vendor Portal database. This sync process fetches the latest category data and updates the local database.

### When to Sync Categories

Sync categories in these situations:
- **First-time setup**: When initially setting up the Vendor Portal
- **New categories added**: When Catsy has new categories that vendors need to use
- **Category changes**: When category names or hierarchy have been updated in Catsy
- **Regular maintenance**: Periodically (e.g., weekly or monthly) to ensure categories are current
- **After Catsy updates**: Following major changes to the Catsy category structure

### Step-by-Step: Syncing Categories

1. Navigate to the Category Management page (Categories in sidebar)
2. Click the **Sync Categories** button in the top-right corner
3. The button changes to show sync progress:
   - "Starting sync..." - Sync is being initiated
   - "Syncing... (X processed)" - Sync is running, showing items processed
4. Wait for the sync to complete
5. A success toast notification appears when sync completes:
   - "Categories synced successfully! X created, Y updated."
6. The category tree automatically refreshes with the latest data

### Sync Process Details

**Background Processing**: Category sync runs in the background, allowing you to continue using the portal while sync is in progress

**Incremental Sync**: After the first sync, subsequent syncs only fetch categories that have changed since the last sync, improving performance

**Full Sync**: The first sync fetches all categories from Catsy

**Sync Status Tracking**: The system tracks sync progress and displays the number of items processed

**Error Handling**: If sync fails, an error toast notification appears with details

### Sync Button States

- **Normal**: "Sync Categories" with refresh icon
- **Starting**: "Starting sync..." with spinning icon (button disabled)
- **Running**: "Syncing... (X processed)" with spinning icon (button disabled)
- **Completed**: Returns to normal state, button re-enabled

### Understanding Sync Results

After a successful sync, the toast notification shows:
- **Items Created**: Number of new categories added to the database
- **Items Updated**: Number of existing categories that were modified
- **Total Processed**: Sum of created and updated items

**Example Results**:
```
"Categories synced successfully! 15 created, 3 updated."
```
This means:
- 15 new categories were added
- 3 existing categories were updated
- Total of 18 categories were processed

### Sync Performance

- **First Sync**: May take 30-60 seconds depending on the number of categories in Catsy
- **Incremental Sync**: Typically completes in 5-15 seconds
- **Large Catalogs**: Systems with thousands of categories may take longer

## Category Hierarchy

Understanding the category hierarchy helps you manage products and assist vendors with category selection.

### Hierarchy Levels

Categories can have multiple levels of depth:
- **Level 1**: Root categories (e.g., "Electronics")
- **Level 2**: Subcategories (e.g., "Computers", "Mobile Devices")
- **Level 3**: Sub-subcategories (e.g., "Laptops", "Desktops")
- **Level 4+**: Additional nesting as needed

### Parent-Child Relationships

- **Parent Category**: A category that contains other categories
- **Child Category**: A category nested under a parent
- **Leaf Category**: A category with no children (end of the branch)

### Hierarchy Example

```
Electronics (Root)
├── Computers (Child of Electronics)
│   ├── Laptops (Child of Computers)
│   ├── Desktops (Child of Computers)
│   └── Tablets (Child of Computers)
├── Mobile Devices (Child of Electronics)
│   ├── Smartphones (Child of Mobile Devices)
│   └── Accessories (Child of Mobile Devices)
└── Audio (Child of Electronics)
    ├── Headphones (Child of Audio)
    └── Speakers (Child of Audio)
```

### Using Hierarchy for Product Classification

- **Specific Classification**: Vendors should select the most specific category that applies to their product
- **Leaf Categories**: Products are typically assigned to leaf categories (end nodes)
- **Parent Categories**: Used for organization and navigation, not typically for product assignment

## Category Data Structure

Each category in the system contains:
- **Category ID**: Unique identifier from Catsy (e.g., "CAT-12345")
- **Category Name**: Human-readable name (e.g., "Laptops")
- **Parent ID**: ID of the parent category (null for root categories)
- **Active Status**: Whether the category is active in Catsy
- **Created Date**: When the category was first synced
- **Updated Date**: When the category was last modified

## Category Management Workflows

### Workflow: Initial Category Setup

1. **Access Category Management**
   - Navigate to Categories page
   - Verify no categories exist (empty state)

2. **Perform First Sync**
   - Click "Sync Categories" button
   - Wait for sync to complete (may take 30-60 seconds)
   - Verify success notification appears

3. **Review Category Tree**
   - Expand root categories to view structure
   - Verify all expected categories are present
   - Note any missing or unexpected categories

4. **Communicate to Vendors**
   - Inform vendors that categories are available
   - Provide guidance on category selection
   - Share category hierarchy documentation if needed

### Workflow: Regular Category Maintenance

1. **Schedule Regular Syncs**
   - Set a recurring schedule (e.g., weekly)
   - Sync categories at consistent times

2. **Monitor Catsy Changes**
   - Stay informed about Catsy category updates
   - Sync after major Catsy changes

3. **Verify Sync Results**
   - Review sync notifications for created/updated counts
   - Investigate unexpected changes
   - Communicate significant changes to vendors

4. **Troubleshoot Issues**
   - Address any sync failures immediately
   - Verify category data integrity
   - Contact Catsy support if needed

### Workflow: Handling Sync Failures

1. **Identify Failure**
   - Error toast notification appears
   - Note the error message details

2. **Check Common Issues**
   - Verify internet connection
   - Check Catsy API status
   - Review Catsy API credentials in settings

3. **Retry Sync**
   - Wait a few minutes
   - Click "Sync Categories" again
   - Monitor for success or repeated failure

4. **Escalate if Needed**
   - If sync continues to fail, contact system administrator
   - Provide error message details
   - Check Catsy API logs for more information

## Common Issues and Solutions

### Issue: No Categories Displayed

**Symptom**: Empty state message "No categories found in the database"

**Possible Causes**:
- Categories have never been synced
- Previous sync failed
- Database connection issues

**Solutions**:
1. Click "Sync Categories" to fetch categories from Catsy
2. Wait for sync to complete
3. Refresh the page if categories don't appear
4. Check sync status for errors

### Issue: Sync Button Stuck in "Syncing" State

**Symptom**: Button shows "Syncing..." but never completes

**Possible Causes**:
- Background task failed silently
- Network timeout
- Catsy API unavailable

**Solutions**:
1. Refresh the page to reset button state
2. Check if categories were actually synced (tree may have updated)
3. Try syncing again
4. Contact system administrator if issue persists

### Issue: Sync Fails with Error

**Symptom**: Error toast notification appears with error message

**Common Error Messages**:
- "Failed to connect to Catsy API": Network or API connection issue
- "Authentication failed": Invalid Catsy API credentials
- "Timeout": Catsy API took too long to respond
- "Invalid response": Catsy API returned unexpected data

**Solutions**:
1. **Connection Errors**: Check internet connection and Catsy API status
2. **Authentication Errors**: Verify Catsy API credentials in settings
3. **Timeout Errors**: Wait and retry; Catsy may be experiencing high load
4. **Invalid Response**: Contact Catsy support; API may have changed

### Issue: Categories Missing After Sync

**Symptom**: Some expected categories don't appear in the tree

**Possible Causes**:
- Categories are inactive in Catsy
- Categories were deleted in Catsy
- Sync didn't complete fully

**Solutions**:
1. Verify categories exist and are active in Catsy
2. Perform another sync to ensure all data was fetched
3. Check sync results for number of items processed
4. Contact Catsy support to verify category status

### Issue: Duplicate Categories

**Symptom**: Same category appears multiple times in the tree

**Possible Causes**:
- Data inconsistency in Catsy
- Sync process error
- Database corruption

**Solutions**:
1. Refresh the page to rule out display issue
2. Contact system administrator to check database
3. May require manual database cleanup
4. Report issue to Catsy support

### Issue: Category Tree Not Expanding

**Symptom**: Clicking on categories doesn't expand them

**Possible Causes**:
- Browser JavaScript error
- UI component issue
- Categories have no children

**Solutions**:
1. Refresh the page
2. Check browser console for JavaScript errors
3. Verify categories actually have children in Catsy
4. Try a different browser

## Tips and Best Practices

### Sync Scheduling

- **Regular Syncs**: Sync categories weekly or monthly to stay current
- **After Catsy Updates**: Sync immediately after major Catsy changes
- **Before Vendor Onboarding**: Ensure categories are current before onboarding new vendors
- **Low-Traffic Times**: Schedule syncs during low-traffic periods to minimize impact

### Category Verification

- **Review Sync Results**: Always check the success notification for created/updated counts
- **Spot Check**: Periodically expand the tree to verify category structure
- **Compare with Catsy**: Occasionally compare the tree with Catsy to ensure accuracy
- **Document Changes**: Keep a log of significant category changes for reference

### Vendor Communication

- **Notify of Changes**: Inform vendors when categories are added or changed
- **Provide Guidance**: Help vendors understand the category hierarchy
- **Category Mapping**: Assist vendors in selecting appropriate categories for their products
- **Update Documentation**: Keep vendor-facing category documentation current

### Performance Optimization

- **Incremental Syncs**: Rely on incremental syncs for regular updates (faster)
- **Full Syncs**: Only perform full syncs when necessary (slower but comprehensive)
- **Cache Utilization**: The tree data is cached for 5 minutes to improve load times
- **Monitor Sync Times**: Track sync duration to identify performance issues

### Troubleshooting Preparation

- **Document Catsy Credentials**: Keep Catsy API credentials accessible for troubleshooting
- **Monitor Sync History**: Track sync frequency and results over time
- **Establish Escalation Path**: Know who to contact for Catsy API issues
- **Test Sync Process**: Periodically test sync to ensure it's working correctly

## Integration with Other Features

### Product Management

- Categories are used to classify products during upload
- Products are assigned to specific categories
- Category filters help admins find products by classification

### Template Builder

- Vendors select categories when building Excel templates
- Category selection determines available attributes
- Category hierarchy guides vendors to appropriate classifications

### Batch Review

- Batch products display their assigned categories
- Category information helps admins verify product classification
- Incorrect categories can be identified during batch review

### Reporting and Analytics

- Categories enable product reporting by classification
- Dashboard charts may group data by category
- Category-based metrics help track product distribution

## Related Topics

### Core Management Features
- **[Product Management](./product-management.md)** - Products are organized by categories
- **[Batch Management](./batch-management.md)** - Review product categories in batches
- **[Attribute Management](./attribute-management.md)** - Attributes are often category-specific

### Getting Started
- **[Getting Started](./getting-started.md)** - Admin role overview and initial setup
- **[Dashboard](./dashboard.md)** - View category tree on the dashboard
- **[Notifications](./notifications.md)** - Receive notifications about sync operations
- **[Settings](./settings.md)** - Configure Catsy API integration

### Common Documentation
- **[Troubleshooting](../common/troubleshooting.md)** - Solutions for category sync issues

### Understanding Vendor Experience
- **Vendor Template Builder** - How vendors select categories for templates
- **Vendor Product Upload** - How vendors assign categories to products

---

**Back to**: [Admin Documentation](./README.md) | [Home](../README.md)

