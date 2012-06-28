**YamlImporter** (and YamlReimporter) are two tools provided by CMS to ease the import of contests and tasks in the database. In this page we will describe the format supported by these tools.

## Contest

A contest is stored inside a directory, whose name will be the short name of the contest.

The directory will contain a *contest.yaml* file and, for each task, a directory and another YAML file.

*contest.yaml* has to be encoded in UTF-8, and it must contain an associative array with the following values:
* **nome**  
  The full name of the contest, e.g. *"23rd International Olympiad in Informatics"*.
* **nome_breve**  
  The short name of the contest, e.g. *"ioi2011"*. It must be same as the name of the directory of the contest.
* **token_initial** (optional, defaults to *10000*)  
  The initial number of tokens available, or *None* to completely disable the tokens.
* **token_max** (optional, defaults to *None*)  
  The maximum number in any given time, or *None* to not enforce this limitation.
* **token_total** (optional, defaults to *None*)  
  The maximum number that can be used in the whole contest, or *None* to not enforce this limitation.
* **token_min_interval** (optional, defaults to *None*)  
  The minimum interval in seconds between two uses of a token, or *None* to not enforce this limitation.
* **token_gen_time** (optional, defaults to *None*) and **token_gen_number** (optional, defaults to None)  
  Every *token_gen_time* minutes from the beginning of the contest we generate *token_gen_number* tokens for each user, or we don't if either is *None*.
* **inizio** and **fine** (optional, default to *0*)  
  The UNIX timestamp of the begin and the end of the contest.

* **utenti**  
  The list of users of the contest.
  * **username** and **password**  
    The credentials to log in the ContestWebServer.
  * **ip** (optional, defaults to *0.0.0.0*)  
    The IP address from which the user is expected to log in. A value of *0.0.0.0* means there's no specific IP address assigned to the user.  
    If *"ip_lock"* is set to *true* in the configuration file, a log in attempt from a different IP address will be ignored.
  * **nome** and **cognome** (optional, default to *empty string* and *username* respectively)  
    The (human readable) first and last name of the user.
  * **fake**  (optional, defaults to *False*)  
    Whether the user is hidden or not. Hidden users will not appear in the rankings and, if *"block_hidden_users"* is set to true in the configuration file, they won't be able to log in.

* **problemi**  
  The list of short names of the tasks, in the order they will appear in the contest.
