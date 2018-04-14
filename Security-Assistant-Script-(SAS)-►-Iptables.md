This is the main part of the current project. Currently only a Bash version is available. The script doesn't support a configuration file yet.

## Bash version of the script

Here is presented the script [**`security-assistant.bash`**][2]. It could help you with the handling of the malicious IP addresses. Let's say the script has two modes.

### Automatic mode

When an external program, as `mod_evasive` or `mod_security`, etc., provides a malicious IP address. In this case, the syntax that invokes the script, should be:

  ````bash
  security-assistant.bash <ip-address> Guardian
  security-assistant.bash <ip-address> ModSecurity
  security-assistant.bash <ip-address> ModEvasive
  ````

In this mode the script provides **two action stages** and for every action it  will **send an email** to the administrator(s).

 - First stage: for the first few **'transgressions'** the source *`$IP`* will be **banned for a period of time** equal to the value of `$BAN_TIME`. This mode uses the command `at`.

 - Second stage: when the number of the transgressions from certain `$IP` becomes equal to the value of `$LIMIT`, this IP address will be **banned permanently**.

### Manual mode

This mode accept the following options:

  - `security-assistant.bash <ip-address>` **`--DROP "notes"`** 

    Creates an entry into the file `/var/www-security/iptables-DROP.list` and generates a rule as:

        iptables -A GUARDIAN -s <ip-address> -j DROP

  - `security-assistant.bash <ip-address>` **`--ACCEPT "notes"`** 

    Creates only an entry into the file `/var/www-security/iptables-ACCEPT.list`.

  - `security-assistant.bash <ip-address>` **`--ACCEPT-CHAIN "notes"`**

    Creates an entry into the file `/var/www-security/iptables-ACCEPT.list` and generates a rule as:

        iptables -A GUARDIAN -s <ip-address> -j ACCEPT

### Dependencies

- The script uses `iptables-save.sh` and the `iptables` chain `GUARDIAN`, explained into the next section. It will create and maintain few files within the `$WORK_DIR`:

  - `security-assistant.history` - contains the data for the previous IP's transgressions.
  - `security-assistant.mail` - the content of the last email sent by the script.
  - `iptables-ACCEPT.list` and `iptables-DROP.list`.

- The script needs a minimal configuration to send emails:

    ````bash
    sudo apt install s-nail
    sudo dpkg-reconfigure postfix  # For General type of mail configuration choose Internet Site
    ````

  If there is any configured HTTPS service its [TLS certificate can be used within the Postfix service][5].

- `sudo apt install at` - see [`man at`][6].

### Installation

- Create work directory, let's call it `/var/www-security`. Download **`security-assistant.bash`** and make it executable:

    ````bash
    sudo mkdir /var/www-security
    sudo wget https://raw.githubusercontent.com/pa4080/security-assistant/master/security-assistant.bash -O /var/www-security/security-assistant.bash
    sudo chmod +x /var/www-security/security-assistant.bash
    ````
  Of course if you want you can clone the GitHub repository.

- Make **`security-assistant.bash`** available as custom command:

      sudo ln -s /var/www-security/security-assistant.bash /usr/local/bin/

- Tweak **`security-assistant.bash`**. Change at least the value of the variable `$EMAIL_TO`.

### Check-up

- Represent yourself as `$AGENT` and check whether the Automatic MODE works properly:

      /var/www-security/security-assistant.bash 192.168.1.177 Guardian

  Then check your e-mail, type `iptables -L GUARDIAN -n`, review the files `security-assistant.history` and `security-assistant.mail`. Run the above command 5 times and review the files `iptables-DROP.list` and `iptables-CURRENT.conf`.

- Check whether the Manual MODE works properly - add your localhost to the White List:

      security-assistant.bash 127.0.0.1 --ACCEPT "Server's localhost IP"

  Then check the file `iptables-ACCEPT.list`.

### References

- [**The source of the main idea of this script**][7] | [Simple Denial of Service][8]
- [send email, the minimal required configuration][4]. 
- [How do I set Cron to send emails?](https://askubuntu.com/a/1021086/566421)) 

  [2]: https://github.com/pa4080/security-assistant/blob/master/security-assistant.bash
  [3]: https://stackoverflow.com/a/39248018/6543935
  [4]: https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-postfix-on-ubuntu-16-04
  [5]: https://help.ubuntu.com/lts/serverguide/postfix.html
  [6]: http://manpages.ubuntu.com/manpages/xenial/man1/at.1posix.html
  [7]: https://serverfault.com/a/588334/364207
  [8]: https://flodesign.co.uk/blog/simple-dos-mitigation-using-mod-evasive/