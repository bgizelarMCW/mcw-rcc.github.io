# Scratch Workspaces

<!-- JULY 2027 WIPE NOTICE: remove after scratch is rebuilt -->
!!! danger "All of /scratch is erased on Tuesday, July 13, 2027"
    On April 13, 2027 every lab moves to workspaces. On July 13, 2027 every file on /scratch is deleted, including moved folders and any new workspaces, while the scratch file system is rebuilt. Copy what you need to /group or another location of your choice before July 13, 2027.

    New workspaces end by July 12, so in the last {{ ws_max_days }} days or so before the erase you get fewer days than usual. The folder your lab's files were moved into lasts until the erase, so you do not need to extend it.
<!-- END JULY 2027 WIPE NOTICE -->

Scratch storage is fast, temporary space for running jobs. We organize it into **workspaces**. A workspace is a folder with an expiration date. You create one for a job or analysis, run your jobs in it, copy your results to group storage, and release it when you are done. Expired workspaces are cleaned up automatically, which keeps scratch available for everyone.

Your lab's scratch space is `/scratch/g/pi_netid`, where `pi_netid` is your PI's MCW username. You do not save files directly in that folder. You create a workspace inside it and work there.

RCC will move all labs to workspaces on April 13, 2027. You will get an email when your lab is moved. Until then, keep using your lab's folder as you do today.

## How Workspaces Work

- A workspace lasts up to {{ ws_max_days }} days. If you don't choose, you get {{ ws_max_days }}.
- {{ ws_extend_rule }} For a {{ ws_max_days }}-day workspace, that is day {{ ws_extend_day }}. See [When You Can Extend](#when-you-can-extend).
- Your lab can read and write your workspace by default, including new files that you or your jobs create in it. Files you bring in can be different, see [File Permissions in a Workspace](#file-permissions-in-a-workspace). You can also make a workspace private.
- Reminder emails are on by default. They start 7 days before a workspace expires.
- After a workspace expires or is released, you have a 14-day grace period to restore it. After that it is permanently deleted. Data in the grace period still counts against your lab's scratch quota.

!!! warning "Scratch is not long-term storage"
    Workspaces are for jobs. Copy results you want to keep to your [group storage](rcc-storage.md#group) before the workspace expires. Group storage is protected by snapshots and replication. Scratch is not.

## Using Workspaces in Jobs

A typical workflow looks like this. Run these commands on a login node.

1. Create a workspace:

    ```bash
    ws_allocate myproject
    ```

2. Copy your input data into it. `ws_find` prints the path of a workspace, so you don't have to type it:

    ```bash
    cp -r /group/pi_netid/work/inputs "$(ws_find myproject)"/
    ```

3. In your job script, change to the workspace before the job's commands:

    ```bash
    W=$(ws_find -F lab_pi_netid myproject) || exit 1
    cd "$W" || exit 1
    ```

    Replace `pi_netid` with your PI's username, so `lab_jsmith` if your PI is `jsmith`. Keep the two lines: if a name is wrong, the job stops. With `cd "$(ws_find ...)"` on one line, a wrong name does not stop it, and the job runs in the folder you submitted from.

    Then submit the job as usual with `sbatch job.slurm`.

4. When the job is done, copy the results you want to keep to group storage:

    ```bash
    mkdir -p /group/pi_netid/work/myproject
    cp -rL "$(ws_find myproject)"/results /group/pi_netid/work/myproject/
    ```

    Use a separate folder for each project. If you copy two `results` folders to the same place, files with the same name are replaced without a warning.

    The `L` matters. It copies the real file when something in the folder is only a shortcut. See [Check for Shortcuts Before You Delete](#check-for-shortcuts-before-you-delete).

5. Release the workspace when you no longer need it:

    ```bash
    ws_release myproject
    ```

!!! warning "Your workspace must last longer than your job"
    An expired workspace is removed even if a job is still using it, and the scheduler does not check this for you. See [Job Time Limits and Workspace Expiration](../cluster/jobs/running-jobs.md#job-time-limits-and-workspace-expiration).

A few tips:

- Give a new workspace enough days for all the jobs you plan to run in it, including time waiting in the queue.
- Before a long job, check how many days are left with `ws_list` or in the dashboard.

See [Using Data in a Job](../cluster/jobs/storage-job.md) for more.

## Check for Shortcuts Before You Delete

Some files on the cluster are not real files. They are shortcuts that point to a file somewhere else, like a shortcut on a Windows desktop. On Linux they are called **symbolic links**, **symlinks**, or just links. You may have them without knowing: some tools, such as Nextflow, can fill a `results` folder with links to files in their `work` folder.

A link opens like a normal file, so everything looks fine. But if you copy only the link and then delete the original, **your data is gone**.

1. Look for links in the folder you want to copy:

    ```bash
    find /scratch/g/pi_netid/netid-myproject/results -type l
    ```

    If it prints nothing, there are no links, and any way of copying is fine. If it prints file names, those are links. To see where they point, run `ls -l` on one. The arrow shows the real file:

    ```text
    sample1.bam -> /scratch/g/pi_netid/netid-myproject/work/a1/b2c3/sample1.bam
    ```

2. Copy the real files, not the links:

    | How you copy              | What happens to links                             | What to do                          |
    |---------------------------|---------------------------------------------------|-------------------------------------|
    | `cp -r`                   | Copies only the link                              | Use `cp -rL`                        |
    | `rsync -a`, `rsync -avz`  | Copies only the link                              | Add `L`: `rsync -aL`, `rsync -avzL` |
    | Globus                    | Skips links in folders, with no error or warning  | Copy those files with `cp -rL`      |

3. Check the copy before you delete anything. Run the same `find` command on the new folder. It should print nothing. Then open a few files.

!!! note "Copies can be bigger than you expect"
    With `L`, everything a link points to is copied in full. If a link points to a large shared dataset, you get your own copy of it. If you see `No such file or directory` during the copy, that link points to a file that is not there anymore. If your lab's folder was just moved, the file may be in the new folder: look for it under `/scratch/g/pi_netid/pi_netid-migrated`. See [Repair Shortcuts After the Move](#repair-shortcuts-after-the-move).

### Repair Shortcuts After the Move

When RCC moves your lab's folder, shortcuts that contain the old full path stop working. This is common in Nextflow `results` folders. The files are still there, one level down. To list the shortcuts that broke:

```bash
cd /scratch/g/pi_netid/pi_netid-migrated/myproject
find . -xtype l
```

To point them to the new place, replace `pi_netid` in the first line and run:

```bash
lab=pi_netid
find . -xtype l -lname "/scratch/g/$lab/*" ! -lname "/scratch/g/$lab/$lab-migrated/*" | while IFS= read -r f; do
  t=$(readlink "$f"); ln -sfn "/scratch/g/$lab/$lab-migrated/${t#/scratch/g/$lab/}" "$f"
done
find . -xtype l
```

The last command shows what is still broken. Links into another lab's old folder need the same steps with `lab=` set to that lab. For anything else on the list, the original file was already missing. Then copy your results with `cp -rL`.

## File Permissions in a Workspace

Files you create in a workspace can be changed by your whole lab, without `chmod`. Files you **bring in** can keep the permissions they had, depending on how you copy them:

| How the file gets there                           | Can your lab change it?                |
|---------------------------------------------------|----------------------------------------|
| Made by you, a program, or a job in the workspace | Yes                                    |
| `cp`, `cp -r`                                     | Yes                                    |
| `cp -p`, `cp -a`, `mv`, `rsync`                   | Only if they could change the original |

To copy a folder with `rsync` so your lab can change the files:

```bash
rsync -a --chmod=ug+rwX,o-rwx /group/pi_netid/work/inputs/ "$(ws_find myproject)"/inputs/
```

!!! warning "`rsync -a` can open your workspace to everyone"
    `rsync -a folder/ workspace/` also copies the permissions of `folder` to the workspace itself. If everyone could read the folder, anyone with an RCC account who has the path can now read your workspace. The dashboard then shows **open to everyone** next to **Lab access**. The options above prevent it. To close a workspace again and let your lab write in it:

    ```bash
    chmod ug+rwx,o-rwx "$(ws_find myproject)"
    ```

To let people outside your lab in, [share the workspace](#share-a-workspace) with them instead.

## Workspace Dashboard in Open OnDemand

You can also manage workspaces in your web browser with the **Workspace Dashboard**. It runs the same `ws_*` commands for you, so the rules are the same, and you can mix the two. A workspace you create in the dashboard shows up in `ws_list`, and the other way around. Each task below has a **Dashboard** tab and a **Command line** tab.

[Open the Workspace Dashboard](https://ondemand.rcc.mcw.edu/pun/sys/workspace-dashboard){ .md-button .md-button--primary target="_blank" rel="noopener" }

You can also log in to [Open OnDemand](https://ondemand.rcc.mcw.edu){:target="_blank"} and select **Workspaces > Workspace Dashboard** in the top menu, or click its tile on the front page.

![Workspace Dashboard, My workspaces tab](../_static/img/wsd-overview.png){ width="400" }

Each workspace is shown as a card with its path, expiration date, and days left. As you fill in a form, the dashboard shows the matching command, such as `ws_allocate -F lab_jsmith -d 30 -n rnaseq`, so you can copy it into your job scripts.

If you belong to more than one lab, click the lab's name above the tabs to switch to it. If one of your labs does not use workspaces yet, the dashboard says so. Open that lab's `/scratch/g/pi_netid` folder from the **Files** menu instead.

| Tab              | What it shows                                                                                   |
|------------------|-------------------------------------------------------------------------------------------------|
| My workspaces    | Your own workspaces in this lab, the ones that expire first at the top                          |
| Lab workspaces   | Workspaces of other members of your lab that you can see                                        |
| Shared with me   | Workspaces that people outside your lab shared with you or with a group you're in               |
| Recently expired | Your expired or released workspaces that you can still restore. PIs also see their lab members' |

??? info "Reading a workspace card"
    - **Days left**, top right, changes color as the workspace gets closer to expiring: green while more than half of its time is left, yellow from the halfway point, and red in the last quarter. In the last 3 days it is never green, and on the last day it is always red and counts hours. Hover over it to see the exact time.
    - **The path**, such as `/scratch/g/jsmith/netid-rnaseq`, is the folder to use in your job scripts. Click **Copy** to copy it.
    - **Expires**, **Created**, and **Extensions left** are the same values `ws_list` shows.
    - **Lab access** is *Read and write* (the default), *Read only*, or *No access* (private). **open to everyone** next to it means anyone with an RCC account who has the path can read the workspace. See [File Permissions in a Workspace](#file-permissions-in-a-workspace).
    - **Shared with** lists people and groups outside your lab that you shared it with.
    - **Reminder emails** shows whether you get reminders, with a **Turn off** or **Turn on** link.
    - **Open in Files** and **Open in Terminal** open the workspace in OnDemand. **Extend...**, **Share...**, and **Release...** are described below.

## Create a Workspace

=== "Dashboard"

    1. Click **+ New workspace**.
    2. Type a **Name**, such as `rnaseq-run2`. Use letters, numbers, dots, dashes, and underscores.
    3. Choose **How many days**, up to {{ ws_max_days }}.
    4. Leave **Let my lab read and write it** ticked, or untick it to keep the workspace private.
    5. Leave **Email me before it expires** ticked to get reminder emails, or untick it.
    6. Optional: add a **Note** to remind you what the workspace is for.
    7. Click **Create workspace**.

    ![New workspace form](../_static/img/wsd-new.png){ width="320" }

=== "Command line"

    To create a workspace:

    ```bash
    ws_allocate myproject
    ```

    It prints the path of your new workspace, such as `/scratch/g/pi_netid/netid-myproject`, where `netid` is your MCW username. Use this path in your job scripts.

    To choose a shorter lifetime, add the number of days. More than {{ ws_max_days }} gives you {{ ws_max_days }}:

    ```bash
    ws_allocate myproject 14
    ```

    To keep a workspace private instead of shared with your lab:

    ```bash
    ws_allocate --private myproject
    ```

    If you belong to more than one lab, add your lab with `-F lab_pi_netid`. See [If You Belong to More Than One Lab](#if-you-belong-to-more-than-one-lab).

## List Your Workspaces

The dashboard shows your workspaces as cards. On the command line, run:

```bash
ws_list
```

```text
Id: myproject
    workspace directory  : /scratch/g/pi_netid/netid-myproject
    remaining time       : 29 days, 5 hours
    creation time        : Mon Nov 23 20:40:48 2026
    expiration time      : Wed Dec 23 20:40:48 2026
    group                : sg-pi_netid
    filesystem name      : lab_pi_netid
    available extensions : 1
```

`ws_list` shows only your own workspaces. `ws_list -g` shows the ones your whole lab can use, including the folder RCC moved your lab's files into. It leaves out private workspaces, also your own.

`filesystem name` is your lab. `available extensions` is 1 until you extend the workspace, then 0.

!!! note "Workspace name and folder name"
    The name of this workspace is `myproject`. Its folder is called `netid-myproject`, because your username is added in front. When you extend, share, or release a workspace, use the name, `myproject`.

## Extend a Workspace

Each workspace can be extended once. The new expiration date is the number of days you ask for, up to {{ ws_max_days }}, counted from today. Once **Extensions left** (or `available extensions`) shows 0, copy what you need to [group storage](rcc-storage.md#group) before the workspace expires, or create a new one.

Anyone in your lab can extend a workspace that is shared with the lab read and write, which helps when the owner is away.

=== "Dashboard"

    The **Extend** button on the card tells you where you stand:

    - **Extend...** (green) means you can extend now.
    - **Extend from Jan 9** (grey) means it is too early. Come back on that date.
    - **No extensions left** (grey) means it was already extended.

    To extend, click **Extend...**, choose the new time left, and click **Extend**. To extend a lab member's workspace, find it on the **Lab workspaces** tab.

    ![Extend form](../_static/img/wsd-extend.png){ width="300" }

=== "Command line"

    To extend a workspace to {{ ws_max_days }} days from today:

    ```bash
    ws_extend myproject {{ ws_max_days }}
    ```

    If you ask for fewer days than remain, the workspace is shortened after you confirm, and your extension is not used.

    `ws_extend` only works on your own workspaces. To extend a lab member's workspace, use `ws_allocate -x` with the owner's username:

    ```bash
    ws_allocate -x -F lab_pi_netid -u jdoe myproject {{ ws_max_days }}
    ```

### When You Can Extend

{{ ws_extend_rule }} The lifetime counts from when you created the workspace to its expiration date.

| Workspace lifetime     | You can extend from     |
|------------------------|-------------------------|
| {{ ws_max_days }} days | day {{ ws_extend_day }} |
| 20 days                | day 13                  |
| 14 days                | day 7                   |
| 7 days or less         | right away              |

If you try too early, nothing changes and your extension is not used. The dashboard shows the first date on the **Extend** button. On the command line, the message tells you:

```text
error: workspace can not be extended yet, 75% of its current duration has to be elapsed first, or less than 7 days must remain.
error: you can extend it on or after Wed Dec 30 20:01:38 2026 (in 33 days).
error: workspace was not extended and no extension was used.
```

## Get an Expiration Reminder

Reminder emails are on by default. Starting 7 days before a workspace expires, you get one every night at your MCW email address until it expires or you extend it. The email has a link that opens the workspace in the dashboard, plus the commands to extend it or stop the reminders. Changing reminders never uses your extension or changes the expiration date.

=== "Dashboard"

    Use the **Reminder emails** line on the card. **On, from Dec 7** means the emails start on that date. **Off** means you don't get them. Click **Turn off** or **Turn on** to change it. You can only change reminders on your own workspaces.

    ![A workspace card with the Reminder emails line](../_static/img/wsd-reminder.png){ width="300" }

=== "Command line"

    To create a workspace without reminders:

    ```bash
    ws_allocate --no-reminder myproject
    ```

    To start reminders 3 days before expiration, or send them to another address:

    ```bash
    ws_allocate -r 3 -m username@mcw.edu myproject
    ```

    To change an existing workspace, add `-x`:

    ```bash
    ws_allocate -x --no-reminder myproject    # turn reminders off
    ws_allocate -x -r 7 myproject             # turn them back on
    ```

    `ws_list -v myproject` shows `reminder: off`, or the date reminders start.

## Share a Workspace

Your lab can already use your workspace, unless you made it private. To give people or groups **outside your lab** access, share it. Only the owner can share a workspace.

- **Read only** lets them open and copy your files. **Read and write** also lets them create, change, and delete files.
- They need an [RCC account](../cluster/accounts.md). An MCW username alone is not enough.
- Files you add later are shared automatically. Sharing ends when the workspace expires or is released.

=== "Dashboard"

    1. Click **Share...** on the card.
    2. Choose **A person** or **A group**, and type their MCW username, such as `rkumar`, or a group, such as `sg-mlee`.
    3. Choose **Read only** or **Read and write**, and click **Share**.
    4. Send them the path from the **Send this path** box.

    ![Share page after sharing with rkumar](../_static/img/wsd-share.png){ width="400" }

=== "Command line"

    Use the workspace name (`myproject`), not the folder name. `jdoe` is the other person's MCW username.

    | Task                               | Command                                         |
    |------------------------------------|-------------------------------------------------|
    | Share read only with a user        | `ws_share share myproject jdoe`                 |
    | Share read and write with a user   | `ws_share --readwrite share myproject jdoe`     |
    | Share with a group                 | `ws_share sharegroup myproject sg-otherlab`     |
    | See who you shared with            | `ws_share list myproject`                       |
    | Stop sharing with a user           | `ws_share unshare myproject jdoe`               |
    | Stop sharing with a group          | `ws_share unsharegroup myproject sg-otherlab`   |
    | Stop sharing with everyone         | `ws_share unshare-all myproject`                |
    | Check that sharing is set up       | `ws_share check myproject`                      |

    Then send them the full path from `ws_list`, such as `/scratch/g/pi_netid/netid-myproject`.

!!! warning "Always send the full path"
    People outside your lab cannot browse your lab's `/scratch/g/pi_netid` folder, so they need the exact path. They can `cd` straight into it, or open it in Files.

### Share With Another Lab

Share with that lab's group: `sg-` followed by the PI's MCW username, such as `sg-mlee`. Groups with more than 100 members cannot be used.

### Change or Remove Access

To switch someone between read only and read and write, share with them again and choose the other access. To remove access, click **Share...** and then **Remove** next to the person or group, or **Remove everyone**. On the command line, use `unshare`, `unsharegroup`, or `unshare-all` from the table above. Your lab keeps its access.

!!! note "Files written by others count against your lab's quota"
    Files that people you shared with create in your workspace count against your lab's scratch quota, but they own them. If you see `Operation not permitted` on some files after you stop sharing, those files belong to someone else. Contact <help-rcc@mcw.edu> if you need them changed.

### Shared With Me

The **Shared with me** tab lists workspaces that people outside your lab shared with you. It is updated every 10 minutes. You don't have to wait: open the path the owner sent you in **Files**, or `cd` to it.

![Shared with me tab](../_static/img/wsd-shared-with-me.png){ width="400" }

## Release a Workspace

Release a workspace when you are done with it. The data is kept for the 14-day grace period in case you need it back, then it is permanently deleted. The 14 days start when you release it.

=== "Dashboard"

    Click **Release...** on the card, type the workspace name to confirm, and click **Release**. You can restore it from the **Recently expired** tab.

    ![Release form with Also delete all files now ticked](../_static/img/wsd-release.png){ width="300" }

=== "Command line"

    ```bash
    ws_release myproject
    ```

!!! danger "Need the space back right now?"
    You can delete the files when you release, to free your lab's quota right away. They **cannot be restored**, not by you and not by RCC staff.

    - **Dashboard:** tick **Also delete all files now**, then **I understand the files can not be recovered**.
    - **Command line:** `ws_release --delete-data myproject`. You get 5 seconds to press Ctrl-C to cancel.

## Restore a Workspace

If you released a workspace by mistake, or one expired and you still need the data, you can restore it yourself within the 14-day grace period. The files are put in a folder inside a workspace you choose, such as `/scratch/g/pi_netid/netid-restored/netid-myproject-1795570887`. Move or copy them from there. Shortcuts (symbolic links) that contain the old full path stop working after a restore, because the files are in a new place.

=== "Dashboard"

    1. Open the **Recently expired** tab. **Restorable until** shows the last day you can restore each one.
    2. Click **Restore...** next to the workspace.
    3. Choose **Into a new workspace named** and type a name, or **Into my existing workspace** and pick one.
    4. Click **Restore**.

    ![Restore form](../_static/img/wsd-restore.png){ width="300" }

=== "Command line"

    1. List the workspaces you can restore:

        ```bash
        ws_restore -l
        ```

        ```text
        netid-myproject-1795570887
                unavailable since : Tue Nov 24 19:41:27 2026
                restorable until  : Tue Dec  8 19:41:27 2026 (13 days, 23 hours)
                in filesystem     : lab_pi_netid
        ```

        The first line is the name to use. It is your workspace name with a number added, not the name from `ws_list`.

    2. Create a new workspace for the data:

        ```bash
        ws_allocate restored
        ```

    3. Restore into it:

        ```bash
        ws_restore netid-myproject-1795570887 restored
        ```

        You are asked a quick question to check you are a person. Type the number of the right answer and press Enter. When it finishes, you see `restore successful`.

## If You Belong to More Than One Lab

Add `-F lab_pi_netid` to say which lab you mean. For example, if your PI's username is `jsmith`, use `-F lab_jsmith`. `ws_allocate` requires it: if you leave it out, it lists your labs and shows a command you can copy. With the other commands you need it when both labs have a workspace with that name. They stop and ask for it instead of guessing.

To see your labs, run `ws_list -l`. If you see a `lab_donotuse` entry, ignore it. It is not a lab.

## Quick Reference

| Task                     | Command                                 | If you are in more than one lab                         |
|--------------------------|-----------------------------------------|---------------------------------------------------------|
| Create a workspace       | `ws_allocate myproject`                 | `ws_allocate -F lab_pi_netid myproject`                 |
| List your workspaces     | `ws_list`                               | `ws_list -F lab_pi_netid`                               |
| Find a workspace's path  | `ws_find myproject`                     | `ws_find -F lab_pi_netid myproject`                     |
| Extend a workspace       | `ws_extend myproject {{ ws_max_days }}` | `ws_extend -F lab_pi_netid myproject {{ ws_max_days }}` |
| Share a workspace        | `ws_share share myproject jdoe`         | `ws_share share -F lab_pi_netid myproject jdoe`         |
| Release a workspace      | `ws_release myproject`                  | `ws_release -F lab_pi_netid myproject`                  |
| See what can be restored | `ws_restore -l`                         | `ws_restore -l` (shows all your labs)                   |
| Restore a workspace      | `ws_restore old_name new_name`          | Same command. Create the new one with `-F`              |

## When a Lab's Account Is Disabled

When a PI leaves MCW or a lab's RCC account is closed, the lab's workspaces are not deleted right away:

1. **No new workspaces.** `ws_allocate` says the lab `is being retired`, and the dashboard shows a banner instead of the **New workspace** button.
2. **Existing workspaces keep working.** Lab members can still use, extend, share, release, and restore them, with the usual limits.
3. **An email from RCC.** The PI gets a list of all the lab's workspaces, and each member gets a list of their own, with the dates each will be deleted. Reply to the email to open a ticket.
4. **Deletion.** Each workspace expires on its own date and goes through the 14-day grace period. After the last one is gone, `/scratch/g/pi_netid` becomes read-only.

Before those dates, copy what you need to your own lab's [group storage](rcc-storage.md#group), or ask the PI or RCC where the data should go. Contact RCC if a lab was disabled by mistake.

## Troubleshooting

### Dashboard

| Problem                                                   | What to do                                                                                                 |
|-----------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| The **Workspaces** menu or tile is missing                | Reload the page. If it is still missing, log out of OnDemand and log back in.                              |
| "None of your labs use workspaces yet"                    | Use `/scratch/g/pi_netid` from **Files** until your lab moves on April 13, 2027.                           |
| "This page had expired, so nothing was changed"           | The page was open a long time. Try again.                                                                  |
| A workspace shared with you is not under Shared with me   | The list is updated every 10 minutes. Open the path the owner sent you in **Files** in the meantime.       |
| Something else went wrong                                 | The red message box shows the error and the command line equivalent. Email <help-rcc@mcw.edu> with both.   |

### Command Line

| Problem                                                 | What to do                                                                                                                   |
|---------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------|
| "not currently a member of lab ..."                     | You were added to the lab recently. Log out and back in, then try again.                                                     |
| "can not be extended yet"                               | It is too early. Try again on or after the date shown. See [When You Can Extend](#when-you-can-extend).                      |
| `available extensions : 0`                              | The workspace was already extended. Copy your data to group storage, or create a new workspace.                              |
| Non-existent workspace given                            | Use the name you chose (`myproject`), not the folder name (`netid-myproject`).                                               |
| `ws_allocate` lists your labs and asks you to try again | Add `-F lab_pi_netid`. See [If You Belong to More Than One Lab](#if-you-belong-to-more-than-one-lab).                        |
| An extension did not give you more time                 | An extension counts from today. If you asked for fewer days than remained, the workspace was shortened.                      |
| Cannot create files in `/scratch/g/pi_netid`            | Create a workspace with `ws_allocate` and save files there.                                                                  |
| `ws_restore` does not work                              | Create the new workspace first, and copy the old name exactly as `ws_restore -l` shows it. Answer the question that appears. |
| "No RCC account named ... was found"                    | Check the spelling. The person needs an [RCC account](../cluster/accounts.md) before you can share with them.                |
| `lab ... is being retired`                              | See [When a Lab's Account Is Disabled](#when-a-labs-account-is-disabled). You can still extend your existing workspaces.     |

### Jobs and Email

| Problem                                                   | What to do                                                                                               |
|-----------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Someone you shared with cannot find your workspace        | Send them the full path. Check they are listed in `ws_share list myproject` or under **Who has access**. |
| You get reminder emails you don't want                    | Click **Turn off** from the link in the email, or run `ws_allocate -x --no-reminder myproject`.          |
| You did not get a reminder email                          | Check the card's **Reminder emails** line, or `ws_list -v`. Also check your spam folder.                 |
| A workspace expired or was released and you need the data | Restore it within 14 days. See [Restore a Workspace](#restore-a-workspace).                              |

--8<-- "includes/abbreviations.md"
