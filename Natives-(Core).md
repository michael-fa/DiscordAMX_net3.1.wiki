[Home](Home) ▸ [Natives](Natives) ▸ **Core**

#### <a name="printc">printc`(msg[])`</a>
>* **Parameters:**
>    * `msg`: The text to print, handled by DiscordAMX first **(printf, print are AMX default ones, use them too!)**
>* **Returns:**
>    * Always 1.

***

#### <a name="SetTimer">SetTimer`(callback[], interval)`</a>
>* **Parameters:**
>    * `callback`: The AMX public function to call when the timer elapsed.
>    * `interval`: The time interval between each calls of `callback`
>* **Returns:**
>    * the ID of the timer created, as integer - starting with 1 | Returns 0 if failure.

***

#### <a name="KillTimer">KillTimer`(timerid)`</a>
>* **Parameters:**
>    * `timerid`: The timer id, as integer.
>* **Returns:**
>    * 1 when timer found. 0 if not.