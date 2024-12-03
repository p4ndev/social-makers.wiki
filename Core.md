![context](https://raw.githubusercontent.com/p4ndev/social-makers/refs/heads/master/docs/platform-v3.0.4.jpg)

| Subject | Description |
| - | - |
| Relational context | Built with Entity Framework Core library |
| Domain (Status) | Static information will be defined on seed section |
| Specialized repositories | Each section will have its on abilities |
| Injection | Context and repository are only items |

Add only EntityFrameworkCore on both projects, but on API which is our Application/Service install other three extra dependencies.

- Microsoft.EntityFrameworkCore.SqlServer
- Microsoft.EntityFrameworkCore.Design
- Microsoft.EntityFrameworkCore.Tools
