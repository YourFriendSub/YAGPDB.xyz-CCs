# Book Library System

A book library in custom commands. It uses Discord components and modals to let server members browse books while allowing configured librarian roles to add, edit, and remove library entries.

## Features

- Browse books from select menu.
- Read each book through image links.
- Jump to a specific page.
- View book metadata and the assigned moderator.
- Add, edit, and remove books through modals.
- Restrict management actions to configured librarian roles.
- Store library data in YAGPDB's guild and temporary databases.

## Installation
### Needs
- Librarian Role(s).

### Setup

- [Click Here](https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/main/Book%20Library%20System/Code%20Files/Command.yag) and copy the code.
  - Create a New Custom command with:
    - Trigger Type: `Command`
    - Trigger: `library`
  - Replace the `00000` in `"Librarians" (cslice 00000)` variable with ID of your Librarian-Role(s). 
    - Every Role.ID you'll add here will become a Library Moderator. Who will be responsiable for Adding, Editing or Removing the books.
- [Click Here](https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/main/Book%20Library%20System/Code%20Files/Component.yag) and copy the code.
  - Create a New Custom command with:
    - Trigger Type: `Component`
    - Trigger: `library_`
- [Click Here](https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/main/Book%20Library%20System/Code%20Files/Modal.yag) and copy the code.
  - Create a New Custom command with:
    - Trigger Type: `Modal`
    - Trigger: `library_`

### Adding a Book
The librarian enters the following modal fields:

| Field | Format | Example |
| --- | --- | --- |
| Book Link | `<first-half> <pages> <padding> <last-half>` | `https://example.org/page- 24 4 .jpg` |
| Title and Subtitle | `<title>:<subtitle>` | `The Example Book:The Complete Edition` |
| Authors | Names separated by `&` | `Sub & Vegetable` |
| Languages | Languages separated by `&` | `English & Hindi` |
| Tags | Tags separated by `&` | `Fiction & Mystery` |

The link is assembled from the four parts. YAGPDB also validates the link field by requiring exactly four space-separated values.

## Library Data

The scripts use YAGPDB guild database entries:

| Key | Scope | Content |
| --- | --- | --- |
| `BookLibraryData` | Guild | Librarian role IDs and component configuration |
| `BookLibrary` | Guild | Array of book records |
| `EditingLibrary` | User | Temporary book ID used during editing |

`EditingLibrary` expires after 15 minutes. A modal submission after that period will not edit the selected book. I just use it to keep your database clean.

Each book contains:

- `BID`: Unique Book ID. I used `currentTime.Unix` for it.
- `UID`: User.ID of the user who last created or edited the entry.
- `Link`: Split page URL, Page count, and Padding configuration
- `Titles`: Title and optional subtitle.
- `Authors`: Author List.
- `Languages`: Language list.
- `Tags`: Tag list.

### Usage Limits

The library is limited to 25 books because Discord select menus allow at most 25 options. The scripts warn users when the library is full though.