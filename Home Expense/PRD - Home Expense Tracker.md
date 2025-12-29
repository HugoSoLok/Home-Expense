# Product Requirements Document: Home Expense Tracker

## Document Information
- **Version:** 1.0
- **Date:** December 29, 2025
- **Status:** Draft

---

## 1. Executive Summary

The Home Expense Tracker is a mobile-optimized web application designed to help families manage, track, and split household expenses. The application enables family members to record expenses, categorize spending, visualize financial data, and calculate fair expense distribution among family members.

### 1.1 Product Vision
To provide families with a simple, intuitive tool for transparent expense management and equitable cost sharing.

### 1.2 Target Audience
- Families sharing living expenses
- Roommates splitting household costs
- Anyone managing shared expenses with multiple people

---

## 2. Product Objectives

### 2.1 Primary Objectives
- Enable quick and easy expense entry with minimal friction
- Provide clear visualization of spending patterns
- Automate fair expense splitting calculations
- Support customizable categories and family member setup

### 2.2 Success Metrics
- User can create an expense record in under 30 seconds
- Monthly spending patterns are immediately visible
- Expense splitting calculation is automatic and accurate to 2 decimal places

---

## 3. User Stories & Acceptance Criteria

### 3.1 Expense Recording

#### HMEX-01: Create New Expense Record
**User Story:** As a family member, I want to create expense records, so that we can monitor and analyze home expenses.

**Acceptance Criteria:**
- AC01: User can fill in price, category, payee, date, and item before clicking save
- AC02: Calculator is available when inputting price
- AC03: User can select from defined categories
- AC04: Date-picker available for date selection
- AC05: User can select from defined family members as payee
- AC06: User can enter free text for item description

#### HMEX-02: Edit Expense Record
**User Story:** As a family member, I want to edit expense records, so that I can correct information when something's incorrect.

**Acceptance Criteria:**
- AC01: Same behavior and functionality as create new record
- AC02: Changes overwrite existing record after clicking save

#### HMEX-03: Delete Expense Record
**User Story:** As a family member, I want to delete expense records, so that I can remove wrong entries.

**Acceptance Criteria:**
- AC01: Confirmation popup appears before deletion
- AC02: Record is removed after user confirms deletion

#### HMEX-04: View Expense Records
**User Story:** As a family member, I want to view home expense records, so that I know the expense details.

**Acceptance Criteria:**
- AC01: Records displayed in list view by month on same page
- AC02: Monthly total expense is displayed
- AC03: Each record shows category icon, item, price, date, and payee
- AC04: Records are sorted by date
- AC05: Pie chart displays spending by category
- AC06: Current month is displayed by default

### 3.2 Expense Splitting

#### HMEX-05: Split Even Calculator
**User Story:** As a family member, I want to know how much I need to pay to/receive from others, so that we can split expenses evenly.

**Acceptance Criteria:**
- AC01: Calculation triggers when clicking the split even button
- AC02: Splitting is calculated across all family members
- AC03: Amounts are specified to 2 decimal places
- AC04: Calculation results do not need to be saved

### 3.3 Configuration

#### HMEX-06: Setup Family Members
**User Story:** As a family member, I want to setup family members.

**Acceptance Criteria:**
- AC01: User can add new family member with name and color
- AC02: User can edit family members' name and color
- AC03: User can delete family member
- AC04: All current family members displayed with name and color icon

#### HMEX-07: Setup Categories
**User Story:** As a family member, I want to setup categories.

**Acceptance Criteria:**
- AC01: User can create categories with name and icon
- AC02: User can edit categories
- AC03: User can delete categories
- AC04: All current categories displayed with name and icon

---

## 4. Functional Requirements

### 4.1 Expense Page
- **Default View:** Current month's expenses
- **Record Display:** List view with rows showing:
  - Category color icon
  - Item name
  - Amount
- **Record Interaction:** 
  - Tap record to open popup with full details (payee and date)
  - Popup includes Edit and Delete buttons
- **Summary Features:**
  - Monthly total expense
  - Pie chart breakdown by category
- **Navigation:**
  - Swipe left/right to change month
  - New record button (overlay on bottom right)
  - Split even button (overlay on bottom left)
- **New Record Creation:** Popup window with input fields

### 4.2 Setup Page
- Two sub-tabs:
  1. Family Members Setup
  2. Category Setup
- Each tab provides CRUD operations for its respective entities

### 4.3 Data Input Features
- **Calculator:** Integrated calculator for price input
- **Date Picker:** Calendar widget for date selection
- **Dropdowns:** Pre-defined options for category and payee selection
- **Free Text:** Item description field

### 4.4 Data Visualization
- **List View:** Monthly expense records
- **Pie Chart:** Category-based spending distribution
- **Monthly Total:** Aggregated expense amount

---

## 5. Technical Requirements

### 5.1 Platform
- **Type:** Mobile-optimized web application (webview)
- **Target Device:** Mobile screen size

### 5.2 Data Persistence
- Records must persist between sessions
- User configurations (family members, categories) must be saved
- Calculation results are temporary (not saved)

### 5.3 Calculation Precision
- All monetary amounts displayed to 2 decimal places
- Split even calculations accurate to 2 decimal places

---

## 6. User Interface Design

### 6.1 Page Structure
**Total Pages:** 2
1. Expense Page (Default landing page)
2. Setup Page

### 6.2 UI Components
- **Navigation:** Bottom navigation or tab bar
- **Overlays:** Fixed position buttons (bottom corners)
- **Popups:** Modal dialogs for:
  - Record details
  - New/Edit record form
  - Delete confirmation
- **Swipe Gestures:** Month navigation
- **Icons:** Category and family member identification
- **Color Coding:** Visual distinction for categories and family members

### 6.3 Responsive Design
- Optimized for mobile viewport
- Touch-friendly controls
- Easy-to-tap buttons and targets

---

## 7. User Workflows

### 7.1 Primary Workflows

#### Add New Expense
1. User lands on Expense page (current month)
2. User taps "New Record" button (bottom right)
3. Popup opens with form fields
4. User fills in:
   - Price (with calculator option)
   - Category (dropdown)
   - Payee (dropdown)
   - Date (date picker)
   - Item (free text)
5. User clicks Save
6. Record appears in list view

#### View and Edit Expense
1. User views expense list
2. User taps on specific record
3. Details popup opens showing full information
4. User taps Edit button
5. Form opens with pre-filled data
6. User modifies fields
7. User clicks Save
8. Record is updated

#### Delete Expense
1. User taps on record to view details
2. User taps Delete button
3. Confirmation popup appears
4. User confirms deletion
5. Record is removed from list

#### Split Even Calculation
1. User views current month expenses
2. User taps "Split Even" button (bottom left)
3. System calculates:
   - Total expenses for the month
   - Amount each family member paid
   - Settlement amounts (who pays whom)
4. Results displayed to user
5. User closes calculation (not saved)

#### Navigate Between Months
1. User on Expense page
2. User swipes left/right
3. View updates to previous/next month
4. Monthly total and pie chart update accordingly

#### Setup Family Members
1. User navigates to Setup page
2. User selects Family Members tab
3. User views all current members
4. User can:
   - Add new member (name + color)
   - Edit existing member
   - Delete member

#### Setup Categories
1. User navigates to Setup page
2. User selects Categories tab
3. User views all current categories
4. User can:
   - Create new category (name + icon)
   - Edit existing category
   - Delete category

---

## 8. Data Model

### 8.1 Entities

#### Expense Record
- ID (unique identifier)
- Price (decimal, 2 places)
- Category (reference to Category)
- Payee (reference to Family Member)
- Date
- Item (text description)
- Created timestamp
- Modified timestamp

#### Family Member
- ID (unique identifier)
- Name (text)
- Color (color code/value)

#### Category
- ID (unique identifier)
- Name (text)
- Icon (icon reference/identifier)

---

## 9. Non-Functional Requirements

### 9.1 Performance
- Page load time < 2 seconds
- Smooth swipe gestures (60fps)
- Instant calculator response

### 9.2 Usability
- Intuitive navigation
- Minimal learning curve
- Clear visual feedback for all actions
- Error messages that guide users

### 9.3 Reliability
- Data integrity maintained
- No data loss on errors
- Confirmation for destructive actions

### 9.4 Accessibility
- Readable font sizes for mobile
- Sufficient color contrast
- Touch targets minimum 44x44 pixels

---

## 10. Future Enhancements (Out of Scope for V1)

- Multi-currency support
- Budget setting and alerts
- Recurring expense templates
- Export data to CSV/Excel
- Search and filter functionality
- Attachments (photos of receipts)
- Push notifications for reminders
- Multiple household support
- Custom splitting ratios (not just even)
- Historical trend analysis
- Data backup and sync across devices

---

## 11. Constraints & Assumptions

### 11.1 Assumptions
- Users have basic smartphone literacy
- Internet connection available for web app
- All family members trust each other with expense data
- Even split is the primary use case

### 11.2 Constraints
- Mobile-only interface (no desktop optimization required)
- Single household per installation
- No user authentication in V1
- Local data storage only

---

## 12. Dependencies

### 12.1 Technical Dependencies
- Date picker component library
- Chart/graph library for pie chart
- Calculator component
- Icon library for categories
- Color picker for family member setup

### 12.2 External Dependencies
- None (standalone application)

---

## 13. Risks & Mitigations

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| Data loss without backup | High | Medium | Implement local storage with error handling |
| Calculation errors | High | Low | Thorough testing of split even algorithm |
| Poor mobile UX | Medium | Medium | User testing on multiple devices |
| Category/member deletion with existing records | Medium | High | Implement soft delete or warning system |

---

## 14. Glossary

- **Payee:** The family member who paid for the expense
- **Split Even:** Dividing total expenses equally among all family members
- **Category:** A classification for types of expenses (e.g., groceries, utilities)
- **Family Member:** A user of the system who incurs or pays expenses

---

## 15. Approval

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Product Owner | | | |
| Technical Lead | | | |
| UX Designer | | | |

---

*End of Document*
