# Advanced Research Computing Technology Services : Creating Sensitive Turbo volumes


All Turbo volumes created for the UMRCP are multi-protocol. They will
also include both snapshots and replication. 



The first step in setting up a volume is determining the path:

*/ifs/macc-turbo2/mcomm-adsroot/repl/nfs-mp/FL/NAME*

For the path shown the *FL* would be the first letter in the name of the
volume which it then followed by /*NAME*. For example, if the volume is
named umms-bender you will use umms-bender for *NAME.* The path would
then be - 

*/ifs/macc-turbo2/mcomm-adsroot/repl/nfs-mp/u/umms-bender*



You will need the UID for the owner of the volume. This will be found in
the top section of the UMRCP request:

*Requestor's uid: 114131991*



>You will also need the GID of the MCommunity group for the volume. The MCommunity group will be shown in
the UMCRP request in the section for the Turbo requests:

*mcommunity group: umms-bender-turbo*

To get the GID of the group you run the following command on gl-build:

*get\_ldap\_gid \<mcommunity group name\> *

The entry for *--group=UMROOT\\\\\<GROUP\> * for SMB Share Permissions
will the name of the MCommunity gorup that you got the GID from. 





The requestor on the UMRCP has the option of having the volume mounted on any combination of Armis2 and/or
Globus PHI. For *HOSTS *in the NFS Export command below use these addresses as needed or pull the information from the UMRCP
ticket:

*Armis2 - 141.211.19.0/27,141.211.22.192/27,10.246.1.0/24,10.224.37.0/24*

*Globus PHI - globus-phi-xfer1-stor.arc-ts.umich.edu*

**If no services are checked please use** - macc-turbo2-cli-1.ifs.umich.edu - **as the host**

Armis2 and Globus PHI are the only hosts allowed in the ***mcomm-adsroot***** **zone. All other hosts much go in
the **mcomm-adsroot-krb** zone. Commands for Armis2 and/or Globus PHI are shown in blue. Use the commands needed to cover all hots
requested.  



Use the TDx ticket number of the SRS request for the volume when
creating the NFS export. If the user is only requesting a single Turbo
volume then enter 10T for *SIZE*. If they request more than one volume
then enter the amount that was indicated on the ticket for *SIZ*



Use the following commands in order to provision a sensitive Turbo
volume. You can copy and paste these commands into Isilon and fill in
the parts needed:



**Create Volume Directory:**

*sudo mkdir -m 2770 \<PATH\>*

**Set Share Permissions:**

*sudo chown \<UID\>:\<GID\> \<PATH\>*

***Create NFS Export:***

*isi nfs exports
create --zone=mcomm-adsroot-krb
--security-flavors=krb5p</span> --clients=\<HOSTS\>
--description="TDx\<SRS ticket number\> - UMRCP Sensitive Volume"
--path=\<PATH\>*

**Create NFS Export for Armis2 or for Globus PHI**

*isi nfs exports create
--zone=mcomm-adsroot --security-flavors=unix
--clients=141.211.19.0/27,141.211.22.192/27,10.246.1.0/24,10.224.37.0/24
--description="TDx\<SRS ticket number\> - UMRCP Sensitive Volume"
--path=\<PATH\></span>*

**Create NFS Alias:**

*isi nfs alias create --zone=mcomm-adsroot-krb --name=/\<NAME\>
--path=\<PATH\>*

**Create NFS Alias for Armis2 or Globus PHI**

*isi nfs alias create --zone=mcomm-adsroot --name=/\<NAME\> --path=\<PATH\>

**Create SMB Share:**

*isi smb shares create --zone=mcomm-adsroot --browsable=true
--smb3-encryption-enabled=true
--continuously-available=true --path=\<PATH\> --name=\<NAME\>*

**Create SMB Share Permissions:**

*isi smb shares permission delete --zone=mcomm-adsroot --force
--wellknown=Everyone --share=\<NAME\>*

*isi smb shares permission create --zone=mcomm-adsroot
--group=UMROOT\\\\\<GROUP\> --permission=full --permission-type=allow
--share=\<NAME\>*

**Create SMB File Permissions:**

*sudo chmod \\=a\# 1 group \<GID\> allow
dir\_gen\_all,object\_inherit,container\_inherit \<PATH\> *

*sudo chmod +a user creator\_owner allow
dir\_gen\_all,object\_inherit,container\_inherit,inherit\_only
\<PATH\> *

*sudo chmod -c dacl\_auto\_inherited,dacl\_protected \<PATH\>*

**Create SMB File Permissions for MiWorkspace managed UMRCP volumes** use these
commands INSTEAD of SMB file permissions above</span>  *(MiWorkspace
departments listed here: [List of unit attributes for major schools and
colleges at UM.](List-of-unit-attributes-for-major-schools-and-colleges-at-UM._194150820.html):

*sudo chmod \\=a\# 1 group \<GID\> allow
dir\_gen\_read,dir\_gen\_write,dir\_gen\_execute,std\_delete,object\_inherit,container\_inherit \<PATH\>*</span>

*sudo chmod +a group 'UMROOT\\euc-storage-select-admins' allow
dir\_gen\_all,object\_inherit,container\_inherit \<PATH\>*</span>

*sudo chmod +a user creator\_owner allow
dir\_gen\_all,object\_inherit,container\_inherit,inherit\_only \<PATH\>*</span>

*sudo chmod -c dacl\_auto\_inherited,dacl\_protected \<PATH\>*</span>

**Create Directory Quota:**

*isi quota quotas create --type=directory --container=true
--hard-threshold=\<SIZE\> --include-snapshots=true --path=\<PATH\>*

**Create Snapshot Schedule:**

*isi snapshot schedules create --name=\<NAME\>-daily
--pattern=\<NAME\>-daily\_%Y-%m-%d\_%H-%M --duration=1W
--schedule="Every 1 days at 01:30 AM" --path=\<PATH\>*



Once the above commands are completed a DNS entry will need to be made
for the volume. One for NFS and one for CIFS. This requires logging into
[BlueCat](https://bluecat.umnet.umich.edu/app?service=home). The
*NAME *is the name of the volume:

  - Create an NFS Alias Record (CNAME)

    1.  Zone =turbo.storage.umich.edu
    2.  Name = \<NAME\>
    3.  Host Record = macc-turbo2-krb.p.turbo.storage.umich.edu

  - Create an CIFS Alias Record (CNAME)

    1.  Zone = turbo.storage.umich.edu
    2.  Name = \<NAME\>-win
    3.  Host Record = macc-turbo2-mp.p.turbo.storage.umich.edu

  - Create an Armis2 or Globus PHI Alias Record (CNAME)

    1.  Zone = turbo.storage.umich.edu
    2.  Name = armis2-\<NAME\>
    3.  Host Record = macc-turbo2-nfs.p.turbo.storage.umich.edu



Next is to enter the admin group name for the volume into the [ARC-TS Storage Notifications MCommunity](https://mcommunity.umich.edu/#ARC-TS%20Storage%20Notifications)
group. When you are in the group:

1.  Click on the Members tab
2.  Then click on Add Members
3.  Enter the admin group name into the Members box and then click Save
    Changes at the bottom of the screen. 



The last step is to request the volume to be mounted on a host:

### Creating Autofs Request:

The Autofs Files used to manage the cluster mounts are managed through
git. Thus to modify the autofs files to include a new volume, the file
must be modified through git and submitted as a pull request. 

***These steps operate with the understanding that an Ansible repo clone
has been created by you to work out of. ***

#### Modifying Autofs File Through Git:

    git checkout master
    git pull
    git checkout -b hotfix/[DESCRIPTION]-[TDx #]

Modify Appropriate Autofs File (see [this list](exporting-to-clusters)

#### Submitting Pull Request:

    git commit -a -m "[VERBOSE DESCRIPTION]"
    git push --set-upstream origin hotfix/[DESCRIPTION]-[TDx #]

The git-push command should output a hyperlink that can be used for this
very purpose. Navigate to it in your preferred web browser, and you
should see:

![](attachments/196216145.png)

  - Review the Changes Made to ensure accuracy (Select Diff Tab)
  - Check the "Close \[BRANCH\] after the pull request is merged" box
    (if it is not already)
  - Submit the Pull Request
  - Inform the Systems Team of the pull request, either via Slack or a
    Ticket



Once the PR request has been submitted you should create the local group
on the cluster where the volume is to be mounted:

  - Use ldap to find the GID of the volume: 
      - *get\_ldap\_gid \<mcommunity group name\> *
  - Once you have the GID run the following commands:
      - *sudo /usr/sbin/groupadd -g GID \<mcommunity group name\>*
      - *sudo /usr/arcts/systems/scripts/ansibleSync.sh*
  - After Ansible finishes running you can add the users to the group.
    After you've entered all of the uniqnames run Ansible again:
      - *sudo usermod -aG  \<mcommunity group name\> \<user uniqname\>*
      - *sudo /usr/arcts/systems/scripts/ansibleSync.sh*







#### [Back to UMRCP ticket workflow](umrcp-ticket-workflow)

#### [Back to Support Workflow](Support-Workflow)
