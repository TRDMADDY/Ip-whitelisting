# IP Whitelist for FiveM

## Description

This script is a FiveM server resource that checks incoming player connections against an IP whitelist stored in a MySQL database. When a player connects, the server retrieves their IP address and validates it against the `ip_whitelist` table. If the IP is not found, the connection is denied with a message.

The resource uses `oxmysql` to query the database and works as a simple whitelist layer for server access control.

## Files

- `fxmanifest.lua` - Resource manifest for the FiveM script.
- `ip_whitelist.lua` - Server-side script that validates player IP addresses during connection.

## Requirements

- FiveM server
- `oxmysql` resource installed and configured
- A MySQL database with an `ip_whitelist` table containing whitelisted IP addresses

## Usage

1. Place the resource folder inside your FiveM server `resources` directory.
2. Ensure `fxmanifest.lua` and `ip_whitelist.lua` are present.
3. Add the resource to your `server.cfg` with:

```cfg
ensure IP-WhiteList
```

4. Configure `oxmysql` in your server and database connection settings.
5. Create the `ip_whitelist` table and add allowed IP addresses.

## Example SQL

```sql
CREATE TABLE IF NOT EXISTS `ip_whitelist` (
    `id` INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    `ip` VARCHAR(45) NOT NULL UNIQUE
);

INSERT INTO `ip_whitelist` (`ip`) VALUES
('123.123.123.123'),
('111.111.111.111');
```

## Script behavior

- When a player begins connecting, the script defers the connection.
- It obtains the player's IP address via `GetPlayerEndpoint`.
- If the IP is not available, the player is rejected.
- The script checks the IP in the `ip_whitelist` table.
- If the IP exists, the connection is allowed; otherwise, the player is rejected.
