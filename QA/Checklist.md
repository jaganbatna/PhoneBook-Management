# ✅ QA Checklist – PhoneBook Management System

## ✔️ Functional Checklist
| Check | Status |
|-------|--------|
| Add contact works correctly | ✅ |
| Duplicate contact prompts update instead of re-adding | ✅ |
| Delete contact removes from all categories | ✅ |
| Search returns correct phone number and category | ✅ |
| Update contact keeps same category | ✅ |
| Contacts persist after restart (file load) | ✅ |
| Contact count updates dynamically | ✅ |
| Tabs correctly filter category-wise contacts | ✅ |

---

## ✔️ UI / UX Checklist
| Check | Status |
|-------|--------|
| All input fields visible and aligned properly | ✅ |
| Buttons clearly labeled and responsive | ✅ |
| Phone input restricts non-digits | ✅ |
| Success/error messages visible to user | ✅ |
| Scrollbar available for full contact list | ✅ |
| GUI window resizes without breaking layout | ✅ |

---

## ✔️ Validation Checklist
| Case | Expected | Status |
|------|----------|--------|
| Empty name → block add | Error + prevent submit | ✅ |
| Empty phone → block add | Error + prevent submit | ✅ |
| Phone number must be digits only | Reject alphabets/symbols | ✅ |
| Duplicate name → prompt update | Popup Yes/No | ✅ |

---

## ✔️ File Handling Checklist
| Check | Status |
|-------|--------|
| contacts.txt created if missing | ✅ |
| No duplicate entries after update | ✅ |
| File format `Category:Name:Phone` preserved | ✅ |
| Data loads before GUI renders | ✅ |

---

## ✔️ Testing Checklist
| Area | Status |
|------|--------|
| Manual QA completed | ✅ |
| Unit tests written using pytest | ✅ |
| All tests passed (`pytest -v`) | ✅ |
| Bugs logged & fixed | ✅ |

---

✔️ **Final Status:** ✅ Application passed QA and is ready for release  
🧑‍💻 **Tested By:** Jagan Batna  

