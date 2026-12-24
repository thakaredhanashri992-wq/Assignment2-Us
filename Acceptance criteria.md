Acceptance Criteria

US-01: Donor Registration
Given the donor is on the registration page.
When valid details are entered.
Then the system should create a new donor account.

US-02: Donor Login
Given the donor has a registered account.
When correct login details are entered.
Then the donor should be logged in successfully.

US-03: View NGO Campaigns
Given the donor is logged in.
When the donor opens the campaigns page.
Then available active NGO campaigns should be displayed.

US-04: Donate to a Campaign
Given the donor is logged in and a campaign is active.
When the donor enters a valid donation amount and submits it.
Then the donation should be recorded successfully.

US-05: View Donation History
Given the donor has made donations.
When the donor opens the donation history page.
Then previous donation details should be displayed.

US-06: Manage Campaigns
Given the NGO administrator is logged in.
When valid campaign details are submitted.
Then the campaign should be created successfully.

US-07: Manage NGO Accounts
Given the system administrator is logged in.
When the administrator verifies an NGO account.
Then the NGO account status should be updated.

US-08: Track Donations
Given the NGO administrator is logged in.
When the donation details page is opened.
Then campaign-wise donation details should be displayed.

US-09: View Donation Reports
Given the management is logged in.
When the donation reports page is opened.
Then total donations and campaign reports should be displayed.
