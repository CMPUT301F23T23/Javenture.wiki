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
| Provide methods to manipulate or retrieve data | |
| Provide methods to compare items (e.g., by date, description) | |

## HouseHoldItemsRepository
| Responsibilities | Collaborators |
|------------------|---------------|
| Fetch items from Firebase Firestore | HouseHoldItem |
| Add, update, or delete items in Firestore | FirebaseFirestore |
| Fetch items by date range | |
| Fetch items by description keywords | |
| Fetch items by make | |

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
