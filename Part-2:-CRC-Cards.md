# HouseHold Items

## HouseHoldItem
| Responsibilities | Collaborators |
|------------------|---------------|
| Keeps a date of purchase or acquisition| HouseHoldItemsRepository|
| Keeps a brief description of the item | Tag |
| Keeps a name of a make of the item | |
| Keeps a serial number of the item, if applicable | |
| Keeps an estimated value of the item | |
| Keeps a comment of the item | |
| Keeps a model of the item | |
| Keeps associated photos of the item | |
| Keeps associated tags of the item | |
| Provide methods to manipulate or retrieve data | |
| Provide methods to compare items (e.g., by date, description) | |

## HouseHoldItemsRepository
| Responsibilities | Collaborators |
|------------------|---------------|
| Fetch items from Firebase Firestore | HouseHoldItem |
| Add, update, or delete items in Firestore | FirebaseFirestore |
| Add, update, or delete photographs in Firestore | Tag |
| Add, update, or delete tags in Firestore | HouseHoldItemDetailFragment |
| Fetch items by date range | |
| Fetch items by description keywords | |
| Fetch items by make | |
| Fetch items by tags | |
| Add tags to items (Firestore) | |
| Remove tags from items (Firestore) | | 

## HouseHoldItemsViewModel
| Responsibilities | Collaborators |
|------------------|---------------|
| Communicate with HouseHoldItemsRepository to get data | HouseHoldItemsRepository |
| Expose data to UI layer through 'LiveData' | HouseHoldItem |
| Handle business logic | |
| Calculate total estimated value of items | |
| Delete selected items | | 
| Sort items | |
| Filter by date range | | 
| Filter by description keywords | |
| Filter by make | |
| Filter by tags | |
| Apply tags to selected items | | 

## HouseHoldItemsAdapter 
| Responsibilities | Collaborators |
|------------------|---------------|
| Bind a list of HouseHoldItem objects to RecyclerView items | HouseHoldItem |
| Handle item clicks or other UI actions | HouseHoldItemViewModel (indirectly through data)|
| Support item selection for batch operations | |

## HouseHoldItemsFragment 
| Responsibilities | Collaborators |
|------------------|---------------|
| Initialize or observe HouseHoldItemsViewModel | HouseHoldItemsViewModel |
| Update UI based on data from HouseHoldItemsViewModel | HouseHoldItemsAdapter |
| Handle user interactions and inform HouseHoldItemsViewModel if necessary | |
| Trigger sorting of items | |
| Apply filters to item list | | 
| Display total estimated value | | 

## HouseHoldItemDetailFragment
| Responsibilities | Collaborators |
|------------------|---------------|
| Displays details of an item gotten from HouseHoldItemsViewModel | HouseHoldItemsViewModel |
| Allow editing of the values displayed | |
| Allow item deletion | |
| Changes in the item is informed to HouseHoldItemsViewModel | |
| Validate edits made to the item values | |
| Allow attaching photos to the item | |
| Allow detaching photos from the item | |

## Tag

| Responsibilities | Collaborators |
|------------------|---------------|
| Keeps tag name/label | HouseHoldItem |
| Keeps associated items | |
| Provide methods to manipulate or retrieve data | |
| Validate tag name/label | |

# Scanning

## ScannerService
| Responsibilities | Collaborators |
|------------------|---------------|
| Capture image from camera | ImageProcessingService |
| Extract serial number from image | BarcodeDatabaseService |
| Extract barcode from image | |
| Retrieve product information based on barcode | |

## ImageProcessingService
| Responsibilities | Collaborators |
|------------------|---------------|
| Process image to detect and extract serial number | ScannerService |
| Detect and decode barcode from image | |

## BarcodeDatabaseService 
| Responsibilities | Collaborators |
|------------------|---------------|
| Provide product information based on decoded barcode | ScannerService | 


# User Profile

## UserProfile
| Responsibilities | Collaborators |
|------------------|---------------|
| Store users unique username | UserProfileRepository |
| Manage profile information | AuthenticationService |
| Get and set UID linked with Firebase Auth | |


## UserProfileRepository
| Responsibilities | Collaborators |
|------------------|---------------|
| Fetch user profile from Firebase Firestore | UserProfile |
| Add, update user profile in Firestore | FirebaseFirestore | FirebaseFirestore
| Save new user profile after registration | AuthenticationService | 

## AuthenticationService
| Responsibilities | Collaborators |
|------------------|---------------|
| Register new users using Firebase Auth | UserProfileRepository |
| Login users using Firebase Auth | UserProfile |
| Logout users using Firebase Auth | |
| Fetch current user UID | |
| Verify Firebase Auth tokens/credentials | |

## LoginFragment
| Responsibilities | Collaborators |
|------------------|---------------|
| Display login form to user | AuthenticationService |
| Collect user input (e.g. username, password) | |
| Invoke login on AuthenticationService | |
| Handle login success/failure and show appropriate feedback |
| Navigate to main app area upon successful login | |

## LoginFragment
| Responsibilities | Collaborators |
|------------------|---------------|
| Display registration form to user | AuthenticationService |
| Collect user input (e.g. username, password, confirm password, etc.) | |
| Validate input data (e.g. password match, username uniqueness, etc.) | |
| Invoke registration on AuthenticationService | |
| Handle registration success/failure and show appropriate feedback | |
| Navigate to login screen on successful registration | |
