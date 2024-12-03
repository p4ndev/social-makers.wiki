# IconButton

`<app-icon-button />`

| Input / Output | Default | Required | Description |
| - | - | - | - |
| icon | "" | no | css fontawesome class for an icon |
| label | "" | no | any content displayed after icon |
| disabled | false | no | html attribute for allowance, only table and desktop |
| onClick | - | no | broadcast event once click happened |

# DropDownList

`<app-dropdown-list />`

| Input / Output | Default | Required | Description |
| - | - | - | - |
| onChanged | - | maybe | broadcast event once any item selected |

...event will be broadcasted only user select exact available item.

`settings/form.config`

- **Wrap**: css tailwind classes that groups every future children
- **Source**: constant values (_1 : Em Andamento, 2 : Pausado, 3 : Concluído_)

# PublicMenu

`<app-public-menu />`

Main routing section with a smooth hover transition.

`settings/menu.config`

- **Wrap**: css tailwind classes that groups every future children
- **Menu**: css classes for label (content)
- **Icon**: css classes for icons
- **Label**: css tailwind responsive definitions

`settings/route.config`

Desgined to have all possible url and components.

- **/** : home and sign in/up users
- **/project** : all available project 
- **/project/new** : create a project
- **/project/:id** : check project information
- **/disconnect** : remove user session

# AdminMenu

`<app-admin-menu />`

Utilities for manage project content, it will be available only in __/project/new__.

| Name | Type | 3rd Party | Description |
| - | - | - | - |
| Notification | Services | no | expose notification methods to queue messages |
| INotificationMessage | Interface | no | our current model with properly data |
| ENotificationStatus | Enum | no | three possible states (Success, Error and Warning) |

`settings/menu.config`

- **Wrap**: css tailwind classes that groups every future children
- **Menu**: css classes for label (content)
- **Icon**: css classes for icons

# ImageMenu

`<app-image-menu />`

Upload image manager to organizer image orders before create a new project.

| Input / Output | Default | Required | Description |
| - | - | - | - |
| IPicture[] | - | true | each element (entity) |
| content | "" | maybe | model based on angular two way binding pattern |

**Swap Feature**

Considering simple array due to small data, but in large datasets implement a doubly linked list.

# ImageSlider

| Input / Output | Default | Required | Description |
| - | - | - | - |
| source| string[] | yes | image urls working as a source in order (mobile only) |

# SubscriptionBox

`<app-subscription-box />`

| Input / Output | Default | Required | Description |
| - | - | - | - |
| id | 12314 | yes | projec id (data source) |

# LikeBox

`<app-like-box />`

| Input / Output | Default | Required | Description |
| - | - | - | - |
| icon | "" | no | css fontawesome class for an icon |
| id | 12314 | yes | projec id (data source) |