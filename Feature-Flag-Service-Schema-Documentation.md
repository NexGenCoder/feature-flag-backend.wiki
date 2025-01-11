# Feature Flag Service Schema Documentation

This document provides a detailed overview of the schemas used in our feature flag service, including descriptions and examples for each field.

## User Schema

The User schema represents individual users of the feature flag service.

| Field       | Type      | Description                                   | Example                               |
|-------------|-----------|-----------------------------------------------|---------------------------------------|
| id          | string    | Unique identifier for the user                | "usr_123456789"                       |
| firstName   | string    | User's first name                             | "John"                                |
| lastName    | string    | User's last name                              | "Doe"                                 |
| email       | string    | User's email address                          | "john.doe@example.com"                |
| mobile      | string    | User's mobile number                          | "+1234567890"                         |
| password    | string    | Hashed password for user authentication       | "hashedPassword123"                   |
| profilePic  | string    | URL or path to user's profile picture         | "https://example.com/profilepic.jpg"  |
| createdAt   | timestamp | Timestamp of user creation                    | "2023-09-15T14:30:00Z"                |
| updatedAt   | timestamp | Timestamp of last user profile update         | "2023-09-20T10:15:00Z"                |


## Project Schema

The Project schema represents individual projects within the feature flag service.

| Field       | Type      | Description                                   | Example                               |
|-------------|-----------|-----------------------------------------------|---------------------------------------|
| id          | string    | Unique identifier for the project             | "proj_987654321"                      |
| name        | string    | Name of the project                           | "E-commerce Website"                  |
| description | string    | Brief description of the project              | "Online store for electronic gadgets" |
| logo        | string    | URL or path to project logo                   | "https://example.com/project-logo.png"|
| users       | array     | List of users associated with the project     | [{"userId": "usr_123456789", "role": "admin"}] |
| createdAt   | timestamp | Timestamp of project creation                 | "2023-10-01T09:00:00Z"                |
| updatedAt   | timestamp | Timestamp of last project update              | "2023-10-05T16:45:00Z"                |

## Feature Flag Schema

The Feature Flag schema represents individual feature flags within a project.

| Field       | Type      | Description                                   | Example                               |
|-------------|-----------|-----------------------------------------------|---------------------------------------|
| id          | string    | Unique identifier for the feature flag        | "ff_abcdef123"                        |
| name        | string    | Name of the feature flag                      | "New Checkout Process"                |
| description | string    | Description of the feature flag               | "Enables the new streamlined checkout"|
| key         | string    | Unique key used in code to check flag status  | "new_checkout_process"                |
| projectId   | string    | ID of the project this flag belongs to        | "proj_987654321"                      |
| isActive    | boolean   | Current status of the feature flag            | true                                  |
| createdAt   | timestamp | Timestamp of feature flag creation            | "2023-10-10T11:30:00Z"                |
| updatedAt   | timestamp | Timestamp of last feature flag update         | "2023-10-12T14:20:00Z"                |
| expiresAt   | timestamp | Timestamp when the flag should be deactivated | "2023-12-31T23:59:59Z"                |
| addedBy     | string    | ID of the user who created the flag           | "usr_123456789"                       |

## Role Schema

The Role schema defines different roles that can be assigned to users within projects.

| Field       | Type      | Description                                   | Example                               |
|-------------|-----------|-----------------------------------------------|---------------------------------------|
| id          | string    | Unique identifier for the role                | "role_admin123"                       |
| name        | string    | Name of the role                              | "Project Admin"                       |
| description | string    | Description of the role's responsibilities    | "Can manage all aspects of a project" |
| createdAt   | timestamp | Timestamp of role creation                    | "2023-09-01T10:00:00Z"                |
| updatedAt   | timestamp | Timestamp of last role update                 | "2023-09-02T15:30:00Z"                |

## UserRole Schema

The UserRole schema associates users with roles in specific projects.

| Field       | Type      | Description                                   | Example                               |
|-------------|-----------|-----------------------------------------------|---------------------------------------|
| id          | string    | Unique identifier for the user-role association | "ur_xyz789"                         |
| userId      | string    | ID of the user                                | "usr_123456789"                       |
| roleId      | string    | ID of the role                                | "role_admin123"                       |
| projectId   | string    | ID of the project                             | "proj_987654321"                      |
| createdAt   | timestamp | Timestamp of user-role assignment             | "2023-10-15T09:45:00Z"                |
| updatedAt   | timestamp | Timestamp of last user-role update            | "2023-10-16T11:20:00Z"                |

## Permission Schema

The Permission schema defines individual permissions that can be assigned to roles.

| Field       | Type      | Description                                   | Example                               |
|-------------|-----------|-----------------------------------------------|---------------------------------------|
| id          | string    | Unique identifier for the permission          | "perm_create_ff"                      |
| resource    | string    | Resource the permission applies to            | "featureFlag"                         |
| action      | string    | Allowed action on the resource                | "create"                              |
| createdAt   | timestamp | Timestamp of permission creation              | "2023-09-05T13:00:00Z"                |
| updatedAt   | timestamp | Timestamp of last permission update           | "2023-09-06T10:15:00Z"                |

## RolePermission Schema

The RolePermission schema associates roles with specific permissions.

| Field       | Type      | Description                                   | Example                               |
|-------------|-----------|-----------------------------------------------|---------------------------------------|
| id          | string    | Unique identifier for the role-permission     | "rp_abc123"                           |
| roleId      | string    | ID of the role                                | "role_admin123"                       |
| permissionId| string    | ID of the permission                          | "perm_create_ff"                      |
| createdAt   | timestamp | Timestamp of role-permission assignment       | "2023-09-10T14:30:00Z"                |
| updatedAt   | timestamp | Timestamp of last role-permission update      | "2023-09-11T09:00:00Z"                |

This schema design allows for a flexible and scalable feature flag service with role-based access control. Users can be assigned different roles in different projects, and permissions can be fine-tuned for each role, allowing for granular control over feature flag management.
