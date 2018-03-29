# Database Design Guide

## Naming

- DB
	- `lower_case_with_underscores` with suffix `_db`.
	- Example: `my_test_db`
- Table
	- `lower_case_with_underscores` with suffix `_tab`.
	- Example: `my_test_tab`
	- Recommend that properly put prefix word to the table name
		- all of Garena Plus related tables are `im_*`
		- all of Clan related tables are `clan_*`
- Field
	- `lower_case_with_underscores`
	- Example: `create_time`
- Index
	- `lower_case_with_underscores`, joined keys with prefix `idx_`
	- Example: `idx_key1_key2`
- Stored Procedure
	- `lower_case_with_underscores` with prefix `sp_`
	- Example: `sp_execute_topup`
- Function
	- `lower_case_with_underscores` with prefix `func_`
	- Example: `func_get_uid`

## DB

- `ENGINE=InnoDB`

## Table

- table collate use `utf8mb4_unicode_ci` or `latin1_general_ci`
- use `*_cs` in a field if this field require case-sensitive collation
- If the primary key is not sequential in design, and the data will not be deleted frequently, create another primary key ```(`id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT)```
- Don't use foreign key

## Field

- Define ID value as `BIGINT unsigned` if possible
- Define numerical value as `unsigned` if possible
- Don't allow `NULL` unless necessary
- Don't set default value unless necessary
- Use `INT UNSIGNED` (UNIX timestamp) instead of `DATETIME` to save time value