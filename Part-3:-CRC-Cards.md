# HouseHold Items

## HouseHoldItem
| Responsibilities | Collaborators |
|------------------|---------------|
| Keeps a date of purchase or acquisition| HouseHoldItemsRepository|
| Keeps a brief description of the item | |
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
| Add, update, or delete photographs in Firestore | HouseHoldItemDetailFragment |
| Filter items by date range | SortAndFilterOption |
| Filter items by description keywords | |
| Filter items by make | |
| Filter items by tags | |
| Sort items by tags | |
| Sort items by a make keywords | |
| Sort items by estimated value | |
| Sort items by description | |
| Sort items by Date | |

## HouseHoldItemsViewModel
| Responsibilities | Collaborators |
|------------------|---------------|
| Communicate with HouseHoldItemsRepository to fetch item data | HouseHoldItemsRepository |
| Communicate with HouseHoldItemsRepository to sort & filter items | HouseHoldItem |
| Expose data to UI layer through 'LiveData' | |
| Handle business logic | |
| Calculate total estimated value of items | |
| Delete selected items | | 
| Apply tags to selected items | | 

## SortAndFilterOption
| Responsibilities | Collaborators |
|------------------|---------------|
| Keeps sort by types | SortAndFilterOptionViewModel |
| Keeps sort order option | |
| Keeps filter types | |
| Keeps filter keywords | |
| Keeps date range for filtering | |

## SortAndFilterOptionViewModel
| Responsibilities | Collaborators |
|------------------|---------------|
| Keeps SortAndFilterOption alive throughout the app lifecycle to preserve settings | SortAndFilterOption |

## HouseHoldItemsAdapter 
| Responsibilities | Collaborators |
|------------------|---------------|
| Bind a list of HouseHoldItem objects to RecyclerView items | HouseHoldItem |
| Handle item clicks or other UI actions | HouseHoldItemViewModel (indirectly through data)|
| Support multi-item selection for batch operations | |

## HouseHoldItemsFragment 
| Responsibilities | Collaborators |
|------------------|---------------|
| Initialize or observe HouseHoldItemsViewModel | HouseHoldItemsViewModel |
| Update UI based on data from HouseHoldItemsViewModel | HouseHoldItemsAdapter |
| Handle user interactions and inform HouseHoldItemsViewModel if necessary | SortAndFilterOptionViewModel |
| Trigger sorting of items | |
| Apply filters to item list | | 
| Display total estimated value | | 

## EditHouseHoldItemFragment
| Responsibilities | Collaborators |
|------------------|---------------|
| Displays details of an item gotten from HouseHoldItemsViewModel | HouseHoldItemsViewModel |
| Allow editing of the values displayed | |
| Allow item deletion | |
| Changes in the item are informed to HouseHoldItemsViewModel | |
| Validate edits made to the item values | |
| Allow attaching photos to the item | |
| Allow detaching photos from the item | |

## AddHouseHoldItemFragment
| Responsibilities | Collaborators |
|------------------|---------------|
| Allow addition of item | HouseHoldItemsViewModel |
| Validate inputs | |
| Addition in the item are informed to HouseHoldItemsViewModel | |
| Allow attaching photos to the item | |
| Allow detaching photos from the item | |


# Scanning

## ScannerService
| Responsibilities | Collaborators |
|------------------|---------------|
| Capture image from camera | |
| Extract serial number from image | |
| Extract barcode from image | |

## BarcodeDatabaseService 
| Responsibilities | Collaborators |
|------------------|---------------|
| Retrieve product information from database using decoded barcode | 


# User Profile

## AuthenticationService
| Responsibilities | Collaborators |
|------------------|---------------|
| Login users anonymously using Firebase Auth | |
| Fetch current user UID | |

