# Database Schema

## `Users`
|Column Name|Data type|Details|
|-|-|-|
|`id`|integer|not null, primary key|
|`first_name`|string|not null|
|`last_name`|string|not null|
|`email`|string|not null, unique|
|`password_digest`|string|not null|
|`profile_id`|integer|not null, foreign key|
|`startup_id`|integer|foreign key|
|`startup_role_id`|integer|foreign key|
* index on `id`
* index on `profile_id`
* index on `startup_id`
* index on `startup_role_id`

## `UserProfile`
|Column Name|Data type|Details|
|-|-|-|
|`id`|integer|not null, primary key|
|`profile_description`|text||
|`user_id`|integer|not null, foreign key|
* index on `id`
* index on `user_id`

## `Education`
|Column Name|Data type|Details|
|-|-|-|
|`id`|integer|not null, primary key|
|`institution`|string|not null|
|`education_level`|string||
|`major`|string||
|`start_date`|date|not null|
|`end_date`|date|not null|
|`user_profile_id`|integer|not null, foreign key|
* index on `id`
* index on `user_profile_id`, references `UserProfile` table

## `WorkExperience`
|Column Name|Data type|Details|
|-|-|-|
|`id`|integer|not null, primary key|
|`company_name`|string|not null|
|`job_title`|string|not null|
|`start_date`|date|not null|
|`end_date`|date||
|`job_description`|text||
|user_profile_id`|integer|not null, foreign key|
* index on `id`
* index on `user_profile_id`, references `UserProfile` table

## `Startup`
|Column Name|Data type|Details|
|-|-|-|
|`id`|integer|not null, primary key|
|`name`|string|not null|
|`owner`|integer|not null, foreign key|
|`startup_profile_id`|integer|not null, foreign key|
* index on `id`
* index on `owner`, references `users` table
* index on `startup_profile_id`

## `StartupProfile`
|Column Name|Data type|Details|
|-|-|-|
|`id`|integer|not null, primary key|
|`description`|string|not null|
|`startup_id`|integer|not null, foreign key|
* index on `id`
* index on `startup_id`

## `StartupRoles`
|Column Name|Data type|Details|
|-|-|-|
|`id`|integer|not null, primary key|
|`role_title`|string|not null|
|`role_description`|string|not null|
|`startup_id`|integer|not null, foreign key|
|`role_employee`|integer|foreign key|
* index on `id`
* index on `startup_id`
* index on `role_employee`, references `Users` table

## `Connections`
|Column Name|Data type|Details|
|-|-|-|
|`id`|integer|not null, primary key|
|`user_id`|integer|foreign key|
|`profile_id`|integer|foreign key|
|`startup_id`|integer|foreign key|
* index on `id`
* index on `user_id`
* index on `profile_id`
* index on `startup_id`

## `PrivateMessages`
|Column Name|Data type|Details|
|-|-|-|
|`id`|integer|not null, primary key|
|`message`|string||
|`connection_id`|integer|not null, foreign key|
|`user_sender`|integer|foreign key|
|`user_receiver`|integer|foreign key|
|`startup_sender`|integer|foreign key|
|`startup_receiver`|integer|foreign key|
* index on `connection_id`
* index on `user_sender`, references `Users` table
* index on `user_receiver`, references `Users` table
* index on `startup_sender`, references `Startup` table
* index on `startup_receiver`, references `Startup` table

## `UserMessageBoard`
|Column Name|Data type|Details|
|-|-|-|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, foreign key|
|`profile_id`|integer|not null, foreign key|
|`message_board_id`|integer|not null, foreign key|
* index on `id`
* index on `profile_id`
* index on `message_board_id`

## `MessageBoard`
|Column Name|Data type|Details|
|-|-|-|
|`id`|integer|not null, primary key|
|`board_name`|string|not null|