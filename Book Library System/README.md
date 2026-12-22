# Book Library System

A book library in custom commands. It uses Discord components and modals to let server members browse books while allowing configured librarian roles to add, edit, and remove library entries.

> [!IMPORTANT]
> It only works with [Archive.org](https://archive.org) but you are free to edit the code as ever you want to support other sources.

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

### Example

- Go to the [Archive.org](https://archive.org) and search for the book you want to add.

1. To get the link, go to `DOWNLOAD OPTIONS > SHOW ALL` then click the (`View Contents`) of `BOOK_NAME_PLACEHOLDER_jp2.zip (View Contents)` link. There, You'll find a list of all the pages. From the list of `as jpg` right-Click to copy any `jpg` link (Long press to copy, if you are on Mobile Phone).
2. After we have the `jpg` link from the website, we need to edit it a little bit. In the link, you'd be able to see something like `.jp2&ext=jpg`. Just before that, you'd see some digits. Remove the digits and replace it by ` PAGES PADDING `. In Your case, `PAGES` are the total number of pages in the book and `PADDING` is count/length of the digits (`0000`, It's usually `4`).

I've chosen this book for this example:
```text
https://archive.org/download/ChatParPhansGayaBilla-Hindi-VitouteJiliskante/5-anurag-chat-par-billa_jp2.zip/5-anurag-chat-par-billa_jp2%2F5-anurag-chat-par-billa_0000.jp2&ext=jpg
```

Therefore, My `https://archive.org/downl...billa_0000.jp2&ext=jpg` becomes `https://archive.org/downl...billa_ 48 4 .jp2&ext=jpg`. Because this example book have `48` pages and there were `4` digits. Be sure to separate them by space.

For other data, You do know how to get it.

| Field | Example |
| --- | --- |
| Book Link | `https://archive.org/downl...billa_ 48 4 .jp2&ext=jpg` |
| Title and Subtitle | `छत पर फंस गया बिल्ला` |
| Authors | `Vitoute Jiliskante` |
| Languages |  `Hindi` |
| Tags | `Children's Stories` |

And... YOU ARE ALL SET!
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



# Demo

<details>
<summary>1</summary>
<img src="https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/Assets-BookLibrary/Assets/Assets/Systems/Book%20Library/SS1.jpg" alt="1" width="400">
</details>
<details>
<summary>2</summary>
<img src="https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/Assets-BookLibrary/Assets/Assets/Systems/Book%20Library/SS2.jpg" alt="2" width="400">
</details>
<details>
<summary>3</summary>
<img src="https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/Assets-BookLibrary/Assets/Assets/Systems/Book%20Library/SS3.jpg" alt="3" width="400">
</details>
<details>
<summary>4</summary>
<img src="https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/Assets-BookLibrary/Assets/Assets/Systems/Book%20Library/SS4.jpg" alt="4" width="400">
</details>
<details>
<summary>5</summary>
<img src="https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/Assets-BookLibrary/Assets/Assets/Systems/Book%20Library/SS5.jpg" alt="5" width="400">
</details>
<details>
<summary>6</summary>
<img src="https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/Assets-BookLibrary/Assets/Assets/Systems/Book%20Library/SS6.jpg" alt="6" width="400">
</details>
<details>
<summary>7</summary>
<img src="https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/Assets-BookLibrary/Assets/Assets/Systems/Book%20Library/SS7.jpg" alt="7" width="400">
</details>
<details>
<summary>8</summary>
<img src="https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/Assets-BookLibrary/Assets/Assets/Systems/Book%20Library/SS8.jpg" alt="8" width="400">
</details>
<details>
<summary>9</summary>
<img src="https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/Assets-BookLibrary/Assets/Assets/Systems/Book%20Library/SS9.jpg" alt="9" width="400">
</details>
