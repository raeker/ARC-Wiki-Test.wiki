Ansible managed files for software group ]{#title-text} {#title-heading .pagetitle}
===========================================================================================================

{.table-wrap} need to format this properly

+---------+---------+---------+---------+---------+---------+---------+
| crontab | t       | c       | script  | when    | run as  | r       |
|         | emplate | lusters | to run  |         |         | equires |
|         |         |         |         |         |         | files   |
+=========+=========+=========+=========+=========+=========+=========+
| sw\_lic | /etc/a  | gre     | sw\_li  | 10:30   | swin    | /usr    |
| ense\_t | nsible/ | atlakes | cense\_ | am on   | staller | /local/ |
| racking | roles/s |         | tracker | the 2nd |         | sbin/\* |
|         | oftware |         |         | of each |         |         |
|         | \_admin |         |         | month   |         | -       |
|         | /templa |         |         |         |         |  sw\_li |
|         | tes/sw\ |         |         | (30 10  |         | cense\_ |
|         | _licens |         |         | 2 \* \* |         | tracker |
|         | e\_trac |         |         | )       |         | -   m   |
|         | king.j2 |         |         |         |         | onthly\ |
|         |         |         |         |         |         | _licens |
|         |         |         |         |         |         | e\_use\ |
|         |         |         |         |         |         | _report |
|         |         |         |         |         |         | -       |
|         |         |         |         |         |         |  token\ |
|         |         |         |         |         |         | _plot\_ |
|         |         |         |         |         |         | month.R |
|         |         |         |         |         |         | -       |
|         |         |         |         |         |         |    toke |
|         |         |         |         |         |         | n\_plot |
|         |         |         |         |         |         | \_ytd.R |
|         |         |         |         |         |         |         |
|         |         |         |         |         |         | \       |
|         |         |         |         |         |         |         |
|         |         |         |         |         |         | /etc/\* |
|         |         |         |         |         |         |         |
|         |         |         |         |         |         | -       |
|         |         |         |         |         |         | catalog |
|         |         |         |         |         |         | .keytab |
+---------+---------+---------+---------+---------+---------+---------+
| updat   | /etc    | gre     | make\_  | every   | swin    | /usr    |
| e\_sw\_ | /ansibl | atlakes | catalog | 14 min  | staller | /local/ |
| catalog | e/roles |         |         |         |         | sbin/\* |
|         | /softwa | lig     |         | (\*/14  |         |         |
|         | re\_adm | hthouse |         | \* \*   |         | -       |
|         | in/temp |         |         | \* )    |         |  make\_ |
|         | lates/u | \       |         |         |         | catalog |
|         | pdate\_ |         |         |         |         | -       |
|         | sw\_cat | fut     |         |         |         |  sw\_ca |
|         | alog.j2 | ure(?): |         |         |         | taloger |
|         |         |         |         |         |         |         |
|         |         | a       |         |         |         | \       |
|         |         | rmis2\* |         |         |         |         |
|         |         |         |         |         |         | /etc/\* |
|         |         |         |         |         |         |         |
|         |         |         |         |         |         | -       |
|         |         |         |         |         |         | catalog |
|         |         |         |         |         |         | .keytab |
+---------+---------+---------+---------+---------+---------+---------+
| update\ | /et     | armis2  | upd     | every   | swin    | /usr    |
| _spider | c/ansib |         | ate\_sp | 1, 16,  | staller | /local/ |
| \_cache | le/role |         | ider\_c | 31, &   |         | sbin/\* |
|         | s/lmod/ |         | ache.sh | 47 min  |         |         |
|         | tasks/m |         |         | past    |         | -   upd |
|         | ain.yml |         |         | the     |         | ate\_sp |
|         |         |         |         | hour    |         | ider\_c |
|         | \-      |         |         |         |         | ache.sh |
|         | block:\ |         |         | (01,1   |         |         |
|         | - name: |         |         | 6,31,46 |         |         |
|         | Setup   |         |         | \* \*   |         |         |
|         | update\ |         |         | \* \*)  |         |         |
|         | _spider |         |         |         |         |         |
|         | \_cache |         |         |         |         |         |
|         | cron    |         |         |         |         |         |
|         | job     |         |         |         |         |         |
+---------+---------+---------+---------+---------+---------+---------+
:::

-   If attempting to automate sw\_catalog for armis2, it needs to be
    implemented differently because cannot write to **afs** from armis2.
    -   For example, **scp**  to the license server, then another cron
        to copy to **afs** . Create a new account on armis2. 
        Install **scponly** for that one account.  License server would
        have a separate crontab to process the files copied to it and
        then put it into AFS. 
    -   Or use **gitlab** or **bitbucket**  as the middle man.  Update
        only twice a day (noon and 6 pm).



-   Software group is primarily responsible for the following
    roles: **lmod**, **license\_server**, and **create\_gres.**
-   Does software group have maintainer role for the **singularity**
    role ![(question)](images/icons/emoticons/help_16.svg){.emoticon
    .emoticon-question}
-   Does software group have maintainer role for the **ood** role
    ![(question)](images/icons/emoticons/help_16.svg){.emoticon
    .emoticon-question}
-   Use the hotfix/ prefix for anything that goes directly from/to
    master and is to be distributed to production nodes now.
-   Use the feature/ prefix for anything that is new and/or not in
    production; these should be from/to the dev (or other) branch.
-   The proper procedure for making changes, getting review, creating
    PR, merging, and distributed to nodes is as follows\
    -   checkout and update the master branch of your local ansible
        repository
    -   create a new hotfix branch for the change from master
    -   make the changes, review with git status and git diff
    -   add and commit
    -   push the hotfix branch with git push origin
        \<hotfix\_branch\_name\>
    -   copy the link to create the PR and make the PR
        -   In the PR description you must include which nodes to apply
            this to and when to apply it, e.g., please do this as soon
            as possible, or at your leisure, or by Tue 5:00 PM.
    -   slack \#systems that there is a PR waiting and when it should be
        done by.
