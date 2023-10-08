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

## HouseHoldItemsRepository
| Responsibilities | Collaborators |
|------------------|---------------|
| Fetch items from Firebase Firestore | HouseHoldItem |
| Add, update, or delete items in Firestore | FirebaseFirestore |

## HouseHoldItemsViewModel
| Responsibilities | Collaborators |
|------------------|---------------|
| Communicate with HouseHoldItemsRepository to get data | HouseHoldItemsRepository |
| Expose data to UI layer through 'LiveData' | HouseHoldItem |
| Handle business logic | |

## HouseHoldItemsAdapter 
| Responsibilities | Collaborators |
|------------------|---------------|
| Bind a list of HouseHoldItem objects to RecyclerView items | HouseHoldItem |
| Handle item clicks or other UI actions | HouseHoldItemViewModel (indirectly through data)|

## HouseHoldItemsFragment 
| Responsibilities | Collaborators |
|------------------|---------------|
| Initialize or observe HouseHoldItemsViewModel | HouseHoldItemsViewModel |
| Update UI based on data from HouseHoldItemsViewModel | HouseHoldItemsAdapter |
| Handle user interactions and inform HouseHoldItemsViewModel if necessary | |

## HouseHoldItemDetailFragment
| Responsibilities | Collaborators |
|------------------|---------------|
| Displays the values of an item gotten from HouseHoldItemsViewModel | HouseHoldItemsViewModel |
| Allow editing of the values displayed | |
| Allow deletion of the item | |
| Changes in the item is informed to HouseHoldItemsViewModel | |
| Validate edits made to the item values | |
