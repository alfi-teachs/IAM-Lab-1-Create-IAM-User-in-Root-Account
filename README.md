# IAM-Lab-1-Create-IAM-User-in-Root-Account
https://www.youtube.com/watch?v=tbOhvijHt2E&t=27s

how to create user in AWS CLOUD

Create IAM User with Console Access (Auto Password)

Log in to your AWS account
Open: https://console.aws.amazon.com/

Go to IAM (Identity and Access Management)
Search “IAM” in the top search bar and open it.

In left panel → click Users

Click Create user

# Step 1: User Details

Enter User name (example: test-user)

Select:
✅ Provide user access to the AWS Management Console

Choose:
✅ Auto-generated password

Tick:
✅ User must create a new password at next sign-in


# Step 2: Review & Create

Check all details

Click Create user

# Step 3: Download Credentials

After user is created:

Click:
✅ Download .csv file

This file contains:

Username

Console login URL

Temporary password

⚠️ Important: This is the only time you can download it.

Login with New User (Incognito Window)

Now test the login:

Open Incognito / Private window

Paste the Console sign-in URL from CSV

Enter:

Username

Password (from CSV)

Force Password Change (First Login)

AWS will automatically ask:

Enter Current password (from CSV)

Enter New password

Confirm new password

👉 Click Change password

# Final Result

Now:

User is successfully created

Password is reset

User can log in normally.
