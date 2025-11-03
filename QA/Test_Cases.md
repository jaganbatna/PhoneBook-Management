# 🧾 Test Cases – PhoneBook Management System

| TC ID | Test Scenario | Test Steps | Test Data | Expected Result | Status |
|-------|----------------|-------------|------------|------------------|--------|
| TC_001 | Add a new contact | 1. Open app <br> 2. Enter Name, Phone, and select Category <br> 3. Click Add Contact | Name: "John", Phone: "9876543210", Category: "Family" | Contact should appear in Family and All Contacts tabs | ✅ |
| TC_002 | Prevent duplicate contact | 1. Add "John" again with a different phone <br> 2. Confirm update | Name: "John", Phone: "9123456780" | Existing record updated instead of duplicate creation | ✅ |
| TC_003 | Delete a contact | 1. Click Delete <br> 2. Enter name of contact <br> 3. Confirm deletion | Name: "John" | Contact removed from all categories | ✅ |
| TC_004 | Search for a contact | 1. Enter contact name in Search box <br> 2. Click Search | Name: "Emily" | Displays phone number and category of the contact | ✅ |
| TC_005 | Add empty name/phone | 1. Click Add with missing data | Empty name or phone | Validation message shown | ✅ |
| TC_006 | Update contact number | 1. Click Update <br> 2. Enter existing contact name and new phone | Name: "Emily", Phone: "9090909090" | Phone number updated in all records | ✅ |
| TC_007 | Load contacts from file | 1. Restart app <br> 2. Check contacts loaded from `contacts.txt` | Pre-existing contacts | Contacts appear automatically on launch | ✅ |
| TC_008 | Validate phone input | 1. Type alphabets in phone field | Input: "abc123" | Input restricted to digits only | ✅ |
| TC_009 | Switch between tabs | 1. Open app <br> 2. Click each category tab | N/A | Contact list changes according to category | ✅ |
| TC_010 | Check contact count update | 1. Add/Delete contact <br> 2. Observe count label | N/A | Count label updates dynamically | ✅ |

---

### ✅ Additional QA Notes:
- All CRUD operations verified through GUI and backend file.
- Test data reset between runs for clean validation.
- Manual testing complemented by automated pytest suite.
