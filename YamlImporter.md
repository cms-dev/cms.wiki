**YamlImporter** (and YamlReimporter) are two tools provided by CMS to ease the import of contests and tasks in the database. In this page we will describe the format supported by these tools.

## Contest

A contest is stored inside a directory, whose name will be the short name of the contest.

The directory will contain a *contest.yaml* file and, for each task, a directory and another YAML file.

*contest.yaml* has to be encoded in UTF-8, and it must contain an associative array with the following values:
* **nome_breve**  
  The short name of the contest, e.g. *"ioi2011"*. It must be same as the name of the directory of the contest.
* **nome**  
  The full name of the contest, e.g. *"23rd International Olympiad in Informatics"*.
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
    The first and last name of the user.
  * **fake**  (optional, defaults to *False*)  
    Whether the user is hidden or not. Hidden users will not appear in the rankings and, if *"block_hidden_users"* is set to true in the configuration file, they won't be able to log in.

* **problemi**  
  The list of short names of the tasks, in the order they will appear in the contest.

## Tasks

Each task needs a file *short_name.yaml* and a directory *short_name*.

*short_name.yaml* should contain the following values:
* **nome_breve**  
  The short name of the task, e.g. *"garden"* or *"crocodile"*. It must be same as the name of the YAML file and the directory of the task.
* **nome**  
  The full name of the task, e.g. *"Tropical Garden"* or *"Crocodile's Underground City"*.
* **timeout** and **memlimit**  
  The time and memory limits for the execution on a single testcase.
* **n_input**  
  The number of testcases.
* **score_type** (optional, defaults to *Sum*)  
  The name of one of the ScoreType modules. You can find them in */cms/grading/scoretypes*.
* **score_parameters** (optional, defaults to *100.0 / n_input*)  
  A JSON-encoded string, describing the parameters used to initialize the ScoreType.
* **risultati**  (optional, defaults to *empty list*)  
  A list containing the indexes of the testcases whose outcome is public (i.e. the user doesn't need to play a token to see it).
* **token_initial**, **token_max**, **token_total**, **token_min_interval**, **token_gen_time** and **token_gen_number** (optional, default to *2*, *10*, *None*, *None*, *30* and *2* respectively)  
  Their meaning is described in the Contest section. These rules don't override the ones specified by the contest but they "cumulate": a token is given, can be played, etc... only if both the per-task and per-contest rules allow it.
