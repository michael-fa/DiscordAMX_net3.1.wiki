[Home](Home) ▸ [Console-Commands](Console-Commands)

#### <a name="exit">exit</a>
>* **Parameters:**
>    None.
>* **Description:**
>    * Closes the console/program safely and softly.

***

#### <a name="help">help</a>
>* **Parameters:**
>    None.
>* **Description:**
>    * Prints all commands to console.

***

#### <a name="loadscript">loadscript `scriptfile[]`</a>
>* **Parameters:**
>    * `scriptfile`: The script's amx file **without the `.amx` ending.**
>* **Description:**
>    * Loads a new script via console.

***

#### <a name="callpub">callpub `script_file[] public[]`</a>
>* **Parameters:**
>    * `script_file[]`: The script's amx file **without the `.amx` ending.**
>    * `public[]`: The public function's name.
>* **Description:**
>    * This calls a public function inside a script, no custom args supported for now.

***

#### <a name="unloadscript">unloadscript `scriptfile[]`</a>
>* **Parameters:**
>    * `scriptfile`: The script's amx file **without the `.amx` ending.**
>* **Description:**
>    * Unloads a new script via console.

***

#### <a name="reloadscript">reloadscript `scriptfile[]`</a>
>* **Parameters:**
>    * `scriptfile`: The script's amx file **without the `.amx` ending** to reload.
>* **Description:**
>    * Reloads script via console.

***

#### <a name="reloadall">reloadall</a>
>* **Parameters:**
>    None.
>* **Description:**
>    * Reloads all scripts including the main.amx!

***

#### <a name="guilds">guilds</a>
>* **Parameters:**
>    None.
>* **Description:**
>    * Prints all guilds to console including information about them.

***

#### <a name="banuser">banuser</a>
>* **Parameters:**
>    * `userid`: The user's discord 17-18 digit id!**
>* **Description:**
>    * Ban the users from all interaction (internal) blocking him.
>    * The users ID will be put inside the bans.txt in the DiscordAMX main directory.
>    * Manually removing/adding users is possible.

***

#### <a name="banuser">unbanuser</a>
>* **Parameters:**
>    * `userid`: The user's discord 17-18 digit id!**
>* **Description:**
>    * Allows all interaction for the user, removing him from the ban.txt list.
