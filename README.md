# OOP Project · Connectify

![Sender · Request friendship  /  Recipient · Review notification  /  Acceptance · Check both profiles](.github/images/guide.svg)

**Repository status · Documentation only**

The working C++ and Qt project lives in [Connectify-New](https://github.com/aliabdullah-se/Connectify-New). Use that repository for the source, build instructions, and issue history.

## Explore the design

| Start with | Follow the implementation |
| --- | --- |
| [User guide](https://github.com/aliabdullah-se/Connectify-New/blob/main/docs/USER_GUIDE.md) | Walk through a social interaction from the desktop interface. |
| [OOP concepts](https://github.com/aliabdullah-se/Connectify-New/blob/main/docs/OOP_CONCEPTS.md) | Connect the user-facing actions to the classes that own the data. |
| [Architecture](https://github.com/aliabdullah-se/Connectify-New/blob/main/docs/ARCHITECTURE.md) | Trace the boundary between Qt pages and backend operations. |

For a focused review, follow a friend request from the sending account to the recipient's notification list. Identify which object records the request and which page refreshes after acceptance.

## Follow the implementation

1. Open [SearchPage](https://github.com/aliabdullah-se/Connectify-New/blob/main/frontend/pages/searchpage.cpp) and find the signal emitted when the sender chooses a user.
2. In [MainWindow](https://github.com/aliabdullah-se/Connectify-New/blob/main/frontend/pages/mainwindow.cpp), locate `addFriendClicked`. Follow the call that creates the notification.
3. Compare [NotificationPage](https://github.com/aliabdullah-se/Connectify-New/blob/main/frontend/pages/notificationpage.cpp) with the [backend notification code](https://github.com/aliabdullah-se/Connectify-New/blob/main/backend/src/notification.cpp). Identify the information the interface needs to accept a request.
