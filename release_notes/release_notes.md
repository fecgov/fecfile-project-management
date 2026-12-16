## FECfile+ Release Notes

# December 16, 2026 (Sprint 100)

## Bug fixes:

- Updating an “In progress” Form 3X from a report type of Termination to another report type will no longer result in the report still showing as Termination.
- When adding a Form 3X partnership attribution memo, the contact lookup for individual no longer displays organization name field.
- When adding or updating Form 3X receipt transactions with system-generated memos (such as earmark or PAC earmark), purpose of receipt no longer displays a validation message for character limitation because the field is system-generated and read-only.
- Deletion of a transaction on Form 3X now always triggers a recalculation of totals on the summary and detailed summary pages.

## Design (UX/UI) enhancements:

- Minor UX/UI updates are included in this release.

## System performance and security:

- Several performance and security enhancements are included in this release.
  
_For a more detailed look at what has changed, refer to the technical release notes for our code repositories: [fecfile-web-app](https://github.com/fecgov/fecfile-web-app/releases), [fecfile-web-api](https://github.com/fecgov/fecfile-web-api/releases), [fecfile-api-proxy](https://github.com/fecgov/fecfile-api-proxy/releases), [fecfile-validate](https://github.com/fecgov/fecfile-validate/releases)._

# December 7, 2026 (Sprint 99)

## Bug fixes:

- When entering or editing an in-kind receipt transaction on Schedule A for a Form 3X report, the purpose of disbursement for the in-kind out transaction on Schedule B is now read-only.

## System performance and security:

- Several performance and security enhancements are included in this release.
  
_For a more detailed look at what has changed, refer to the technical release notes for our code repositories: [fecfile-web-app](https://github.com/fecgov/fecfile-web-app/releases), [fecfile-web-api](https://github.com/fecgov/fecfile-web-api/releases), [fecfile-api-proxy](https://github.com/fecgov/fecfile-api-proxy/releases), [fecfile-validate](https://github.com/fecgov/fecfile-validate/releases)._

# November 19, 2026 (Sprint 98)

## Feature updates:

- Submitted Form 1M reports can be viewed as read-only.
- Submitted Form 99 reports can be viewed as read-only.
- An in-line validation error is now displayed when entering invalid characters into report level or transaction level memo text fields for Form 3X reports.
- When selecting a candidate or committee contact from the registered FEC list in a Form 1M report, the Add Contact pop-up opens for updating and saving the contact.

## Design (UX/UI) enhancements:

- Minor UX/UI updates are included in this release.

## Bug fixes:

- Form 3X reports where a user has selected Unaggregate or Aggregate for independent expenditure (IE) transactions now display the correct aggregate value on the transaction detail page.
- When creating or editing a candidate contact from a single district state, the candidate district now defaults correctly when selecting or editing the candidate office. 

## System performance and security:

- Several performance and security enhancements are included in this release.
  
_For a more detailed look at what has changed, refer to the technical release notes for our code repositories: [fecfile-web-app](https://github.com/fecgov/fecfile-web-app/releases), [fecfile-web-api](https://github.com/fecgov/fecfile-web-api/releases), [fecfile-api-proxy](https://github.com/fecgov/fecfile-api-proxy/releases), [fecfile-validate](https://github.com/fecgov/fecfile-validate/releases)._

# November 5, 2026 (Sprint 97)

## Design (UX/UI) enhancements:

- Minor UX/UI updates are included in this release.

## Bug fixes:

- When adding a disbursement on a Form 3X that includes the lookup/entry of a candidate and selecting “Save and Add Another”, the next transaction can now be saved successfully.
- When adding a contact in Contacts Management and selecting “Save & Add More”, a different contact type can now be selected prior to saving the next contact.
- Form 3X transactions requiring employer and occupation entry due to an aggregated amount >$200 now validate these fields correctly prior to saving.
- A manually unaggregated Independent Expenditure now correctly displays the Unaggregated label on the Manage Transactions page.
- For Form 3X, the Update Cash on Hand page (Line 6A override) now correctly displays the current Cash on Hand value and not the previous value. 

## System performance and security:

- Several performance and security enhancements are included in this release.
  
_For a more detailed look at what has changed, refer to the technical release notes for our code repositories: [fecfile-web-app](https://github.com/fecgov/fecfile-web-app/releases), [fecfile-web-api](https://github.com/fecgov/fecfile-web-api/releases), [fecfile-api-proxy](https://github.com/fecgov/fecfile-api-proxy/releases), [fecfile-validate](https://github.com/fecgov/fecfile-validate/releases)._

# October 23, 2026 (Sprint 96)

## Feature updates:

- When creating a contact on the “Manage contacts” page, a duplicate contact pop-up list will be returned if an existing contact matches by name (for individuals and organizations), by Committee ID (for committees) or by Candidate ID (for candidates).

## Design (UX/UI) enhancements:

- Minor UX/UI updates are included in this release.

## Bug fixes:

- When creating Form 3X report types: 12G, 12P, 12R, 12S, 12C, 30G, 30R and 30S, the election date and state/territory fields are now required.
- The report drop-down for adding an independent expenditure from a Form 3X to a Form 24 report now displays only “in-progress” reports.
- The “Your downloads” tray now has an “X” button to close the tray after downloading a file.
- The date picker calendar for loans and multi-step transactions in Form 3X reports is no longer truncated.
- After selecting Save when creating a new contact in Manage Contacts, the button is now disabled to prevent double-clicking.
- Form 3X entity aggregate totals are now calculated correctly for unaggregated transactions.

## System performance and security:

- Several performance and security enhancements are included in this release.
  
_For a more detailed look at what has changed, refer to the technical release notes for our code repositories: [fecfile-web-app](https://github.com/fecgov/fecfile-web-app/releases), [fecfile-web-api](https://github.com/fecgov/fecfile-web-api/releases), [fecfile-api-proxy](https://github.com/fecgov/fecfile-api-proxy/releases), [fecfile-validate](https://github.com/fecgov/fecfile-validate/releases)._

# October 7, 2026 (Sprint 95)

## Feature updates:

- When creating a new contact within a transaction, the duplicate contact pop-up list now includes additional information for individuals (to include middle name, prefix, suffix), candidates (to include middle name, prefix, suffix, candidate ID) and committees (to include committee ID).

## Design (UX/UI) enhancements:

- Minor UX/UI updates are included in this release.

## Bug fixes:

- When selecting a "registered committee" contact from Committee Lookup, the contact name is now returned rather than HTML code.
- When scrolling down on a page that displays a Contact Lookup search, the dropdown list no longer scrolls over the top navigation.

## System performance and security:

- Several performance and security enhancements are included in this release.
  
_For a more detailed look at what has changed, refer to the technical release notes for our code repositories: [fecfile-web-app](https://github.com/fecgov/fecfile-web-app/releases), [fecfile-web-api](https://github.com/fecgov/fecfile-web-api/releases), [fecfile-api-proxy](https://github.com/fecgov/fecfile-api-proxy/releases), [fecfile-validate](https://github.com/fecgov/fecfile-validate/releases)._

# September 25, 2026 (Sprint 94)

## Design (UX/UI) enhancements:

- Minor UX/UI updates are included in this release.

## Bug fixes:

- When amending and unamending a previously amended report, the report version number is now automatically refreshed on the Manage Reports page.
- On the FECfile+ login page, tabbing to the footer section or pressing any key while hovering on the login button no longer launches Login.gov.
- The “Add a second committee administrator” pop-up can no longer be closed without entering an email for the second committee administrator.
- When selecting a "registered candidate" contact from candidate lookup, there is no longer a brief view of HTML.
- Users can now successfully save a Schedule B transaction that has been cloned using the Action>Clone option or the Save and clone button.
- After clicking "Save" on a transaction or tiered transaction, the "Save" button is now disabled to prevent double-clicking and creating multiple transactions.
- When a user switches committees, if FECfile+ is open in another browser tab, they will now be notified of the committee change in that tab.

## System performance and security:

- Several performance and security enhancements are included in this release.
  
_For a more detailed look at what has changed, refer to the technical release notes for our code repositories: [fecfile-web-app](https://github.com/fecgov/fecfile-web-app/releases), [fecfile-web-api](https://github.com/fecgov/fecfile-web-api/releases), [fecfile-api-proxy](https://github.com/fecgov/fecfile-api-proxy/releases), [fecfile-validate](https://github.com/fecgov/fecfile-validate/releases)._

# September 10, 2026 (Sprint 93)

## Design (UX/UI) enhancements:

- Minor UX/UI updates are included in this release.

## Bug fixes:

- Reattribution transaction page now correctly pre-selects the Memo Item field and no longer displays it as "Optional.
- When searching via lookup for a senate or presidential candidate that is not already an existing contact, the selection of the contact will now correctly open the contact pop-up and populate the page with selected contact data.

## System performance and security:

- Several performance and security enhancements are included in this release.
  
_For a more detailed look at what has changed, refer to the technical release notes for our code repositories: [fecfile-web-app](https://github.com/fecgov/fecfile-web-app/releases), [fecfile-web-api](https://github.com/fecgov/fecfile-web-api/releases), [fecfile-api-proxy](https://github.com/fecgov/fecfile-api-proxy/releases), [fecfile-validate](https://github.com/fecgov/fecfile-validate/releases)._

# August 27, 2026 (Sprint 92)

## Feature updates:

- Submitted Form 1M reports can now be amended for editing and re-submitting.
- For reports 30G, 30S and 30R, the election code displays when generating the *.fec file.
- When accessing a non-production environment, a banner displays at the top of the page to identify the environment name.
- The “Save and add another” option for repayments, reattributions and redesignations has been removed.

## Design (UX/UI) enhancements:

- Minor UX/UI updates are included in this release.

## Bug fixes:

-  Date field validations have been updated to trigger after data entry has been completed for the date field.  Validations include checking required entry and date format.

## System performance and security:

- Several performance and security enhancements are included in this release.
  
_For a more detailed look at what has changed, refer to the technical release notes for our code repositories: [fecfile-web-app](https://github.com/fecgov/fecfile-web-app/releases), [fecfile-web-api](https://github.com/fecgov/fecfile-web-api/releases), [fecfile-api-proxy](https://github.com/fecgov/fecfile-api-proxy/releases), [fecfile-validate](https://github.com/fecgov/fecfile-validate/releases)._

# August 10, 2026 (Sprint 91)

## Feature updates:

- When creating a contact within a transaction, a warning will be returned if an existing contact matches by name (for individuals and organizations), by Committee ID (for committees) or by Candidate ID (for candidates).
- For a Form 99, text is now only required for the Miscellaneous Electronic Submission (MST) document type.
- Existing transactions can be cloned for certain receipt (Schedule A) and disbursement (Schedule B) transactions, either from the transaction table or within the transaction itself.

## Design (UX/UI) enhancements:

- Minor UX/UI updates are included in this release.

## Bug fixes:

- Deleting a reattributed receipt transaction no longer deletes the original transaction.
- Reattributing or redesignating a transaction from a previous report to a future report can now be saved.
- The "Reattribute" option in the transaction action menu has been restored in submitted reports for relevant transactions.
- Updating a "Reattribution/Redesignation To" transaction no longer disassociates it from the original transaction.
- When filling out the feedback box, text can now be removed from optional fields prior to submitting. 

## System performance and security:

- Several performance and security enhancements are included in this release.
  
_For a more detailed look at what has changed, refer to the technical release notes for our code repositories: [fecfile-web-app](https://github.com/fecgov/fecfile-web-app/releases), [fecfile-web-api](https://github.com/fecgov/fecfile-web-api/releases), [fecfile-api-proxy](https://github.com/fecgov/fecfile-api-proxy/releases), [fecfile-validate](https://github.com/fecgov/fecfile-validate/releases)._

# July 23, 2026 (Sprint 90)

## Feature updates:

- When creating a new contact within a transaction, the contact can be saved without saving the transaction.

## Design (UX/UI) enhancements:

- Minor UX/UI updates for 508 remediation are included in this release.

## Bug fixes:

- When generating a .fec file for Form 3X report types 12P, 12G, 12R, 12S and 12C, the election code will be included.

## System performance and security:

- Several performance and security enhancements are included in this release.
  
_For a more detailed look at what has changed, refer to the technical release notes for our code repositories: [fecfile-web-app](https://github.com/fecgov/fecfile-web-app/releases), [fecfile-web-api](https://github.com/fecgov/fecfile-web-api/releases), [fecfile-api-proxy](https://github.com/fecgov/fecfile-api-proxy/releases), [fecfile-validate](https://github.com/fecgov/fecfile-validate/releases)._

# July 9, 2026 (Sprint 89)

## Feature updates:

- Updated system-generated purpose text and logic for Credit Card, Staff Reimbursement and Payment to Payroll Disbursement transactions on Schedules B & E, as well as Partnership Receipt transactions on Schedule A to be based on the existence of linked memo transactions and whether those transactions are itemized.
- Updated Form 24 independent expenditure entry to prevent linking to a submitted Form 3X report.
- Updated Form 24 to provide ability to edit report type (24-hour or 48-hour).

## Design (UX/UI) enhancements:

- Minor UX/UI updates are included in this release.

## Bug fixes:

- In a Form 99, Filing Frequency Change Notice, the Quarterly / Monthly toggle now clears if the document type is changed to Form 3L Filing Frequency Change Notice (and vice versa).
- When viewing a submitted report, the Report Status option in the left navigation bar now reloads the status page.

## System performance and security:

- Several performance and security enhancements are included in this release.
  
_For a more detailed look at what has changed, refer to the technical release notes for our code repositories: [fecfile-web-app](https://github.com/fecgov/fecfile-web-app/releases), [fecfile-web-api](https://github.com/fecgov/fecfile-web-api/releases), [fecfile-api-proxy](https://github.com/fecgov/fecfile-api-proxy/releases), [fecfile-validate](https://github.com/fecgov/fecfile-validate/releases)._

# June 25, 2026 (Sprint 88)

## Feature updates:

- N/A

## Design (UX/UI) enhancements:

- Form 3X Schedule A transaction name and page header "Refund of Receipts from Unregistered Organization"  updated to "Refund of Receipt from Unregistered Organization".
- Additional minor UX/UI updates are also included in this release.

## Bug fixes:

- Form 99 can now be saved after initially selecting Filing Frequency Change Notice then changing to different document type.
- Duplicate ID validation errors now trigger instantly when selecting a committee or candidate ID from the lookup, fixing a bug where the error was delayed until trying to save.

## System performance and security:

- Several performance and security enhancements are included in this release.
  
_For a more detailed look at what has changed, refer to the technical release notes for our code repositories: [fecfile-web-app](https://github.com/fecgov/fecfile-web-app/releases), [fecfile-web-api](https://github.com/fecgov/fecfile-web-api/releases), [fecfile-api-proxy](https://github.com/fecgov/fecfile-api-proxy/releases), [fecfile-validate](https://github.com/fecgov/fecfile-validate/releases)._

# June 11, 2026 (Sprint 87)

## Feature updates:

- Form 99 Document Type options were updated for Miscellaneous Electronic Submission to the FEC and C-1/Loan Agreement. Form 99 Document Type now includes two additional options of Loan Forgiveness and Debt Settlement Plan. This conforms to the FEC's updated electronic filing specifications.
- Schedule C loan transactions with an interest rate (%) will be divided by 100 when generating the .fec file. This conforms to the FEC's electronic filing specifications.
- When creating or editing a Form 3X Year-End (YE) report in an election year, the coverage start date now defaults to blank. A user is required to manually enter in the date.

## Design (UX/UI) enhancements:

- Form 24 updated to require unique report name entry after the report type (24-Hour or 48-Hour).
- Form 3X Schedule A transaction name "Refund of Unregistered Receipt from Person" updated to "Refund of Receipt from Unregistered Organization".
- Additional minor UX/UI updates are also included in this release.

## Bug fixes:

- Unamend is no longer allowed for submitted reports.

## System performance and security:

- Several performance and security enhancements are included in this release.
  
_For a more detailed look at what has changed, refer to the technical release notes for our code repositories: [fecfile-web-app](https://github.com/fecgov/fecfile-web-app/releases), [fecfile-web-api](https://github.com/fecgov/fecfile-web-api/releases), [fecfile-api-proxy](https://github.com/fecgov/fecfile-api-proxy/releases), [fecfile-validate](https://github.com/fecgov/fecfile-validate/releases)._

# May 28, 2026 (Sprint 86)

## Feature updates:

- Updated Form 99 document type labels to “Miscellaneous Electronic Submission to the FEC” and “C-1/Loan Agreement” in the drop-down selection list.
- Added functionality to create a Form 99 document type for “Loan Forgiveness” or “Debt Settlement Plan".
- Added the “Edit Name” option to the Actions menu in the “Manage users” page to allow users to edit their own profile name.

## Design (UX/UI) enhancements:

- Form 3X Schedule A transaction names and page headers updated from "Receipt from Unregistered Entity"and "Receipt from Unregistered Entity - Returned/Bounced Receipt" to "Receipt from Unregistered Organization" and "Receipt from Unregistered Organization - Returned/Bounced Receipt".
- Additional minor UX/UI updates are also included in this release.

## Bug fixes:

- Resolved page display issue when selecting the "An official website of the United States government Here's how you know" link.
- Committee ID search box now transforms manually entered characters to uppercase.
- Resolved issue that allowed for multiple clicking of the "Save and Add Another” button which resulted in multiple pop-up messages. 
- Resolved issue where some icons were not appearing when using Firefox browser (ex. date picker forward/backward arrows).
- Removed aggregate display and calculation on Conduit Earmarks and PAC Conduit Earmarks transaction pages and in the .fec file.
- Reports can now be amended multiple times, not just for the first amendment.

## System performance and security:

- Several performance and security enhancements are included in this release.
  
_For a more detailed look at what has changed, refer to the technical release notes for our code repositories: [fecfile-web-app](https://github.com/fecgov/fecfile-web-app/releases), [fecfile-web-api](https://github.com/fecgov/fecfile-web-api/releases), [fecfile-api-proxy](https://github.com/fecgov/fecfile-api-proxy/releases), [fecfile-validate](https://github.com/fecgov/fecfile-validate/releases)._

# May 14, 2026 (Sprint 85)

## Feature updates:

- Updated default itemization logic for Joint Fundraising Transfer memos to no longer itemize regardless of amount. Joint Fundraising Transfer memos will now be itemized based on the contributor's reported aggregate total.

## Design (UX/UI) enhancements:

- Reports Details page now displays filing frequency above election year and non-election year options when creating or editing a report.
- Left navigation pane updated to float while scrolling on right. 
- System provides a warning message when the API is unavailable on the login screen or while a user is logged in. 
- Additional minor UX/UI updates.

## Bug fixes:

- Resolved issue preventing users from submitting feedback through the Feedback Tab. 
- Validation message for Date Received field now displays at the appropriate time.
- Calendar datepicker no longer opens after clicking the Close button on a modal for dates outside report coverage dates.
- "Add a second committee administrator" modal no longer persists after clicking browser back button. 
- "Terms of service and user agreement" page numbering has been removed.

## System performance and security:

- Several performance and security enhancements are included in this release.
  
_For a more detailed look at what has changed, refer to the technical release notes for our code repositories: [fecfile-web-app](https://github.com/fecgov/fecfile-web-app/releases), [fecfile-web-api](https://github.com/fecgov/fecfile-web-api/releases), [fecfile-api-proxy](https://github.com/fecgov/fecfile-api-proxy/releases), [fecfile-validate](https://github.com/fecgov/fecfile-validate/releases)._

# April 30, 2026 (Sprint 84)

## Feature updates:

- Allow users to change contact type when creating a new contact in a transaction.
- Display the report version, Original or Amendment #, within a report.
- Earmark Receipt and Memo should only be itemized when entity (contact) aggregate is > $200 per calendar year. 
- For Reattribution and Redesignation, display a message that there are no in-progress reports available to choose when applicable.

## Design (UX/UI) enhancements:

- Improved calendar date selection through enhanced date picker navigation using forward and back buttons for month and year.
- Additional minor UI updates. 

## Bug fixes:

- Save & Add Another option now available for selection on the 2nd transaction created.
- Form 24: Validation error now updating as expected for Linked Report field. 
- Report name on F99 and F1M now links to form edit page instead of transaction page. 

## System performance and security:

- Several performance and security enhancements are included in this release.
  
_For a more detailed look at what has changed, refer to the technical release notes for our code repositories: [fecfile-web-app](https://github.com/fecgov/fecfile-web-app/releases), [fecfile-web-api](https://github.com/fecgov/fecfile-web-api/releases), [fecfile-api-proxy](https://github.com/fecgov/fecfile-api-proxy/releases), [fecfile-validate](https://github.com/fecgov/fecfile-validate/releases)._

----
