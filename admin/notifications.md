# Admin Notifications

**Navigation**: [Home](../README.md) > [Admin Documentation](./README.md) > Notifications

## Overview

The Notification Center is your real-time communication hub for staying informed about important events in the Vendor Portal. As an admin, you receive notifications about vendor activities, batch submissions, product uploads, and system operations, helping you respond quickly to events that require your attention.

The notification system uses WebSocket technology to deliver instant updates while you're online, and persists all notifications to ensure you never miss important information even when offline.

## Key Concepts

**Notification Center**: A centralized interface for viewing and managing all your notifications

**Real-Time Delivery**: Notifications appear instantly via WebSocket when you're online

**Persistent Storage**: All notifications are saved to the database for later review

**Notification Types**: Different categories of notifications for various system events

**Priority Levels**: Notifications are categorized by importance (low, normal, high, urgent)

**Read Status**: Track which notifications you've reviewed

**Notification Preferences**: Control which notification types you receive and how they're displayed

## Accessing the Notification Center

### Opening the Notification Center

1. Look for the **bell icon** in the top-right corner of the navigation bar
2. The bell displays a **red badge** with the count of unread notifications
3. Click the bell icon to open the notification dropdown panel

### Notification Center Interface

The notification center displays:
- **Header**: "Notifications" title with unread count
- **Notification List**: Scrollable list of recent notifications (up to 20 most recent)
- **Individual Notifications**: Each showing icon, title, message, and timestamp
- **Mark All as Read**: Button to mark all notifications as read at once
- **View All**: Link to see complete notification history (if available)

### Notification Badge

The red badge on the bell icon shows:
- **Number**: Count of unread notifications
- **Visibility**: Only appears when you have unread notifications
- **Updates**: Automatically updates in real-time as new notifications arrive

## Notification Types for Admins

As an admin user, you receive the following types of notifications:

### Batch Submitted

**When it occurs**: A vendor submits a new batch of products for review

**What it contains**:
- Batch number (e.g., "BATCH-20251110-001")
- Vendor name and organization
- Number of products in the batch
- Link to batch detail page

**Example**:
```
Title: New Batch Submitted: BATCH-20251110-001
Message: John Smith from Acme Corp has submitted a new batch with 25 product(s) for review.
Action: Click to view batch details
```

**Priority**: Normal

**What to do**:
- Click the notification to navigate to the batch detail page
- Review the batch and approve or reject it
- Respond promptly to maintain vendor satisfaction

### Batch Approved

**When it occurs**: You or another admin approves a batch

**What it contains**:
- Batch number
- Number of products approved
- Approver name
- Link to batch detail page

**Example**:
```
Title: Batch Approved: BATCH-20251110-001
Message: Batch BATCH-20251110-001 with 25 product(s) has been approved by Admin User.
Action: Click to view batch details
```

**Priority**: Normal

**Note**: This notification is primarily sent to the vendor who submitted the batch, but admins may receive it for audit purposes depending on system configuration.

### Batch Rejected

**When it occurs**: You or another admin rejects a batch

**What it contains**:
- Batch number
- Number of products rejected
- Rejection reason
- Approver name
- Link to batch detail page

**Example**:
```
Title: Batch Rejected: BATCH-20251110-001
Message: Batch BATCH-20251110-001 with 25 product(s) has been rejected by Admin User. Reason: Missing required attributes.
Action: Click to view batch details
```

**Priority**: High

**Note**: This notification is primarily sent to the vendor who submitted the batch.

### Upload Complete

**When it occurs**: A product upload to Catsy finishes

**What it contains**:
- Number of products successfully uploaded
- Number of failed uploads
- Total product count
- Link to upload history page

**Example (Success)**:
```
Title: Upload Complete
Message: Successfully uploaded 50 product(s) to Catsy.
Action: Click to view upload history
```

**Example (Partial Failure)**:
```
Title: Upload Complete with Errors
Message: Uploaded 45 product(s) successfully, but 5 product(s) failed. Please check the upload history for details.
Action: Click to view upload history
```

**Example (Complete Failure)**:
```
Title: Upload Failed
Message: Failed to upload 50 product(s) to Catsy. Please check the upload history for details.
Action: Click to view upload history
```

**Priority**: Normal (success/partial), High (complete failure)

**What to do**:
- Review upload results in the upload history page
- Investigate and resolve any failed uploads
- Check Catsy API connection if all uploads failed

### Sync Started

**When it occurs**: A sync operation (products, categories, attributes) begins

**What it contains**:
- Sync type (products, categories, attributes)
- Timestamp

**Example**:
```
Type: Sync Started
Message: Product sync to Catsy has started.
```

**Priority**: Low

**Note**: This is a transient notification that appears in real-time but may not be persisted to the database.

### Sync Progress

**When it occurs**: During an ongoing sync operation

**What it contains**:
- Sync type
- Progress percentage
- Current count and total count
- Timestamp

**Example**:
```
Type: Sync Progress
Message: Syncing products: 50% complete (25/50 products)
```

**Priority**: Low

**Note**: This is a transient notification that updates in real-time and is not persisted to the database.

### Sync Complete

**When it occurs**: A sync operation finishes successfully

**What it contains**:
- Sync type
- Number of items synced
- Duration
- Link to relevant page

**Example**:
```
Title: Sync Complete
Message: Successfully synced 50 products to Catsy in 2 minutes.
Action: Click to view products
```

**Priority**: Normal

### Sync Error

**When it occurs**: A sync operation fails

**What it contains**:
- Sync type
- Error message
- Number of items that failed
- Link to troubleshooting page

**Example**:
```
Title: Sync Error
Message: Failed to sync products to Catsy. Error: Connection timeout. Please check Catsy API configuration.
Action: Click to view settings
```

**Priority**: High

**What to do**:
- Check Catsy API connection and credentials
- Review error logs for detailed information
- Retry the sync operation after resolving the issue
- Contact support if the problem persists

## Using the Notification Center

### Viewing Notifications

1. Click the bell icon to open the notification center
2. Scroll through the list of notifications
3. Each notification displays:
   - **Icon**: Visual indicator of notification type
   - **Title**: Brief summary of the event
   - **Message**: Detailed information
   - **Time**: How long ago the notification was created (e.g., "2 hours ago")
   - **Read Status**: Unread notifications have a blue dot or highlighted background

### Reading a Notification

1. Click on any notification in the list
2. The notification is marked as read automatically
3. If the notification has an action URL, you're navigated to the relevant page
4. The unread count badge decreases by one

### Marking Notifications as Read

**Individual Notification**:
- Click on the notification to mark it as read

**All Notifications**:
1. Click the **Mark All as Read** button at the bottom of the notification center
2. All unread notifications are marked as read
3. The unread count badge disappears

### Notification Timestamps

Notifications display relative timestamps:
- **Just now**: Created within the last minute
- **X minutes ago**: Created within the last hour
- **X hours ago**: Created within the last 24 hours
- **X days ago**: Created more than 24 hours ago
- **X weeks ago**: Created more than 7 days ago

### Notification Actions

Many notifications include action links that navigate you to relevant pages:
- **Batch notifications**: Navigate to batch detail page
- **Upload notifications**: Navigate to upload history page
- **Sync notifications**: Navigate to product or category management pages
- **Error notifications**: Navigate to settings or troubleshooting pages

## Notification Preferences

### Accessing Notification Preferences

1. Open the notification center by clicking the bell icon
2. Click the **gear icon** or **Preferences** button in the notification center header
3. The Notification Preferences modal opens

### Configuring Notification Types

Control which types of notifications you receive:

**Available Notification Types**:
- **Batch Submitted**: New batch submissions from vendors
- **Batch Approved**: Batch approval confirmations
- **Batch Rejected**: Batch rejection confirmations
- **Upload Complete**: Product upload completion notifications
- **Sync Started**: Sync operation start notifications
- **Sync Progress**: Real-time sync progress updates
- **Sync Complete**: Sync operation completion notifications
- **Sync Error**: Sync operation error notifications

**How to configure**:
1. Open notification preferences
2. Toggle each notification type on or off using the switches
3. Enabled types show a blue switch; disabled types show a gray switch
4. Changes are saved automatically

**Best Practices**:
- Keep "Batch Submitted" enabled to stay informed about vendor activity
- Enable "Upload Complete" and "Sync Error" for critical system events
- Disable "Sync Progress" if you find real-time updates distracting
- Customize based on your role and responsibilities

### Display Preferences

Control how notifications are displayed:

**Show Toast Notifications**:
- **Enabled**: Notifications appear as toast popups in the corner of the screen
- **Disabled**: Notifications only appear in the notification center
- **Recommendation**: Enable for important notifications you don't want to miss

**Play Sound**:
- **Enabled**: A sound plays when new notifications arrive
- **Disabled**: Notifications arrive silently
- **Recommendation**: Enable if you work in multiple browser tabs or windows

**How to configure**:
1. Open notification preferences
2. Toggle "Show Toast Notifications" on or off
3. Toggle "Play Sound" on or off
4. Changes are saved automatically

### Default Preferences

If you haven't configured preferences, the system uses these defaults:
- **All notification types**: Enabled
- **Show Toast Notifications**: Enabled
- **Play Sound**: Disabled

## Real-Time Notifications

### How Real-Time Delivery Works

The notification system uses WebSocket technology to deliver notifications instantly:

1. **Connection**: When you log in, your browser establishes a WebSocket connection to the server
2. **Online Status**: The server tracks that you're online and ready to receive notifications
3. **Instant Delivery**: When an event occurs, the server sends the notification immediately to your browser
4. **Persistence**: The notification is also saved to the database for later review

### Online vs Offline Behavior

**When you're online**:
- Notifications appear instantly in the notification center
- Toast notifications pop up (if enabled)
- Sound plays (if enabled)
- Unread count badge updates in real-time

**When you're offline**:
- Notifications are saved to the database
- When you log back in, you see all notifications you missed
- Unread count reflects all unread notifications

### Multiple Sessions

If you're logged in from multiple devices or browser tabs:
- Notifications are delivered to all active sessions
- Marking a notification as read in one session updates all sessions
- Unread count stays synchronized across all sessions

## Notification Workflow

### Daily Notification Review Routine

Follow this routine to stay on top of notifications:

1. **Check Unread Count**
   - Look at the bell icon badge when you log in
   - Note how many unread notifications you have

2. **Review New Notifications**
   - Open the notification center
   - Read through unread notifications
   - Click on notifications that require action

3. **Take Action**
   - Navigate to batch detail pages for new submissions
   - Review upload results for completed uploads
   - Investigate errors and sync failures

4. **Mark as Read**
   - Click "Mark All as Read" after reviewing all notifications
   - Keep your notification center organized

5. **Adjust Preferences**
   - If you're receiving too many notifications, adjust your preferences
   - Disable notification types that aren't relevant to your role

### Responding to Critical Notifications

**High Priority Notifications** (Batch Rejected, Upload Failed, Sync Error):
1. Read the notification immediately
2. Click to navigate to the relevant page
3. Investigate the issue using the provided details
4. Take corrective action (fix errors, retry operations, contact support)
5. Follow up to ensure the issue is resolved

**Normal Priority Notifications** (Batch Submitted, Upload Complete):
1. Review within a few hours
2. Take action based on your workflow
3. Respond to vendor submissions promptly

**Low Priority Notifications** (Sync Started, Sync Progress):
1. Review when convenient
2. Use for awareness of system activity
3. No immediate action required

## Tips and Best Practices

### Staying Organized

- **Review notifications daily** to avoid backlog
- **Mark notifications as read** after reviewing them
- **Use action links** to navigate directly to relevant pages
- **Adjust preferences** to reduce notification noise
- **Keep the notification center clean** by regularly marking items as read

### Optimizing Notification Settings

- **Enable critical notifications**: Batch Submitted, Upload Complete, Sync Error
- **Disable transient notifications**: Sync Progress if you find them distracting
- **Use toast notifications** for important events you don't want to miss
- **Disable sound** if you work in a shared environment

### Managing Notification Volume

If you're receiving too many notifications:
1. Review your notification preferences
2. Disable notification types that aren't relevant to your role
3. Consider disabling toast notifications and checking the center periodically
4. Coordinate with other admins to distribute notification responsibilities

### Accessibility

- **Keyboard Navigation**: Use Tab to navigate through notifications, Enter to open
- **Screen Reader Support**: All notifications have descriptive labels
- **Visual Indicators**: Unread notifications are clearly marked
- **Color Contrast**: Notification colors meet accessibility standards

## Common Issues

### Notifications Not Appearing

**Symptom**: New notifications don't appear in the notification center

**Possible Causes**:
- WebSocket connection lost
- Browser blocking WebSocket connections
- Notification type disabled in preferences
- Network connectivity issues

**Solutions**:
1. Refresh the page to re-establish WebSocket connection
2. Check browser console for WebSocket errors
3. Verify notification preferences are enabled
4. Check your internet connection
5. Try a different browser
6. Contact system administrator if issue persists

### Unread Count Incorrect

**Symptom**: Unread count badge doesn't match actual unread notifications

**Possible Causes**:
- Synchronization delay
- Multiple sessions with different states
- Browser cache issues

**Solutions**:
1. Refresh the page
2. Click "Mark All as Read" and refresh
3. Clear browser cache and cookies
4. Sign out and sign back in

### Toast Notifications Not Showing

**Symptom**: Toast notifications don't pop up when new notifications arrive

**Possible Causes**:
- Toast notifications disabled in preferences
- Browser notification permissions denied
- Browser blocking popups

**Solutions**:
1. Open notification preferences and enable "Show Toast Notifications"
2. Check browser notification permissions
3. Allow popups for the Vendor Portal domain
4. Refresh the page after changing settings

### Sound Not Playing

**Symptom**: No sound plays when notifications arrive

**Possible Causes**:
- Sound disabled in preferences
- Browser audio muted
- System volume muted

**Solutions**:
1. Open notification preferences and enable "Play Sound"
2. Check browser audio settings
3. Check system volume settings
4. Test with other audio on the website

### Missing Notifications

**Symptom**: Expected notifications didn't arrive

**Possible Causes**:
- Notification type disabled in preferences
- Event didn't trigger notification
- Notification delivery failed

**Solutions**:
1. Check notification preferences to ensure type is enabled
2. Verify the event actually occurred (check batch list, upload history, etc.)
3. Check with other admins to see if they received the notification
4. Review server logs for notification errors
5. Contact system administrator

## Related Topics

### Core Management Features
- **[Batch Management](./batch-management.md)** - Reviewing batches triggered by notifications
- **[Product Management](./product-management.md)** - Managing products and syncing to Catsy
- **[Category Management](./category-management.md)** - Syncing categories from Catsy
- **[Dashboard](./dashboard.md)** - Dashboard overview with pending batches widget

### Getting Started
- **[Getting Started](./getting-started.md)** - Admin role overview and first steps
- **[Settings](./settings.md)** - Configure notification preferences
- **[User Management](./user-management.md)** - Manage users who trigger notifications
- **[Organization Management](./organization-management.md)** - Manage organizations

### Common Documentation
- **[Notifications System](../common/notifications-system.md)** - Detailed notification system documentation
- **[Troubleshooting](../common/troubleshooting.md)** - Solutions for notification issues

### Understanding Vendor Experience
- **Vendor Notifications** - What notifications vendors receive
- **Vendor Batch Tracking** - How vendors track batch status

---

**Back to**: [Admin Documentation](./README.md) | [Home](../README.md)
