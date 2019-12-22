## git_data_collector.sh
This shell script is used to acquire various data from a cloned repository. You can use this .sh file by copying the the scripts_v2 folder to the repository that you cloned.  
Note that to use this you must have Git Bash or someting equivalent

scripts folder is the older version and should not be used.

You can use the following commands as follows: **./git_data_collector "command"**  
Some of these commands have the same name as the Git Bash for simplicity.
* -h: prints this list
* -log: This command will generate a file called final_dump.txt. This text file contains information such as: commit hash, commit date, committer, author, and files changed in that commit. Every commit is separated by '#'s and this file is easily readable. This file is later used by our java app to visualise the data using a matrix.
* --no-merges: This command disregards any merging done in the commit history. **If you do not want to see any merges, use this command before using other commands. Ex: ./git_data_collector -no--merges -log**
* --after="date": Filters the commits to show only the ones after the specified data. **Use is instead of -log**
* --before="date": just like --after command
* --before and --after can be used together
* -fe: creates a text file which has all the file extensions (java, c, etc.) used in the cloned repository. **Must be used alone and after the final_dump.txt file has been created**
* -filter "args": filters the final_dump.txt and creates a new file which includes only the specified file types.  
Ex: "./git_data_collector -fe .c .java" the created text file will only contain the commits in which c, java, or both files were committed. **Must be used alone and after the final_dump.txt file has been created**
* -fct: creates a .csv file using final_dump.txt in which the csv file contains files which are changed together in a commit such that, in that commit more than two files were committed. **Must be used alone and after the final_dump.txt file has been created**

**_Please note that the last three commands are used by our visualization tool and for that reason it may not make sense to use it outside of the visualization tool._**

## GitHubDataVisualizer  
__TODO__