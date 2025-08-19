# Better Blog Comments Shopify Theme

A custom Shopify theme for Better Blog Comments marketing website, built on Dawn v15.2.0 with Tailwind CSS integration.

## About Better Blog Comments

Better Blog Comments is a revolutionary commenting solution that transforms blog engagement through:

- **Smart Moderation**: AI-powered comment filtering that eliminates spam while preserving authentic conversations
- **Easy Integration**: Seamless setup with any blog platform - no coding required
- **Real-time Analytics**: Detailed insights into engagement metrics and comment sentiment
- **Enhanced User Experience**: Clean, modern interface that encourages meaningful discussions

## Features

This theme includes all the benefits of the Dawn + Tailwind CSS starter:

### [Tailwind CSS](https://tailwindcss.com/)
- Configured to use `prefix: twcss-` to avoid conflicts with Dawn's existing styles
- Option to switch stylesheet order in `theme.liquid` for Tailwind precedence

### [Prettier Config](https://www.npmjs.com/package/@trelliscommerce/prettier-config)
- Automatic JS & CSS formatting on git commits
- Husky pre-commit hooks for code quality

### Theme Customizations
- Customized homepage content for Better Blog Comments branding
- Updated theme metadata and configuration
- Marketing-focused content sections
- Call-to-action buttons for lead generation

## Setup Instructions

1. **Clone this repository**:
   ```bash
   git clone [your-repo-url]
   cd better-blog-comments-theme
   npm install
   ```

2. **Connect to Shopify**:
   - In your Shopify admin, go to Online Store > Themes
   - Click "Add theme" and connect to your GitHub repository

3. **Development**:
   ```bash
   # Build Tailwind CSS (run in separate terminal)
   npx tailwindcss -i ./assets/app-tailwind.css -o ./assets/app.css --watch
   
   # Launch development server
   shopify theme dev --store=yourstore.myshopify.com
   ```

## Customizations Made

- Updated theme name and branding to "Better Blog Comments"
- Customized homepage hero section with relevant messaging
- Modified featured sections to highlight key features
- Updated call-to-action buttons and links
- Tailored content for SaaS marketing focus

## Technical Details

- **Base Theme**: Shopify Dawn v15.2.0
- **CSS Framework**: Tailwind CSS v3.4.1
- **Code Formatting**: Prettier with Husky pre-commit hooks
- **Package Manager**: npm
- **Node Dependencies**: See package.json

## Support

For theme-related questions, please refer to the original Dawn documentation or contact the development team.

For Better Blog Comments product inquiries, visit our main website.