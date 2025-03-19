# Rdio CLI Usage

This page provides a detailed overview of the available commands and options for the Rdio Scanner command-line interface (CLI).

---

## Available Commands

```
Available Commands:

  admin-password – Change administrator password.

                $ ./rdio-scanner -cmd admin-password +password <password>

  config-get  – Retrieve server's configuration.

                $ ./rdio-scanner -cmd config-get +out <file.json>

  config-set  – Set server's configuration.

                $ ./rdio-scanner -cmd config-set +in <file.json>

  login       – Login to server.

                $ RDIO_ADMIN_PASSWORD=<password> ./rdio-scanner -cmd login
                $ ./rdio-scanner -cmd login +password <password>

  logout      – Logout from server.

                $ ./rdio-scanner -cmd logout

  user-add    – Add a user access.

                $ ./rdio-scanner -cmd user-add +ident <ident> +code <code>

                Optional:

                  +expiration <RFC3339 format>      – User access expiration date.
                  +limit      <limit>               – Concurrent user access limit.
                  +systems    <sysid1[,sysid2,...]> – Specific system access.

  user-remove – Remove a user access.

                $ ./rdio-scanner -cmd user-remove +ident <ident>

Global Options:

  +token      – Session token keystore. Default is `.rdio-scanner.token`.
  +url        – Server remote address. Default is `http://localhost:3000/`.
```

---

## General Usage

```
Usage of ./rdio-scanner:
  -admin_password string
    change admin password
  -base_dir string
    base directory where all data will be written (default "/home/bdonovan/Desktop/Rdio-All/NWS-Rdio")
  -cmd string
    advanced administrative tasks (use -cmd help for usage)
  -config string
    server config file (default "rdio-scanner.ini")
  -config_save
    save configuration to rdio-scanner.ini
  -db_file string
    sqlite database file (default "rdio-scanner.db")
  -db_host string
    database host ip or hostname (default "localhost")
  -db_name string
    database name
  -db_pass string
    database password
  -db_port uint
    database host port (default 3306)
  -db_type string
    database type, one of sqlite, mariadb, mysql (default "sqlite")
  -db_user string
    database user name
  -listen string
    listening address (default ":3000")
  -service string
    service command, one of start, stop, restart, install, uninstall
  -ssl_auto_cert string
    domain name for Let's Encrypt automatic certificate
  -ssl_cert_file string
    ssl PEM formated certificate
  -ssl_key_file string
    ssl PEM formated key
  -ssl_listen string
    listening address for ssl
  -version
    show application version
```

---

## Additional Notes

- **Command Syntax:**  
  Replace placeholder text (e.g., `<password>`, `<file.json>`, `<ident>`, `<code>`, `<limit>`) with your actual values when executing commands.

- **Configuration Files:**  
  Some commands require JSON or configuration files. Please refer to the [Installation and Configuration](./Installation.md) section for more details.

- **Troubleshooting:**  
  If you encounter issues or need help, check the [Troubleshooting](./Troubleshooting.md) page or post your questions on the [Rdio Scanner Discussions](https://github.com/chuot/rdio-scanner/discussions).

---