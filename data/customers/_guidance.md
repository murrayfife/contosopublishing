## Customer data entry into D365

Step-by-step procedure for entering customer contact information, additional addresses, and contact persons into D365.

**Data source:** Customer MD files in `/data/customers/records/{group}/{account}.md`

### Prerequisites

#### Contact person titles

Before adding contact persons with job titles, the title values must exist in the **Contact person titles** table. This is a shared lookup table — titles only need to be created once.

**Form:** `smmJobTitles` (Display) — **Contact person titles** page

1. Open the form in the correct company.
2. The grid shows `PersonTitle_Title` (Title) and `Group_TitleId` (Person title alias).
3. Click **New** (`SystemDefinedNewButton`) to add a row.
4. Set `PersonTitle_Title` to the desired title (e.g. "Sales Manager"). The alias auto-fills to match.
5. Save the form.

**Titles to create:** Review all customer and vendor MD files for unique Title values in their Contacts sections before starting data entry. Create all needed titles upfront to avoid interruptions.

All titles used across customer and vendor contact records:

| Title |
| ----- |
| Account Manager |
| Accounts Payable Manager |
| Accounts Receivable Manager |
| Business Development Manager |
| CFO |
| Chief Operating Officer |
| Customer Service Manager |
| Director of Purchasing |
| Director of Sales |
| Finance Director |
| General Manager |
| Office Manager |
| Operations Manager |
| Procurement Manager |
| Purchasing Director |
| Regional Manager |
| Sales Manager |
| Store Manager |
| Supply Chain Manager |
| VP of Operations |
| VP of Sales |
| Warehouse Manager |

---

### Contact information

Contact information (emails, phones, fax) is added inline via the **Contact information** grid on the customer detail form.

**Form:** `CustTable` (detail view), section **Contact information** (`TabCommunication`)

**Retrieval/entry steps:**

1. Open **All customers** (`CustTableListPage`, Display) in the correct company.
2. Filter `Grid` on `CustTable_AccountNum` to the target account.
3. Click `CustTable_AccountNum` to open the detail form.
4. Scroll to the **Contact information** section.

**Adding a contact info entry:**

1. Click **New** (`NewContactInfo`) — creates an inline row in `ContactInfoGrid` with Type defaulting to Phone.
2. Set `ContactInfo_Type` (combobox) to the appropriate type:

| Value | Type          |
| ----- | ------------- |
| 1     | Phone         |
| 2     | Email address |
| 3     | URL           |
| 4     | Telex         |
| 5     | Fax           |
| 6     | Facebook      |
| 7     | Twitter       |
| 8     | LinkedIn      |

3. Set `ContactInfo_Description` to a label (e.g. "General inquiries", "Orders", "Fax").
4. Set `ContactInfo_Locator` to the actual value (email address, phone number, URL, etc.).
5. Optionally set `ContactInfo_IsPrimary` to `1` for the primary entry of each type.
6. Repeat for each contact info entry in the MD file.

**MD file mapping:**

| MD Property     | D365 Type Value | Description     |
| --------------- | --------------- | --------------- |
| Email           | 2               | "General inquiries" or "Orders" |
| Phone           | 1               | "Phone"         |
| Phone (Fax)     | 5               | "Fax"           |
| Fax             | 5               | "Fax"           |

> **Note:** The first email added should have `ContactInfo_IsPrimary` set to `1`.

---

### Additional addresses

Additional addresses (e.g. Regional Office, Satellite Office) are added via the address dialog.

**Adding an address:**

1. While on the customer detail form, click **New** (`NewAddress`) — opens the `LogisticsPostalAddress` dialog.
2. Set `Details_Description` to the address label from the MD file (e.g. "Regional Office").
3. Set `LogisticsPostalAddress_ZipCode` **first** — this auto-fills City, State, and County.
4. Set `LogisticsPostalAddress_Street` **after** the ZIP code (ZIP auto-fill clears the Street field).
5. Click **OK** (`OKButton`) to save and return.

> **Critical:** Always set ZIP code before Street. The ZIP auto-fill behavior clears the Street field, so setting Street first will result in a blank street address.

**MD file mapping:** Each `## Address - {Name}` section in the MD file becomes one additional address. The section header after "Address - " becomes the `Details_Description`.

---

### Contact persons

Contact persons are named individuals associated with the customer (e.g. sales contacts, account managers). They are added via the **Add contacts** button.

**Form:** `smmContactPerson` — opened from the customer detail form

**Adding a contact person:**

1. While on the customer detail form, click **Add contacts** (`AddContacts`) — opens the `smmContactPerson` form with a new record.
2. Set `Name_FirstName` to the contact's first name.
3. Set `Name_LastName` to the contact's last name.
4. Set `Position_Title` to the job title (must exist in the Contact person titles table — see Prerequisites).
5. Set `Position_Department` to the department.
6. **Save the form** (`Save`) — the record must be saved before adding contact info.
7. Click **New** (`NewContactInfo`) to add the contact's email:
   - Set `ContactInfo_Type` to `2` (Email address).
   - Set `ContactInfo_Description` to "Email".
   - Set `ContactInfo_Locator` to the email address.
   - Set `ContactInfo_IsPrimary` to `1`.
8. Click **New** (`NewContactInfo`) again to add the contact's phone:
   - Leave `ContactInfo_Type` as `1` (Phone) — the default.
   - Set `ContactInfo_Description` to "Phone".
   - Set `ContactInfo_Locator` to the phone number.
9. Save the form.
10. Close the form to return to the customer detail.

> **Important:** The contact person record must be saved before adding contact information entries. Otherwise, the `ContactInfo_Type` combobox will not be editable and the save will fail with a validation error.

> **Important:** If `Position_Title` is set to a value that doesn't exist in the Titles/occupations lookup, the form will fail validation on save. Either create the title first (see Prerequisites) or leave the field blank and set it later.

**MD file mapping:** Each `### {Name}` subsection under `## Contacts` becomes one contact person.

| MD Property | D365 Field            |
| ----------- | --------------------- |
| (section header) | `Name_FirstName` + `Name_LastName` |
| Title       | `Position_Title`      |
| Department  | `Position_Department` |
| Email       | ContactInfo (Type=2)  |
| Phone       | ContactInfo (Type=1)  |

---

### Complete workflow per customer

For each organization customer MD file:

1. Filter to customer on `CustTableListPage` → click to open detail
2. **Contact info:** `NewContactInfo` × N for each email/phone/fax entry
3. **Addresses:** `NewAddress` × N for each additional address section
4. **Contacts:** `AddContacts` for each named contact person
5. Close the customer detail (no explicit save needed — contact info and addresses auto-save)

### Editing existing contact persons

To update an existing contact person (e.g. to add a missing Job title):

1. Open **All contacts** (`smmContactsListPage`, Display) in the correct company.
2. The form opens with the contact detail view showing the first/selected record.
3. Set the desired fields (e.g. `Position_Title`).
4. Save the form.

Alternatively, from the customer detail form:
1. Click **Contacts** (`GeneralContacts`), then **Add contacts** (`AddContacts`) opens a new record.
2. To view existing contacts instead, click **View contacts** (`mibSmmContactsList`) — but this button may not be accessible from all form states.
