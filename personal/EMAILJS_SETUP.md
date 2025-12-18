# EmailJS Setup Guide

This guide will help you set up EmailJS to enable email sending functionality from your contact form.

## Step 1: Create EmailJS Account

1. Go to [https://www.emailjs.com/](https://www.emailjs.com/)
2. Sign up for a free account (free tier includes 200 emails/month)
3. Verify your email address

## Step 2: Create an Email Service

1. In your EmailJS dashboard, go to **Email Services**
2. Click **Add New Service**
3. Choose your email provider (Gmail, Outlook, etc.)
4. Follow the instructions to connect your email account
5. Note down your **Service ID** (you'll need this later)

## Step 3: Create an Email Template

1. Go to **Email Templates** in your dashboard
2. Click **Create New Template**
3. Use this template structure:

```
Subject: {{subject}}

You have a new message from your website contact form.

From: {{from_name}}
Email: {{from_email}}

Subject: {{subject}}

Message:
{{message}}

---
This email was sent from your personal branding website.
```

4. Save the template and note down your **Template ID**

## Step 4: Get Your Public Key

1. Go to **Account** → **General** in your EmailJS dashboard
2. Find your **Public Key** (also called API Key)
3. Copy it

## Step 5: Update Your Website Code

Open `script.js` and replace these placeholders:

### Replace Line with EmailJS initialization:
```javascript
emailjs.init("YOUR_PUBLIC_KEY"); // EmailJS Public Key
```

### Replace in the form submission handler:
```javascript
const response = await emailjs.send(
    'YOUR_SERVICE_ID',  // EmailJS Service ID
    'YOUR_TEMPLATE_ID', // EmailJS Template ID
    {
        from_name: formData.user_name,
        from_email: formData.user_email,
        subject: formData.subject,
        message: formData.message,
        to_email: 'Johnwesley1055@gmail.com' // email address
    }
);
```

## Example Configuration

After setup, your code should look like this:

```javascript
// Initialize EmailJS
emailjs.init("user_abcdefghijklmnop"); //actual Public Key

// In the form handler:
const response = await emailjs.send(
    'service_xyz123',  //  Service ID
    'template_abc456', // Template ID
    {
        from_name: formData.user_name,
        from_email: formData.user_email,
        subject: formData.subject,
        message: formData.message,
        to_email: 'Johnwesley1055@gmail.com'
    }
);
```

## Testing

1. Fill out the contact form on your website
2. Click "Send Message"
3. Check your email inbox for the test message
4. Check the browser console (F12) for any errors

## Troubleshooting

### Common Issues:

1. **"Invalid Public Key" error**
   - Make sure you copied the entire Public Key
   - Check for extra spaces

2. **"Service not found" error**
   - Verify your Service ID is correct
   - Make sure the service is activated in EmailJS dashboard

3. **"Template not found" error**
   - Verify your Template ID is correct
   - Make sure the template is published

4. **Emails not arriving**
   - Check your spam folder
   - Verify your email service is connected properly
   - Check EmailJS dashboard for sent emails log

## Security Note

⚠️ **Important**: The Public Key is safe to expose in client-side code, but make sure you:
- Set up rate limiting in EmailJS dashboard
- Monitor your email usage
- Consider upgrading if you expect high traffic

## Free Tier Limits

- 200 emails per month
- Perfect for personal branding websites
- Upgrade available if needed

## Need Help?

- EmailJS Documentation: [https://www.emailjs.com/docs/](https://www.emailjs.com/docs/)
- EmailJS Support: Check their dashboard for support options

---

Once configured, your contact form will send emails directly to your inbox! 🎉

