# Admin Settings

**Navigation**: [Home](../README.md) > [Admin Documentation](./README.md) > Settings

## Overview

The Settings page allows you to manage your personal profile information, update your password, and configure system-level settings. As an admin, you have access to both personal settings and system configuration options that affect the entire Vendor Portal.

## Key Concepts

**Profile Management**: Update your personal information like name and email

**Password Security**: Change your password and maintain account security

**System Settings**: Configure system-wide options (if available)

**Integration Settings**: Manage connections to external systems like Catsy

**User Preferences**: Control how you interact with the system

## Accessing Settings

### Opening Settings

1. Click on your **profile icon** or **name** in the top-right corner of the navigation bar
2. Select **Settings** from the dropdown menu
3. The Settings page opens with multiple tabs or sections

Alternative access:
- Some systems may have a **Settings** link in the sidebar navigation
- Look for a gear icon in the navigation bar

## Profile Management

### Viewing Your Profile

Your profile displays:
- **Name**: Your full name
- **Email**: Your email address (used for login)
- **Role**: Your user role (Admin)
- **Account Status**: Active/Inactive status
- **Created Date**: When your account was created
- **Last Updated**: When your profile was last modified

### Updating Your Name

1. Navigate to the **Profile** section in Settings
2. Find the **Name** field
3. Click in the field and edit your name
4. Click **Save Changes** or **Update Profile**
5. A confirmation message appears: "Profile updated successfully"

**Best Practices**:
- Use your full name for easy identification by other users
- Keep your name up to date if it changes
- Use a professional name format (e.g., "John Smith" not "johnny123")

### Updating Your Email

1. Navigate to the **Profile** section in Settings
2. Find the **Email** field
3. Click in the field and enter your new email address
4. You may be required to verify the new email address
5. Click **Save Changes** or **Update Profile**
6. Check your new email for a verification link (if required)
7. Click the verification link to confirm the change

**Important Notes**:
- Your email is used for login, so remember the new address
- Email addresses must be unique in the system
- You may be logged out after changing your email
- Some systems require email verification before the change takes effect

**Email Requirements**:
- Must be a valid email format (e.g., user@example.com)
- Must not already be in use by another user
- Cannot be empty

### Profile Picture

Some systems support profile pictures:
1. Navigate to the **Profile** section
2. Click on your current profile picture or the **Upload Photo** button
3. Select an image file from your computer
4. Crop or adjust the image if prompted
5. Click **Save** or **Upload**

**Image Requirements**:
- Supported formats: JPG, PNG, GIF
- Maximum file size: 5MB (typical)
- Recommended dimensions: 200x200 pixels or larger
- Square images work best

## Password Management

### Changing Your Password

1. Navigate to the **Security** or **Password** section in Settings
2. Enter your **Current Password**
3. Enter your **New Password**
4. Re-enter your new password in the **Confirm Password** field
5. Click **Change Password** or **Update Password**
6. A confirmation message appears: "Password changed successfully"
7. You may be logged out and required to sign in with your new password

### Password Requirements

Your new password must meet these security requirements:
- **Minimum length**: 8 characters
- **Uppercase letter**: At least one (A-Z)
- **Lowercase letter**: At least one (a-z)
- **Digit**: At least one number (0-9)
- **Special character**: At least one (e.g., !@#$%^&*) (may be optional)

**Password Strength Indicator**:
- As you type, a strength meter shows password quality
- **Weak**: Red - does not meet requirements
- **Fair**: Yellow - meets minimum requirements
- **Good**: Light green - includes variety of characters
- **Strong**: Dark green - long password with high complexity

### Password Security Best Practices

**Creating Strong Passwords**:
- Use a unique password not used on other websites
- Combine random words with numbers and symbols
- Avoid personal information (names, birthdays, addresses)
- Use a password manager to generate and store complex passwords
- Make it at least 12 characters long for better security

**Maintaining Password Security**:
- Change your password every 90 days (recommended)
- Never share your password with anyone
- Don't write down your password
- Use different passwords for different systems
- Enable two-factor authentication if available

**What to Avoid**:
- Common passwords (password123, admin, qwerty)
- Sequential characters (abc123, 123456)
- Repeated characters (aaaaaa, 111111)
- Dictionary words without modifications
- Personal information (your name, birthday, pet's name)

### Forgot Password

If you forget your password:
1. Go to the sign-in page
2. Click **Forgot Password?**
3. Enter your email address
4. Click **Send Reset Link**
5. Check your email for a password reset link
6. Click the link in the email
7. Enter your new password
8. Confirm your new password
9. Click **Reset Password**
10. Sign in with your new password

## System Settings

### Catsy Integration Settings

As an admin, you may have access to configure the Catsy API integration:

**API Configuration**:
- **API URL**: The base URL for the Catsy API
- **API Key**: Your Catsy API authentication key
- **API Secret**: Your Catsy API secret (if required)
- **Timeout**: Request timeout in seconds (default: 30)

**How to configure**:
1. Navigate to the **Integrations** or **System** section in Settings
2. Find the **Catsy Integration** section
3. Enter or update the API credentials
4. Click **Test Connection** to verify the settings
5. If successful, click **Save Settings**

**Testing the Connection**:
- Click **Test Connection** to verify Catsy API credentials
- A success message indicates the connection is working
- An error message provides details about connection failures
- Common errors: Invalid credentials, network timeout, API unavailable

**Security Notes**:
- API keys and secrets are sensitive information
- Only share credentials with authorized personnel
- Rotate API keys periodically for security
- Store credentials securely (they may be masked in the UI)

### Sync Settings

Configure how the system syncs data with Catsy:

**Sync Frequency**:
- **Manual**: Sync only when you trigger it manually
- **Scheduled**: Sync automatically at specified intervals
- **Real-time**: Sync immediately when changes occur (if supported)

**Sync Options**:
- **Auto-sync categories**: Automatically sync categories from Catsy daily
- **Auto-sync attributes**: Automatically sync attributes from Catsy daily
- **Sync on approval**: Automatically sync products to Catsy when batches are approved
- **Batch size**: Number of items to sync per batch (default: 50)

**How to configure**:
1. Navigate to the **Sync Settings** section
2. Select your preferred sync frequency
3. Enable or disable auto-sync options
4. Adjust batch size if needed
5. Click **Save Settings**

### Email Notification Settings

Configure system-wide email notification settings:

**Email Server Configuration**:
- **SMTP Server**: Email server address
- **SMTP Port**: Email server port (typically 587 or 465)
- **Username**: SMTP authentication username
- **Password**: SMTP authentication password
- **From Address**: Email address that notifications are sent from
- **From Name**: Display name for notification emails

**Email Notification Options**:
- **Send email notifications**: Enable or disable email notifications system-wide
- **Batch submission emails**: Send emails when batches are submitted
- **Batch approval emails**: Send emails when batches are approved
- **Batch rejection emails**: Send emails when batches are rejected
- **Daily digest**: Send daily summary emails to admins

**How to configure**:
1. Navigate to the **Email Settings** section
2. Enter SMTP server details
3. Click **Test Email** to send a test message
4. Enable or disable email notification types
5. Click **Save Settings**

### System Preferences

Configure general system preferences:

**Date and Time**:
- **Timezone**: Select your timezone for displaying dates and times
- **Date Format**: Choose date format (MM/DD/YYYY, DD/MM/YYYY, YYYY-MM-DD)
- **Time Format**: Choose 12-hour or 24-hour time format

**Display Options**:
- **Items per page**: Default number of items to show in lists (10, 20, 50, 100)
- **Theme**: Light or dark mode (if supported)
- **Language**: System language (if multiple languages are supported)

**How to configure**:
1. Navigate to the **Preferences** section
2. Select your preferred options
3. Click **Save Settings**
4. Some changes may require a page refresh

## User Preferences

### Notification Preferences

Control how you receive notifications:

**Notification Types**:
- Enable or disable specific notification types
- See [Notifications](./notifications.md) for detailed information

**Display Preferences**:
- **Show toast notifications**: Display popup notifications
- **Play sound**: Play sound when notifications arrive
- **Desktop notifications**: Show browser desktop notifications (requires permission)

**How to configure**:
1. Navigate to the **Notifications** section in Settings
2. Toggle notification types on or off
3. Adjust display preferences
4. Changes are saved automatically

For detailed information about notification preferences, see the [Notifications](./notifications.md) documentation.

### Dashboard Preferences

Customize your dashboard view:

**Widget Visibility**:
- Show or hide specific dashboard widgets
- Rearrange widget order (if supported)

**Default Filters**:
- Set default filters for batch list
- Set default filters for product list
- Set default date ranges for charts

**How to configure**:
1. Navigate to the **Dashboard** section in Settings
2. Toggle widgets on or off
3. Set default filter values
4. Click **Save Settings**
5. Return to the dashboard to see changes

### Data Export Preferences

Configure default options for data exports:

**Export Format**:
- **Excel**: Export as .xlsx files
- **CSV**: Export as .csv files
- **JSON**: Export as .json files (for technical users)

**Export Options**:
- **Include headers**: Include column headers in exports
- **Date format**: Format for dates in exports
- **Encoding**: Character encoding (UTF-8, ASCII, etc.)

**How to configure**:
1. Navigate to the **Export** section in Settings
2. Select your preferred export format
3. Enable or disable export options
4. Click **Save Settings**

## Account Security

### Active Sessions

View and manage your active login sessions:

**Session Information**:
- **Device**: Browser and operating system
- **Location**: IP address or geographic location
- **Last Active**: When the session was last used
- **Current Session**: Indicates your current session

**Managing Sessions**:
1. Navigate to the **Security** section in Settings
2. View the list of active sessions
3. Click **Sign Out** next to a session to terminate it
4. Click **Sign Out All Other Sessions** to terminate all sessions except your current one

**When to use**:
- If you suspect unauthorized access to your account
- After using a public or shared computer
- To ensure you're only logged in from known devices

### Two-Factor Authentication

Enable two-factor authentication (2FA) for enhanced security (if supported):

**Setting Up 2FA**:
1. Navigate to the **Security** section in Settings
2. Click **Enable Two-Factor Authentication**
3. Scan the QR code with your authenticator app (Google Authenticator, Authy, etc.)
4. Enter the 6-digit code from your authenticator app
5. Save your backup codes in a secure location
6. Click **Confirm**

**Using 2FA**:
- After entering your password, you'll be prompted for a 6-digit code
- Open your authenticator app and enter the current code
- Check "Trust this device" to skip 2FA for 30 days on this device

**Backup Codes**:
- Save your backup codes in a secure location
- Use backup codes if you lose access to your authenticator app
- Each backup code can only be used once
- Generate new backup codes if you run out

**Disabling 2FA**:
1. Navigate to the **Security** section in Settings
2. Click **Disable Two-Factor Authentication**
3. Enter your password to confirm
4. Enter a 6-digit code from your authenticator app
5. Click **Confirm**

### Login History

View your recent login activity:

**Login Information**:
- **Date and Time**: When the login occurred
- **Device**: Browser and operating system
- **Location**: IP address or geographic location
- **Status**: Success or failed attempt

**Reviewing Login History**:
1. Navigate to the **Security** section in Settings
2. View the list of recent logins
3. Look for any suspicious activity
4. Report unauthorized access to system administrator

**Security Alerts**:
- Failed login attempts may indicate someone trying to access your account
- Logins from unfamiliar locations should be investigated
- Multiple failed attempts may trigger account lockout

## Tips and Best Practices

### Profile Management

- **Keep information current**: Update your name and email when they change
- **Use professional information**: Your profile is visible to other users
- **Verify email changes**: Always verify new email addresses to maintain access

### Password Security

- **Use strong passwords**: Follow password requirements and best practices
- **Change regularly**: Update your password every 90 days
- **Don't reuse passwords**: Use unique passwords for each system
- **Use a password manager**: Store complex passwords securely
- **Enable 2FA**: Add an extra layer of security to your account

### System Configuration

- **Test before saving**: Use "Test Connection" buttons to verify settings
- **Document changes**: Keep a record of system configuration changes
- **Backup credentials**: Store API keys and passwords securely
- **Review regularly**: Periodically review system settings for accuracy

### Security Monitoring

- **Review active sessions**: Check for unauthorized sessions regularly
- **Monitor login history**: Look for suspicious login attempts
- **Report issues**: Contact system administrator if you notice unusual activity
- **Use secure networks**: Avoid logging in from public Wi-Fi without VPN

## Common Issues

### Cannot Update Profile

**Symptom**: Changes to profile information don't save

**Possible Causes**:
- Network connectivity issues
- Validation errors (invalid email format, etc.)
- Duplicate email address
- Insufficient permissions

**Solutions**:
1. Check for error messages on the form
2. Verify email format is correct
3. Ensure email is not already in use
4. Check your internet connection
5. Try refreshing the page and submitting again
6. Contact system administrator if issue persists

### Password Change Failed

**Symptom**: Cannot change password or receive error message

**Possible Causes**:
- Current password is incorrect
- New password doesn't meet requirements
- Passwords don't match
- Account locked due to failed attempts

**Solutions**:
1. Verify you entered your current password correctly
2. Check that new password meets all requirements
3. Ensure new password and confirm password match
4. Wait 15 minutes if account is locked
5. Use "Forgot Password" if you can't remember current password
6. Contact system administrator if issue persists

### Catsy Connection Test Failed

**Symptom**: "Test Connection" fails for Catsy integration

**Possible Causes**:
- Invalid API credentials
- Incorrect API URL
- Network connectivity issues
- Catsy API is down
- Firewall blocking connection

**Solutions**:
1. Verify API URL is correct
2. Check API key and secret are accurate
3. Test your internet connection
4. Check Catsy API status
5. Contact Catsy support to verify credentials
6. Contact system administrator to check firewall settings

### Settings Not Saving

**Symptom**: Changes to settings don't persist after saving

**Possible Causes**:
- Browser cache issues
- Session expired
- Validation errors
- Database connection issues

**Solutions**:
1. Check for error messages
2. Refresh the page and try again
3. Clear browser cache and cookies
4. Sign out and sign back in
5. Try a different browser
6. Contact system administrator if issue persists

### Email Notifications Not Sending

**Symptom**: Users not receiving email notifications

**Possible Causes**:
- SMTP settings incorrect
- Email server authentication failed
- Emails going to spam folder
- Email notifications disabled

**Solutions**:
1. Verify SMTP server settings are correct
2. Test email connection using "Test Email" button
3. Check spam/junk folders
4. Verify email notifications are enabled
5. Check email server logs for errors
6. Contact system administrator or email provider

## Related Topics

### Core Management Features
- **[User Management](./user-management.md)** - Managing other users
- **[Category Management](./category-management.md)** - Syncing categories from Catsy (requires API config)
- **[Product Management](./product-management.md)** - Syncing products to Catsy (requires API config)
- **[Notifications](./notifications.md)** - Managing notification preferences

### Getting Started
- **[Getting Started](./getting-started.md)** - Admin role overview and first steps
- **[Dashboard](./dashboard.md)** - Admin dashboard overview
- **[Batch Management](./batch-management.md)** - Reviewing and approving batches
- **[Organization Management](./organization-management.md)** - Manage vendor organizations

### Common Documentation
- **[Authentication](../common/authentication.md)** - Password requirements and security
- **[Troubleshooting](../common/troubleshooting.md)** - Solutions for settings and configuration issues

---

**Back to**: [Admin Documentation](./README.md) | [Home](../README.md)
