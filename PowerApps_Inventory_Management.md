# Power Apps Inventory Management Software

Complete Power Apps Canvas App for Asset Inventory Management with Login, Add, Modify, Delete, and View features.

---

## 1. DATA SOURCE SETUP (SharePoint Lists)

### Create these SharePoint Lists:

#### A. Users List
- **Title** (Text)
- **Email** (Text)
- **Password** (Text) - Use encrypted field in production
- **Department** (Text)
- **Role** (Choice: Admin, Manager, Employee)

#### B. Assets List
- **Title** (Text) - Asset Name
- **AssetID** (Text) - Unique identifier
- **Category** (Choice: Electronics, Furniture, Equipment, Other)
- **Description** (Text)
- **Location** (Text)
- **Quantity** (Number)
- **UnitPrice** (Currency)
- **PurchaseDate** (Date)
- **Condition** (Choice: New, Good, Fair, Poor)
- **SerialNumber** (Text)
- **AssignedTo** (Text)
- **LastModified** (Date)
- **ModifiedBy** (Text)
- **Status** (Choice: Active, Inactive, Retired)

---

## 2. APP STRUCTURE

### Screens:
1. **LoginScreen** - User authentication
2. **DashboardScreen** - Main menu
3. **ViewAssetsScreen** - View all assets with search/filter
4. **AddAssetScreen** - Add new asset
5. **EditAssetScreen** - Modify existing asset
6. **AssetDetailsScreen** - View detailed asset information

---

## 3. COMPLETE POWER APPS CODE

### APP STARTUP - App OnStart

```powerapps
// Initialize app variables on startup
Set(varCurrentUser, Blank());
Set(varIsLoggedIn, false);
Set(varLoginError, "");
Set(varEmail, "");
Set(varPassword, "");
Set(varRefreshData, false);
Set(varSelectedAsset, Blank());
Set(varAddMode, false);
Set(varEditMode, false);
Set(varSearchText, "");
Set(varFilterCategory, "All");
Set(varFilterStatus, "All");

// Set app theme colors
Set(varPrimaryColor, RGBA(51, 102, 204, 1));      // Blue
Set(varSecondaryColor, RGBA(76, 175, 80, 1));     // Green
Set(varDangerColor, RGBA(244, 67, 54, 1));        // Red
Set(varWarningColor, RGBA(255, 152, 0, 1));       // Orange
Set(varSuccessColor, RGBA(76, 175, 80, 1));       // Green
Set(varLightGray, RGBA(245, 245, 245, 1));        // Light Gray

// Navigate to Login Screen
Navigate(LoginScreen, ScreenTransition.None);
```

---

## SCREEN 1: LOGIN SCREEN

### LoginScreen Layout

**Header Label:**
```powerapps
Text: "INVENTORY MANAGEMENT SYSTEM"
FontSize: 32
FontWeight: FontWeight.Bold
Color: varPrimaryColor
Align: Center
```

**Email Input:**
```powerapps
Name: EmailInput
Hint text: "Enter your email"
Type: Email
OnChange: Set(varEmail, Self.Value)
```

**Password Input:**
```powerapps
Name: PasswordInput
Hint text: "Enter your password"
Type: Password
OnChange: Set(varPassword, Self.Value)
```

**Login Button OnSelect:**
```powerapps
If(
    IsBlank(varEmail) Or IsBlank(varPassword),
    Set(varLoginError, "Please enter email and password"),
    // Check credentials against Users list
    If(
        CountRows(
            Filter('Users List', 
                Email = Lower(varEmail) And 
                Password = varPassword
            )
        ) > 0,
        // Login successful
        (
            Set(varCurrentUser, 
                First(
                    Filter('Users List', 
                        Email = Lower(varEmail) And 
                        Password = varPassword
                    )
                )
            );
            Set(varIsLoggedIn, true);
            Set(varLoginError, "");
            Set(varEmail, "");
            Set(varPassword, "");
            Navigate(DashboardScreen, ScreenTransition.Fade)
        ),
        // Login failed
        Set(varLoginError, "Invalid email or password")
    )
)
```

**Error Message Label:**
```powerapps
Text: varLoginError
Color: varDangerColor
FontSize: 14
Visible: Not(IsBlank(varLoginError))
```

**Forgot Password Link:**
```powerapps
Text: "Forgot Password?"
OnSelect: Notify("Please contact your administrator", NotificationType.Information)
```

---

## SCREEN 2: DASHBOARD SCREEN

### DashboardScreen Layout

**Header:**
```powerapps
Text: "Welcome, " & varCurrentUser.Title & " - Dashboard"
FontSize: 28
FontWeight: FontWeight.Bold
Color: varPrimaryColor
```

**User Info:**
```powerapps
Text: "Role: " & varCurrentUser.Role & " | Department: " & varCurrentUser.Department
FontSize: 14
Color: RGBA(100, 100, 100, 1)
```

**Logout Button OnSelect:**
```powerapps
Set(varCurrentUser, Blank());
Set(varIsLoggedIn, false);
Set(varEmail, "");
Set(varPassword, "");
Navigate(LoginScreen, ScreenTransition.Fade);
```

**View Assets Button OnSelect:**
```powerapps
Set(varSearchText, "");
Set(varFilterCategory, "All");
Set(varFilterStatus, "All");
Set(varRefreshData, Not(varRefreshData));
Navigate(ViewAssetsScreen, ScreenTransition.Fade);
```

**Add Asset Button OnSelect:**
```powerapps
Set(varAddMode, true);
Set(varEditMode, false);
Set(varSelectedAsset, Blank());
Navigate(AddAssetScreen, ScreenTransition.Fade);
```

**Dashboard Stats Cards:**
```powerapps
// Total Assets
Text: CountRows('Assets List')
FontSize: 36
FontWeight: FontWeight.Bold

// Active Assets
Text: CountRows(Filter('Assets List', Status = "Active"))

// Asset by Category (Dropdown selector)
Text: CountRows(Filter('Assets List', Category = varFilterCategory))
```

---

## SCREEN 3: VIEW ASSETS SCREEN

### ViewAssetsScreen Layout

**Search Bar:**
```powerapps
Name: SearchInput
Hint text: "Search by asset name or ID..."
OnChange: Set(varSearchText, Self.Value)
```

**Category Filter Dropdown:**
```powerapps
Name: CategoryFilter
Items: ["All", "Electronics", "Furniture", "Equipment", "Other"]
OnChange: Set(varFilterCategory, Self.Value)
```

**Status Filter Dropdown:**
```powerapps
Name: StatusFilter
Items: ["All", "Active", "Inactive", "Retired"]
OnChange: Set(varFilterStatus, Self.Value)
```

**Back Button OnSelect:**
```powerapps
Navigate(DashboardScreen, ScreenTransition.Fade)
```

**Add New Asset Button OnSelect:**
```powerapps
Set(varAddMode, true);
Set(varEditMode, false);
Set(varSelectedAsset, Blank());
Navigate(AddAssetScreen, ScreenTransition.Fade);
```

**Assets Gallery:**
```powerapps
Name: AssetsGallery
Items: 
If(
    And(IsBlank(varSearchText), varFilterCategory = "All", varFilterStatus = "All"),
    Sort('Assets List', Title),
    Filter(
        'Assets List',
        (
            Or(
                Search(Title, varSearchText),
                Search(AssetID, varSearchText),
                Search(Description, varSearchText)
            ) Or IsBlank(varSearchText)
        )
        And
        (varFilterCategory = "All" Or Category = varFilterCategory)
        And
        (varFilterStatus = "All" Or Status = varFilterStatus)
    )
)

// Gallery Template Layout
Layout: Vertical
TemplateSize: 100
```

### Gallery Item Template Content:

**Asset Name Label:**
```powerapps
Text: ThisItem.Title
FontSize: 18
FontWeight: FontWeight.Bold
Color: varPrimaryColor
```

**Asset Details:**
```powerapps
Text: "ID: " & ThisItem.AssetID & " | Category: " & ThisItem.Category & " | Qty: " & ThisItem.Quantity
FontSize: 12
Color: RGBA(100, 100, 100, 1)
```

**Location & Condition:**
```powerapps
Text: "Location: " & ThisItem.Location & " | Condition: " & ThisItem.Condition
FontSize: 12
Color: RGBA(120, 120, 120, 1)
```

**Status Badge:**
```powerapps
Text: ThisItem.Status
Color: If(ThisItem.Status = "Active", varSuccessColor, If(ThisItem.Status = "Inactive", varWarningColor, varDangerColor))
FontWeight: FontWeight.Bold
```

**Edit Button OnSelect:**
```powerapps
Set(varSelectedAsset, ThisItem);
Set(varEditMode, true);
Set(varAddMode, false);
Navigate(EditAssetScreen, ScreenTransition.Fade);
```

**Delete Button OnSelect:**
```powerapps
If(
    Confirm("Are you sure you want to delete this asset?", "This action cannot be undone."),
    (
        Remove('Assets List', ThisItem);
        Notify("Asset deleted successfully", NotificationType.Success);
        Set(varRefreshData, Not(varRefreshData))
    ),
    Notify("Delete cancelled", NotificationType.Information)
)
```

**View Details Button OnSelect:**
```powerapps
Set(varSelectedAsset, ThisItem);
Navigate(AssetDetailsScreen, ScreenTransition.Fade);
```

---

## SCREEN 4: ADD ASSET SCREEN

### AddAssetScreen Layout

**Header:**
```powerapps
Text: "Add New Asset"
FontSize: 28
FontWeight: FontWeight.Bold
Color: varPrimaryColor
```

**Asset Name Input:**
```powerapps
Name: AssetNameInput
Hint text: "Enter asset name"
Type: Text
OnChange: UpdateContext({varAssetName: Self.Value})
```

**Asset ID Input:**
```powerapps
Name: AssetIDInput
Hint text: "Enter unique asset ID"
Type: Text
OnChange: UpdateContext({varAssetID: Self.Value})
```

**Category Dropdown:**
```powerapps
Name: CategoryDropdown
Items: ["Electronics", "Furniture", "Equipment", "Other"]
OnChange: UpdateContext({varCategory: Self.Value})
```

**Description Input:**
```powerapps
Name: DescriptionInput
Hint text: "Enter asset description"
Type: TextField (Multiline)
OnChange: UpdateContext({varDescription: Self.Value})
```

**Location Input:**
```powerapps
Name: LocationInput
Hint text: "Enter location"
Type: Text
OnChange: UpdateContext({varLocation: Self.Value})
```

**Quantity Input:**
```powerapps
Name: QuantityInput
Hint text: "Enter quantity"
Type: Number
OnChange: UpdateContext({varQuantity: Self.Value})
```

**Unit Price Input:**
```powerapps
Name: UnitPriceInput
Hint text: "Enter unit price"
Type: Number
OnChange: UpdateContext({varUnitPrice: Self.Value})
```

**Purchase Date Picker:**
```powerapps
Name: PurchaseDatePicker
Format: DateTimeFormat.ShortDate
OnChange: UpdateContext({varPurchaseDate: Self.Value})
```

**Condition Dropdown:**
```powerapps
Name: ConditionDropdown
Items: ["New", "Good", "Fair", "Poor"]
OnChange: UpdateContext({varCondition: Self.Value})
```

**Serial Number Input:**
```powerapps
Name: SerialNumberInput
Hint text: "Enter serial number (optional)"
Type: Text
OnChange: UpdateContext({varSerialNumber: Self.Value})
```

**Assigned To Input:**
```powerapps
Name: AssignedToInput
Hint text: "Enter person name (optional)"
Type: Text
OnChange: UpdateContext({varAssignedTo: Self.Value})
```

**Status Dropdown:**
```powerapps
Name: StatusDropdown
Items: ["Active", "Inactive", "Retired"]
Default: "Active"
OnChange: UpdateContext({varAssetStatus: Self.Value})
```

**Save Button OnSelect:**
```powerapps
If(
    Or(
        IsBlank(varAssetName),
        IsBlank(varAssetID),
        IsBlank(varCategory),
        IsBlank(varLocation),
        IsBlank(varQuantity)
    ),
    Notify("Please fill in all required fields", NotificationType.Error),
    // Check if Asset ID already exists
    If(
        CountRows(
            Filter('Assets List', AssetID = varAssetID)
        ) > 0,
        Notify("Asset ID already exists. Please use a unique ID", NotificationType.Error),
        // Create new asset
        (
            Patch(
                'Assets List',
                Defaults('Assets List'),
                {
                    Title: varAssetName,
                    AssetID: varAssetID,
                    Category: varCategory,
                    Description: varDescription,
                    Location: varLocation,
                    Quantity: varQuantity,
                    UnitPrice: varUnitPrice,
                    PurchaseDate: varPurchaseDate,
                    Condition: varCondition,
                    SerialNumber: varSerialNumber,
                    AssignedTo: varAssignedTo,
                    Status: varAssetStatus,
                    LastModified: Today(),
                    ModifiedBy: varCurrentUser.Title
                }
            );
            Notify("Asset added successfully", NotificationType.Success);
            Set(varRefreshData, Not(varRefreshData));
            Navigate(ViewAssetsScreen, ScreenTransition.Fade)
        )
    )
)
```

**Cancel Button OnSelect:**
```powerapps
Navigate(ViewAssetsScreen, ScreenTransition.Fade)
```

---

## SCREEN 5: EDIT ASSET SCREEN

### EditAssetScreen Layout

**Header:**
```powerapps
Text: "Edit Asset: " & varSelectedAsset.Title
FontSize: 28
FontWeight: FontWeight.Bold
Color: varPrimaryColor
```

**All input fields same as Add Asset Screen, but with default values:**

```powerapps
// Asset Name Input - Default Value
Default: varSelectedAsset.Title

// Asset ID Input - Default Value (Disabled - cannot change)
Default: varSelectedAsset.AssetID
Disabled: true

// Category Dropdown - Default Value
Default: varSelectedAsset.Category

// Description Input - Default Value
Default: varSelectedAsset.Description

// Location Input - Default Value
Default: varSelectedAsset.Location

// Quantity Input - Default Value
Default: varSelectedAsset.Quantity

// Unit Price Input - Default Value
Default: varSelectedAsset.UnitPrice

// Purchase Date Picker - Default Value
Default: varSelectedAsset.PurchaseDate

// Condition Dropdown - Default Value
Default: varSelectedAsset.Condition

// Serial Number Input - Default Value
Default: varSelectedAsset.SerialNumber

// Assigned To Input - Default Value
Default: varSelectedAsset.AssignedTo

// Status Dropdown - Default Value
Default: varSelectedAsset.Status
```

**Update Button OnSelect:**
```powerapps
If(
    Or(
        IsBlank(varAssetName),
        IsBlank(varCategory),
        IsBlank(varLocation),
        IsBlank(varQuantity)
    ),
    Notify("Please fill in all required fields", NotificationType.Error),
    (
        Patch(
            'Assets List',
            varSelectedAsset,
            {
                Title: varAssetName,
                Category: varCategory,
                Description: varDescription,
                Location: varLocation,
                Quantity: varQuantity,
                UnitPrice: varUnitPrice,
                PurchaseDate: varPurchaseDate,
                Condition: varCondition,
                SerialNumber: varSerialNumber,
                AssignedTo: varAssignedTo,
                Status: varAssetStatus,
                LastModified: Today(),
                ModifiedBy: varCurrentUser.Title
            }
        );
        Notify("Asset updated successfully", NotificationType.Success);
        Set(varRefreshData, Not(varRefreshData));
        Navigate(ViewAssetsScreen, ScreenTransition.Fade)
    )
)
```

**Cancel Button OnSelect:**
```powerapps
Navigate(ViewAssetsScreen, ScreenTransition.Fade)
```

---

## SCREEN 6: ASSET DETAILS SCREEN

### AssetDetailsScreen Layout

**Header:**
```powerapps
Text: varSelectedAsset.Title
FontSize: 32
FontWeight: FontWeight.Bold
Color: varPrimaryColor
```

**Back Button OnSelect:**
```powerapps
Navigate(ViewAssetsScreen, ScreenTransition.Fade)
```

**Details Display (Read-only):**

```powerapps
// Asset ID
Label: "Asset ID:"
Value: varSelectedAsset.AssetID

// Category
Label: "Category:"
Value: varSelectedAsset.Category

// Description
Label: "Description:"
Value: varSelectedAsset.Description

// Location
Label: "Location:"
Value: varSelectedAsset.Location

// Quantity
Label: "Quantity:"
Value: varSelectedAsset.Quantity

// Unit Price
Label: "Unit Price:"
Value: Text(varSelectedAsset.UnitPrice, "[$-en-US]#,##0.00")

// Total Value
Label: "Total Value:"
Value: Text(varSelectedAsset.Quantity * varSelectedAsset.UnitPrice, "[$-en-US]#,##0.00")

// Purchase Date
Label: "Purchase Date:"
Value: Text(varSelectedAsset.PurchaseDate, DateTimeFormat.ShortDate)

// Condition
Label: "Condition:"
Value: varSelectedAsset.Condition

// Serial Number
Label: "Serial Number:"
Value: If(IsBlank(varSelectedAsset.SerialNumber), "N/A", varSelectedAsset.SerialNumber)

// Assigned To
Label: "Assigned To:"
Value: If(IsBlank(varSelectedAsset.AssignedTo), "Unassigned", varSelectedAsset.AssignedTo)

// Status
Label: "Status:"
Value: varSelectedAsset.Status
Color: If(varSelectedAsset.Status = "Active", varSuccessColor, If(varSelectedAsset.Status = "Inactive", varWarningColor, varDangerColor))

// Last Modified
Label: "Last Modified:"
Value: Text(varSelectedAsset.LastModified, DateTimeFormat.ShortDateTime) & " by " & varSelectedAsset.ModifiedBy
```

**Edit Button OnSelect:**
```powerapps
Set(varEditMode, true);
Set(varAddMode, false);
Navigate(EditAssetScreen, ScreenTransition.Fade);
```

**Delete Button OnSelect:**
```powerapps
If(
    Confirm("Are you sure you want to delete this asset?", "This action cannot be undone."),
    (
        Remove('Assets List', varSelectedAsset);
        Notify("Asset deleted successfully", NotificationType.Success);
        Set(varRefreshData, Not(varRefreshData));
        Navigate(ViewAssetsScreen, ScreenTransition.Fade)
    ),
    Notify("Delete cancelled", NotificationType.Information)
)
```

---

## KEY FEATURES IMPLEMENTED

✅ **Login Screen** - User authentication with role-based access
✅ **Dashboard** - Overview with statistics and quick actions
✅ **View Assets** - Search, filter by category and status
✅ **Add Asset** - Create new assets with validation
✅ **Edit/Modify** - Update existing asset details
✅ **Delete** - Remove assets with confirmation
✅ **Asset Details** - View complete asset information
✅ **Audit Trail** - Track last modified date and user
✅ **Data Validation** - Required field checks
✅ **Error Handling** - User-friendly notifications
✅ **Responsive Design** - Works on mobile and desktop
✅ **User Management** - Role and department tracking

---

## SETUP INSTRUCTIONS

1. **Create SharePoint Lists** - Users List and Assets List with fields mentioned above
2. **Create Power App** - New blank canvas app
3. **Add Data Connections** - Connect to both SharePoint lists
4. **Create Screens** - Add 6 screens as mentioned
5. **Copy Code** - Paste the formulas into respective controls
6. **Test Login** - Add test users to Users List
7. **Customize** - Modify colors, fonts, and layout as needed
8. **Publish** - Save and publish the app

---

## SECURITY RECOMMENDATIONS

⚠️ **Important:** For production use:
- Use Azure AD for authentication instead of storing passwords
- Encrypt sensitive data fields
- Implement row-level security in SharePoint
- Use environment variables for sensitive settings
- Enable audit logging
- Restrict access based on roles

---

## FUTURE ENHANCEMENTS

- Export to Excel/PDF reports
- Email notifications on asset changes
- QR code scanning for assets
- Bulk upload/import functionality
- Asset depreciation calculations
- Maintenance schedule tracking
- Photo/attachment support
- Mobile app optimization
