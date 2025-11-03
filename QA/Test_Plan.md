# ✅ Test Plan – PhoneBook Management System

## 1. Overview
The purpose of this Test Plan is to define the testing strategy and scope for the **PhoneBook Management System**, a Tkinter-based desktop application that allows users to store, modify, delete, and search contacts.

## 2. Scope of Testing
| Included ✅ | Excluded ❌ |
|------------|-------------|
| Functional Testing | Performance Testing |
| GUI Testing | Multi-user / cloud sync |
| Validation Testing | Security / Penetration testing |
| File save/load testing | OS-level compatibility testing |
| Unit Testing (pytest) | Mobile support testing |

## 3. Testing Types
| Test Type | Description |
|-----------|-------------|
| Functional Testing | Core CRUD operations |
| GUI Testing | Button clicks, dropdowns, list updates |
| Validation Testing | Phone number restriction, empty fields |
| Regression Testing | After code updates |
| Unit Testing | Logic-based functions |
| File Handling Testing | Read/write to contacts.txt |

## 4. Test Environment
| Component | Details |
|-----------|---------|
| OS | Windows / Linux |
| Language | Python 3.8+ |
| Framework | Tkinter |
| Unit Test Framework | PyTest |
| Test Data File | `contacts.txt` |

## 5. Test Entry Criteria
✅ Application build is stable  
✅ All required functions implemented  
✅ Unit test framework installed  

## 6. Test Exit Criteria
✅ 100% test cases executed  
✅ No critical severity bugs remain  
✅ All passed features meet acceptance criteria  

## 7. Tools Used
| Purpose | Tool |
|----------|------|
| Test Case Management | Excel / Markdown |
| Bug Tracking | GitHub Issues |
| Unit Testing | PyTest |
| Source Control | GitHub |

## 8. Risk & Mitigation
| Risk | Mitigation |
|------|------------|
| Data corruption during file write | Backup before overwrite |
| GUI freeze due to large data | Limit list refresh to category |
| Duplicate contacts breaking logic | Update instead of re-add |

## 9. Approval
| Role | Name |
|------|------|
| Developer | **Jagan Batna** |
| QA Reviewer | *To be assigned* |
