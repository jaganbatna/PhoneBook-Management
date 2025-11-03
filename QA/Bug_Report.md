# 🐞 Bug Report – PhoneBook Management System

| Bug ID | Severity | Module | Description | Steps to Reproduce | Expected Result | Actual Result | Status |
|--------|----------|---------|-------------|--------------------|----------------|---------------|--------|
| BUG_001 | Medium | UI / Input | Phone field accepts spaces | 1. Enter `987 654` in phone field <br> 2. Add contact | Phone input should be fully numeric | Space is accepted and saved | ✅ Fixed |
| BUG_002 | Low | Search | Search is case-sensitive for exact match | 1. Add "John" <br> 2. Search "john" | Should still match ignoring case | Returns "Contact not found" | ✅ Fixed |
| BUG_003 | High | File Handling | Duplicate contact stored twice in `contacts.txt` | 1. Add same name twice <br> 2. Open text file | Only one entry must exist | File shows 2 entries | ✅ Fixed |
| BUG_004 | Low | UI Label | Count label doesn't update after delete | 1. Delete last contact <br> 2. Check contact counter | Should reflect updated count | Label remains unchanged | ✅ Fixed |
| BUG_005 | Medium | App Restart | Category lists not refreshed after reload | 1. Add contacts <br> 2. Restart app | Categories should populate automatically | Only All Contacts updated | ✅ Fixed |

---

### 🔁 Bug Workflow Status Key
| Status | Meaning |
|--------|---------|
| ✅ Fixed | Issue resolved and retested |
| 🕒 Open | Pending fix |
| 🔄 Retest | Fix deployed but needs QA confirmation |
| 🚫 Rejected | Not considered a bug |

---

 
