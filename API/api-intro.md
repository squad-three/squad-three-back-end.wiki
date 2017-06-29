# APIs

Click on the links to view the details of each API function.

## Authentication API

| Function        | Verb   | URI Pattern            | Controller#Action |
|-----------------|--------|------------------------|-------------------|
| [register](authn-signup) | POST | `/sign-up` | `users#signup`    |
| [log in](authn-login) | POST | `/sign-in`    | `users#signin`    |
| [change password](authn-chpwd) | PATCH  | `/change-password/:id` | `users#changepw` |
| [log off](authn-logoff) | DELETE | `/sign-out/:id` | `users#signout`   |

_Notes:_
1. The authN utility verifies tokens provided with client requests on the following APIs. The authN utility does not deliver client requests containing invalid tokens to these APIs.
2. Although the authentication API tags one of the credential fields as `email`, the client dialog should solicit a generic `log-in ID` that is neither an email address nor the name of the user. A user's name and email address can change over the lifetime of the user.

## Bucket list API

Inasmuch as the front end relies on the [DataTables](https://www.datatables.net) kit, our API to the server mirrors, to the extent practical, the API for DataTables. This approach simplifies front end code handoffs between DataTables and the back end.
| Function        | Verb   | URI Pattern            | Controller#Action |
|-----------------|--------|------------------------|-------------------|
|[show all items] | GET    | `/buckets`               | `buckets#index`     |
|[add item] | POST   | `/bucket`               | `bucket#create`    |
|[show all items] | GET    | `/bucket/:id`           | `bucket#show`      |
|[update item] | PATCH  | `/bucket/:id`           | `bucket#update`    |
|[delete item] | DELETE    | `/bucket/:id`     | `bucket#destroy`     |

