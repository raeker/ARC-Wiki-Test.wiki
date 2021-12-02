

# Advanced Research Computing Technology Services : Ansible managed files for software group



<table>
<thead>
<tr class="header">
<th>crontab</th>
<th>template</th>
<th>clusters</th>
<th>script to run</th>
<th>when</th>
<th>run as</th>
<th>requires files</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>sw_license_tracking</td>
<td>/etc/ansible/roles/software_admin/templates/sw_license_tracking.j2</td>
<td><p>greatlakes</p></td>
<td>sw_license_tracker</td>
<td><p>10:30 am on the 2nd of each month</p>
<p>(30 10 2 * * )</p></td>
<td>swinstaller</td>
<td><p>/usr/local/sbin/*</p>
<ul>
<li>sw_license_tracker</li>
<li>monthly_license_use_report</li>
<li>token_plot_month.R</li>
<li>token_plot_ytd.R</li>
</ul>
<p><br />
</p>
<p>/etc/*</p>
<ul>
<li>catalog.keytab</li>
</ul></td>
</tr>
<tr class="even">
<td>update_sw_catalog</td>
<td>/etc/ansible/roles/software_admin/templates/update_sw_catalog.j2</td>
<td><p>greatlakes</p>
<p>lighthouse</p>
<p><br />
</p>
<p>future(?):</p>
<p>armis2*</p></td>
<td>make_catalog</td>
<td><p>every 14 min</p>
<p>(*/14 * * * )</p></td>
<td>swinstaller</td>
<td><p>/usr/local/sbin/*</p>
<ul>
<li>make_catalog</li>
<li>sw_cataloger</li>
</ul>
<p><br />
</p>
<p>/etc/*</p>
<ul>
<li>catalog.keytab</li>
</ul></td>
</tr>
<tr class="odd">
<td>update_spider_cache</td>
<td><p>/etc/ansible/roles/lmod/tasks/main.yml</p>
<p>- block:<br />
- name: Setup update_spider_cache cron job</p></td>
<td>armis2</td>
<td>update_spider_cache.sh</td>
<td><p>every 1, 16, 31, &amp; 47 min past the hour</p>
<p>(01,16,31,46 * * * *)</p></td>
<td>swinstaller</td>
<td><p>/usr/local/sbin/*</p>
<ul>
<li>update_spider_cache.sh</li>
</ul></td>
</tr>
</tbody>
</table>

</div>

  - If attempting to automate sw\_catalog for armis2, it needs to be
    implemented differently because cannot write to **afs** from armis2.
      - For example, **scp**  to the license server, then another cron
        to copy to **afs** . Create a new account on armis2. 
        Install **scponly** for that one account.  License server would
        have a separate crontab to process the files copied to it and
        then put it into AFS. 
      - Or use **gitlab** or **bitbucket**  as the middle man.  Update
        only twice a day (noon and 6 pm).



  - Software group is primarily responsible for the following
    roles: **lmod**, **license\_server**, and **create\_gres.**
  - Does software group have maintainer role for the **singularity**
    role ![(question)](images/icons/emoticons/help_16.svg)
  - Does software group have maintainer role for the **ood** role
    ![(question)](images/icons/emoticons/help_16.svg)
  - Use the hotfix/ prefix for anything that goes directly from/to
    master and is to be distributed to production nodes now.
  - Use the feature/ prefix for anything that is new and/or not in
    production; these should be from/to the dev (or other) branch.
  - The proper procedure for making changes, getting review, creating
    PR, merging, and distributed to nodes is as follows  
      - checkout and update the master branch of your local ansible
        repository
      - create a new hotfix branch for the change from master
      - make the changes, review with git status and git diff
      - add and commit
      - push the hotfix branch with git push origin
        \<hotfix\_branch\_name\>
      - copy the link to create the PR and make the PR
          - In the PR description you must include which nodes to apply
            this to and when to apply it, e.g., please do this as soon
            as possible, or at your leisure, or by Tue 5:00 PM.
      - slack \#systems that there is a PR waiting and when it should be
        done by.
