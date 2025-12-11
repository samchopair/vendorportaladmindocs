# Admin Attribute Management

**Navigation**: [Home](../README.md) > [Admin Documentation](./README.md) > Attribute Management

## Overview

The Attribute Management interface allows administrators to create, manage, and organize product attributes and attribute groups in the Vendor Portal. Attributes define the characteristics and properties that vendors can specify for their products (such as color, size, material, dimensions, etc.). Attribute groups organize related attributes together and control which attributes vendors can access when building templates and uploading products.

## Key Concepts

### Attributes

**Attributes** are individual product characteristics or properties that vendors fill in when submitting products. Each attribute has:
- **Name**: Display name shown to users (e.g., "Product Color")
- **Attribute Key**: Internal identifier used in data processing (e.g., "color")
- **Type**: Data type (Text, Number, Dropdown, Date)
- **Required**: Whether the attribute must be filled in
- **Catsy ID**: External identifier from Catsy PIM system (if synced)

### Attribute Groups

**Attribute Groups** are collections of related attributes that can be assigned to vendor users. They serve two main purposes:
1. **Organization**: Group related attributes together (e.g., "Dimensions", "Materials", "Specifications")
2. **Access Control**: Control which attributes vendors can see and edit

### Attribute Group Visibility

Attribute groups have visibility settings that determine their scope:
- **Public**: Available to all vendor users by default
- **Vendor-Specific**: Restricted to specific vendor organizations

### Syncing from Catsy

Attributes and attribute groups can be synchronized from the Catsy PIM system. This ensures consistency between the Vendor Portal and your product information management system. Synced attributes are automatically created or updated based on Catsy's definitions.

## Accessing Attribute Management

1. Sign in as an admin user
2. Navigate to **Attributes** in the sidebar
3. The Attribute Management page displays:
   - List of all attributes
   - List of all attribute groups
   - Sync controls
   - Create/edit/delete actions

## Managing Attributes

### Viewing Attributes

The attributes list displays:
- **Name**: Attribute display name
- **Key**: Internal identifier
- **Type**: Data type (Text, Number, Dropdown, Date)
- **Required**: Whether the attribute is mandatory
- **Groups**: Which attribute groups contain this attribute
- **Catsy ID**: External identifier (if synced)
- **Created**: When the attribute was created

### Creating a New Attribute

Follow these steps to create a custom attribute:

1. Click the **Create Attribute** button
2. Fill in the attribute details:
   - **Name**: Enter a descriptive name (e.g., "Product Weight")
   - **Attribute Key**: Enter a unique identifier (e.g., "weight")
   - **Type**: Select the data type:
     - **Text**: For text values (names, descriptions)
     - **Number**: For numeric values (dimensions, quantities)
     - **Dropdown**: For predefined options (sizes, colors)
     - **Date**: For date values (release dates, expiration)
   - **Required**: Check if this attribute must be filled in
   - **Group**: Optionally assign to an attribute group
3. Click **Create Attribute**

The new attribute is now available for use in attribute groups and templates.

### Editing Attributes

To modify an existing attribute:

1. Click the **Edit** button next to the attribute
2. Update the desired fields:
   - Name
   - Type
   - Required status
3. Click **Save Changes**

**Note**: Changing the attribute key is not recommended after vendors have started using it, as this may break existing product data.

### Deleting Attributes

To remove an attribute:

1. Click the **Delete** button next to the attribute
2. Confirm the deletion in the dialog

**Warning**: Deleting an attribute will:
- Remove it from all attribute groups
- Potentially affect existing product data
- Cannot be undone

Only delete attributes that are no longer needed and not actively used by vendors.

## Managing Attribute Groups

### Viewing Attribute Groups

The attribute groups list displays:
- **Name**: Group display name
- **Visibility**: Public or Vendor-Specific
- **Organization**: Assigned organization (for vendor-specific groups)
- **Attributes**: Number of attributes in the group
- **Created**: When the group was created

### Creating an Attribute Group

Follow these steps to create a new attribute group:

1. Click the **Create Attribute Group** button
2. Fill in the group details:
   - **Name**: Enter a descriptive name (e.g., "Product Dimensions")
   - **Visibility**: Select visibility level:
     - **Public**: Available to all vendors
     - **Vendor-Specific**: Restricted to a specific organization
   - **Organization**: If vendor-specific, select the organization
3. Select attributes to include:
   - Browse the list of available attributes
   - Check the boxes for attributes to add to this group
   - You can add multiple attributes at once
4. Click **Create Group**

The new attribute group is now available for assignment to vendor users.

### Editing Attribute Groups

To modify an existing attribute group:

1. Click the **Edit** button next to the group
2. Update the desired fields:
   - **Name**: Change the group name
   - **Visibility**: Change visibility level
   - **Organization**: Change organization assignment (for vendor-specific groups)
   - **Attributes**: Add or remove attributes from the group
3. Click **Save Changes**

Changes to attribute groups immediately affect:
- Vendor users assigned to this group
- Templates built using this group
- Available attributes in the upload process

### Deleting Attribute Groups

To remove an attribute group:

1. Click the **Delete** button next to the group
2. Confirm the deletion in the dialog

**Note**: Deleting an attribute group will:
- Remove it from user assignments
- Not delete the individual attributes (they remain available)
- Affect vendors who were assigned this group

## Assigning Attribute Groups to Vendors

Attribute groups control which attributes vendor users can access when building templates and uploading products. Assignment is done through User Management.

### Step-by-Step: Assigning Attribute Groups

1. Navigate to **User Management** in the sidebar
2. Find the vendor user you want to configure
3. Click the **Edit** button for that user
4. Scroll to the **Allowed Attribute Groups** section
5. Review the list of available attribute groups
6. Check the boxes for groups this user should access:
   - Each group shows its name and visibility level
   - Select all groups relevant to the user's products
7. Click **Save Changes**

The vendor user can now access attributes from the assigned groups when:
- Building Excel templates
- Uploading products
- Viewing product details

### Best Practices for Assignment

- **Match to Product Categories**: Assign groups based on the types of products the vendor submits
- **Start Minimal**: Begin with essential groups and add more as needed
- **Review Regularly**: Audit assignments when vendors change product lines
- **Use Public Groups**: For common attributes used by all vendors
- **Use Vendor-Specific Groups**: For specialized attributes unique to certain vendors

## Syncing Attributes from Catsy

The Vendor Portal can synchronize attribute definitions from the Catsy PIM system to ensure consistency.

### Step-by-Step: Syncing Attributes

1. Navigate to **Attribute Management**
2. Click the **Sync from Catsy** button
3. The sync process starts in the background:
   - A notification appears confirming sync has started
   - The sync runs asynchronously without blocking your work
4. Monitor sync progress:
   - Check the notification center for updates
   - The sync status shows: Pending → In Progress → Completed
5. Review sync results:
   - Number of attributes created
   - Number of attributes updated
   - Any errors or warnings

### Sync Behavior

The sync process:
- **Creates** new attributes found in Catsy but not in the portal
- **Updates** existing attributes if Catsy data has changed
- **Preserves** local customizations where possible
- **Incremental**: Only syncs changes since last sync (when possible)

### After Syncing

After a successful sync:
- Review newly created attributes
- Assign new attributes to appropriate attribute groups
- Update vendor user assignments if needed
- Notify vendors of new available attributes

## Attribute Types Explained

### Text Attributes

Used for text-based values:
- Product names
- Descriptions
- Material names
- Brand names
- SKU codes

**Example**: "Product Description" (attribute_key: "description")

### Number Attributes

Used for numeric values:
- Dimensions (length, width, height)
- Weight
- Quantity
- Price
- Capacity

**Example**: "Product Weight" (attribute_key: "weight")

### Dropdown Attributes

Used for predefined options:
- Sizes (Small, Medium, Large)
- Colors (Red, Blue, Green)
- Status values
- Categories

**Example**: "Product Size" (attribute_key: "size")

### Date Attributes

Used for date values:
- Release dates
- Expiration dates
- Manufacturing dates
- Warranty end dates

**Example**: "Release Date" (attribute_key: "release_date")

## Common Workflows

### Workflow 1: Setting Up Attributes for a New Product Category

1. **Identify Required Attributes**:
   - Determine what information is needed for the product category
   - List all characteristics vendors should provide

2. **Create Attributes**:
   - Create each attribute with appropriate name and type
   - Mark essential attributes as required
   - Use consistent naming conventions

3. **Create Attribute Group**:
   - Create a new attribute group for the category
   - Add all relevant attributes to the group
   - Set appropriate visibility (usually Public)

4. **Assign to Vendors**:
   - Navigate to User Management
   - Assign the new attribute group to relevant vendor users

5. **Test**:
   - Have a vendor user build a template
   - Verify all attributes appear correctly
   - Test uploading sample data

### Workflow 2: Adding a New Attribute to Existing Groups

1. **Create the Attribute**:
   - Click Create Attribute
   - Fill in name, key, type, and required status

2. **Add to Groups**:
   - Edit each relevant attribute group
   - Add the new attribute to the group
   - Save changes

3. **Notify Vendors**:
   - Inform affected vendors of the new attribute
   - Provide guidance on how to use it
   - Update any documentation or templates

### Workflow 3: Restricting Attributes to Specific Vendors

1. **Create Vendor-Specific Group**:
   - Create a new attribute group
   - Set visibility to "Vendor-Specific"
   - Select the target organization

2. **Add Specialized Attributes**:
   - Add attributes unique to this vendor
   - Include any custom fields they need

3. **Assign to Users**:
   - Edit users in the target organization
   - Assign the vendor-specific group
   - Verify they can access the attributes

## Troubleshooting

### Issue: Vendor Cannot See Expected Attributes

**Possible Causes**:
- Attribute not added to any group assigned to the vendor
- Vendor not assigned to the correct attribute groups
- Attribute group visibility set incorrectly

**Solutions**:
1. Verify the attribute exists and is in an attribute group
2. Check the vendor user's assigned attribute groups
3. Ensure the attribute group visibility allows access
4. Verify the attribute group contains the expected attributes

### Issue: Sync from Catsy Fails

**Possible Causes**:
- Catsy API connection issues
- Authentication problems
- Network connectivity issues
- Catsy service temporarily unavailable

**Solutions**:
1. Check Catsy API credentials in system settings
2. Verify network connectivity
3. Review error message in sync status
4. Wait a few minutes and try again
5. Contact Catsy support if issue persists

### Issue: Duplicate Attributes After Sync

**Possible Causes**:
- Attribute key mismatch between local and Catsy
- Manual attributes created with same name as Catsy attributes

**Solutions**:
1. Review attribute keys for consistency
2. Delete duplicate local attributes if Catsy version is authoritative
3. Update attribute keys to match Catsy identifiers
4. Re-sync to reconcile differences

### Issue: Required Attribute Not Enforced

**Possible Causes**:
- Attribute not marked as required
- Validation not configured correctly
- Template not reflecting required status

**Solutions**:
1. Edit the attribute and check "Required"
2. Verify validation rules are active
3. Have vendors download a fresh template
4. Test upload with missing required field

## Tips and Best Practices

### Attribute Naming

- Use clear, descriptive names that vendors will understand
- Be consistent with naming conventions (e.g., "Product Color" not "Color of Product")
- Avoid abbreviations unless universally understood
- Use title case for attribute names

### Attribute Keys

- Use lowercase with underscores (e.g., "product_weight")
- Keep keys short but meaningful
- Never change keys after vendors start using them
- Match Catsy keys when syncing

### Attribute Groups

- Create logical groupings (e.g., "Dimensions", "Materials", "Specifications")
- Keep groups focused and not too large (5-15 attributes per group)
- Use descriptive group names
- Document the purpose of each group

### Access Control

- Start with public groups for common attributes
- Use vendor-specific groups sparingly for truly unique needs
- Review and audit group assignments quarterly
- Remove unused groups to reduce clutter

### Syncing

- Sync regularly to stay current with Catsy
- Schedule syncs during low-traffic periods
- Review sync results after each operation
- Keep a log of sync operations for troubleshooting

### Data Quality

- Mark truly essential attributes as required
- Use appropriate data types for validation
- Provide clear descriptions for complex attributes
- Test attribute configurations before rolling out to vendors

## Related Topics

### Core Management Features
- **[User Management](./user-management.md)** - Assigning attribute groups to vendor users
- **[Product Management](./product-management.md)** - Viewing product attributes
- **[Batch Management](./batch-management.md)** - Review product attributes in batches
- **[Category Management](./category-management.md)** - Categories and attributes work together

### Getting Started
- **[Getting Started](./getting-started.md)** - Admin role overview and first steps
- **[Dashboard](./dashboard.md)** - Admin dashboard overview
- **[Notifications](./notifications.md)** - Receive notifications about sync operations
- **[Settings](./settings.md)** - Configure Catsy API integration

### Common Documentation
- **[Troubleshooting](../common/troubleshooting.md)** - Solutions for attribute sync issues

### Understanding Vendor Experience
- **Vendor Template Builder** - How attribute groups affect template building
- **Vendor Product Upload** - How vendors fill in attribute values

---

**Back to**: [Admin Documentation](./README.md) | [Home](../README.md)
