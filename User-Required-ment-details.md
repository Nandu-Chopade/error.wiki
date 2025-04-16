# 📘 User Entity Documentation

This document provides a detailed overview of the `User` entity used in the Spring Boot application. It is designed for developers and contributors who need to understand or extend the user model.

---

## 📦 Entity: `User`

### 🔐 Authentication & Authorization
- The `User` entity supports login and role-based authorization.
- Fields like `enabled`, `roles`, and account status booleans help in managing secure access.

---

## 📋 Fields Description

| Field Name            | Type                    | Description                                               |
|-----------------------|-------------------------|-----------------------------------------------------------|
| `id`                  | `Long`                  | Primary key, auto-generated                               |
| `name`                | `String`                | Full name of the user                                     |
| `username`            | `String` *(Optional)*   | Username for login, can be same as email                 |
| `email`               | `String`                | Unique user email, often used for authentication         |
| `password`            | `String`                | Encrypted password for login                             |
| `phone`               | `String` *(Optional)*   | User’s phone number                                       |
| `address`             | `String` *(Optional)*   | Residential address                                       |
| `gender`              | `String` *(Optional)*   | Gender info (e.g. Male, Female, Other)                    |
| `dateOfBirth`         | `LocalDate` *(Optional)*| User’s date of birth                                      |
| `enabled`             | `boolean`               | Whether account is active or not                          |
| `accountNonLocked`    | `boolean` *(Optional)*  | Used for locking/unlocking accounts                      |
| `accountNonExpired`   | `boolean` *(Optional)*  | Used for expiring accounts                                |
| `credentialsNonExpired` | `boolean` *(Optional)*| Credential expiration status                              |
| `roles`               | `Set<String>`           | Roles like USER, ADMIN (used for role-based access)       |
| `createdAt`           | `LocalDateTime`         | Timestamp when user was created                          |
| `updatedAt`           | `LocalDateTime`         | Timestamp when user was last updated                     |
| `profilePictureUrl`   | `String` *(Optional)*   | URL of user's profile picture                            |
| `bio`                 | `String` *(Optional)*   | Short biography                                           |
| `website`             | `String` *(Optional)*   | User’s personal website                                  |
| `provider`            | `String` *(Optional)*   | For social login, e.g. GOOGLE, FACEBOOK                  |
| `providerId`          | `String` *(Optional)*   | Unique ID from OAuth2 provider                           |

---

## 🛠️ Annotations Used

- `@Entity`: Marks the class as a JPA entity.
- `@Id`, `@GeneratedValue`: For primary key generation.
- `@ElementCollection(fetch = FetchType.EAGER)`: To store a list of roles.
- `@PrePersist`, `@PreUpdate`: Used to auto-update `createdAt` and `updatedAt`.

---

## 🧰 Lombok Support (Optional)

If you're using Lombok, you can annotate the class with:
```java
@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder

