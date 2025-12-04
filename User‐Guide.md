# User Guide

This guide explains how to use AvitoMiniApp for managing classified advertisements.

## Table of Contents

1. [Getting Started](#getting-started)
2. [Browsing Ads](#browsing-ads)
3. [Managing Your Ads](#managing-your-ads)
4. [Completing Ads](#completing-ads)
5. [Admin Features](#admin-features)

## Getting Started

### Logging In

1. Launch the application
2. Enter your username and password
3. Click the "Login" button

**Default Accounts:**
- Admin: `admin` / `admin`
- User: `user1` / `pass123`

## Browsing Ads

### Viewing All Ads

The "All Ads" tab displays all active advertisements in the system.

**Features:**
- **Grid View**: Ads are displayed in a card-based grid layout
- **Ad Card Information**:
  - Ad title
  - Price (in rubles)
  - Category
  - City location
  - Placeholder image

### Searching for Ads

1. Click on the search box at the top
2. Type keywords to search in ad titles and descriptions
3. Results update as you type
4. Click "Search" button to apply search

### Filtering by Category

1. Use the category dropdown next to the search box
2. Select a category to filter ads
3. Only ads in the selected category will display

## Managing Your Ads

Navigate to the "My Ads" or "Ad Management" tab to manage your advertisements.

### Creating a New Ad

1. Click the **"+ Create Ad"** button
2. Fill in the ad details:
   - **Title**: Enter a descriptive title (required)
   - **Description**: Provide detailed description (required)
   - **Price**: Set the asking price in rubles (required)
   - **Category**: Select the appropriate category
   - **City**: Enter your city location
3. Click **"Save"** to publish the ad

**Tips for Creating Ads:**
- Use clear, descriptive titles
- Provide detailed descriptions
- Set realistic prices
- Choose the correct category for better visibility

### Editing an Ad

1. In "My Ads" view, find the ad you want to edit
2. Click the **"Edit"** button (orange)
3. Modify the ad details
4. Click **"Save"** to update

**Note:** You can only edit your own ads (or all ads if you're an admin).

### Deleting an Ad

1. In "My Ads" view, find the ad to delete
2. Click the **"Delete"** button (red)
3. Confirm the deletion
4. The ad will be permanently removed

**Warning:** Deletion is permanent and cannot be undone.

## Completing Ads

When you successfully sell an item, mark the ad as completed to track your profits.

### Marking an Ad as Completed

1. In "My Ads" view, find the sold ad
2. Click the **"Complete"** button (green)
3. A dialog will appear:
   - **Original Price**: Pre-filled with the asking price
   - **Final Price**: Enter the actual selling price
   - **Profit**: Automatically calculated
4. Click **"Complete"** to finalize

### Viewing Completed Ads

Navigate to the **"Completed"** tab to see your sales history.

**Statistics Displayed:**
- **Completed Deals**: Total number of completed sales
- **Total Profit**: Sum of all profits

**Each Completed Ad Shows:**
- Ad title
- Asking Price: Original price you listed
- Sold For: Actual selling price
- Profit: Difference (can be negative if sold below asking price)
- Completion date

**Profit Calculation:**
```
Profit = Final Price - Original Price
```

**Example:**
- Asking Price: 85,000 ₽
- Sold For: 80,000 ₽
- Profit: -5,000 ₽ (loss)

## Admin Features

Users with admin privileges have additional capabilities.

### Admin Differences

1. **Navigation Button**: "My Ads" is renamed to **"Ad Management"**
2. **View All Ads**: See ALL ads in the system, not just owned ads
3. **Full Control**: Edit and delete any user's ads
4. **Complete Any Ad**: Mark any ad as completed

### Admin Responsibilities

- Monitor all advertisements
- Remove inappropriate content
- Assist users with ad management
- Track overall platform statistics

## Interface Overview

### Top Navigation Bar

- **Logo**: "Avito Mini" branding
- **All Ads**: Browse all advertisements
- **My Ads / Ad Management**: Manage your ads (or all ads if admin)
- **Completed**: View sales history and statistics
- **Username**: Displays current logged-in user
- **Logout**: Exit the application

### Search and Filter Bar

Located in the "All Ads" tab:
- **Search Box**: Text search across titles and descriptions
- **Category Dropdown**: Filter by category
- **Search Button**: Apply search filters

### Ad Cards (All Ads View)

Each card displays:
- Image placeholder (photo upload coming in future update)
- Ad title
- Price with currency symbol (₽)
- Category tag with icon
- City location with icon

### My Ads List View

Each ad row shows:
- Title, price, description
- Category and city
- Action buttons:
  - **Complete** (green): Mark as sold
  - **Edit** (orange): Modify ad details
  - **Delete** (red): Remove ad

## Tips and Best Practices

### For Sellers

1. **Write Clear Titles**: Include key details like brand, model, condition
2. **Detailed Descriptions**: Answer common questions upfront
3. **Competitive Pricing**: Research similar ads for pricing guidance
4. **Correct Category**: Helps buyers find your ad
5. **Accurate Location**: Specify your city for local buyers

### For Admins

1. **Regular Monitoring**: Check new ads frequently
2. **Quick Response**: Address reported issues promptly
3. **Fair Moderation**: Apply rules consistently
4. **Data Analysis**: Use statistics to improve the platform

## Keyboard Shortcuts

Currently supported:
- **Enter** in search box: Trigger search (planned feature)
- **Tab**: Navigate between form fields

## Troubleshooting

### Can't See My Ads

- Ensure you're logged in
- Check you're on the "My Ads" tab
- Verify ads were created successfully

### Search Not Working

- Try different keywords
- Check spelling
- Clear category filter
- Click the "Search" button

### Can't Delete Ad

- Ensure you own the ad (or are an admin)
- Check for database connection issues
- Try logging out and back in

## Future Features

Planned enhancements (see [Issues](https://github.com/socdxd/AvitoMiniApp/issues)):
- Photo upload and gallery
- User registration
- Advanced search filters
- Sorting options
- Pagination for large result sets
- User ratings and reviews
- Messaging system

## Getting Help

- **Issues**: [GitHub Issues](https://github.com/socdxd/AvitoMiniApp/issues)
- **Documentation**: [Project Wiki](https://github.com/socdxd/AvitoMiniApp/wiki)
- **Source Code**: [GitHub Repository](https://github.com/socdxd/AvitoMiniApp)
