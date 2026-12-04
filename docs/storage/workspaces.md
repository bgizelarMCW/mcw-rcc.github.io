# Scratch Workspaces

<!-- JUNE 2027 WIPE NOTICE: remove after scratch is rebuilt -->
!!! danger "All of /scratch is erased on Tuesday, July 13, 2027"
    **All of /scratch is erased on Tuesday, July 13, 2027.** On April 13, 2027 every lab moves to workspaces. On July 13, 2027 every file on /scratch is deleted, including moved folders and any new workspaces, while the scratch file system is rebuilt. Copy what you need to /group or another location of your choice before July 13, 2027.
<!-- END JUNE 2027 WIPE NOTICE -->

Scratch storage is organized into workspaces. A workspace is a folder with an expiration date. You create one for each job or analysis, work in it, and release it when you are done. RCC cleans up expired workspaces automatically, which keeps scratch available for everyone.

Your lab's scratch space is `/scratch/g/pi_netid`, where `pi_netid` is your PI's MCW username. You do not save files directly in that folder. You create a workspace inside it and work there.

RCC will move all labs to workspaces on April 13, 2027. You will get an email when your lab is moved.

You can manage workspaces in two ways: in your web browser with the **Workspace Dashboard**, or on the command line with the `ws_*` commands. Both do the same thing, and you can mix them. A workspace you create in the dashboard shows up in `ws_list`, and one you create on the command line shows up in the dashboard. Each task below has a **Dashboard** tab and a **Command line** tab. Pick one, and the rest of the page follows your choice.

## Workspace Dashboard in Open OnDemand

The **Workspace Dashboard** is the easiest way to manage your workspaces. It runs the same `ws_*` commands for you, as you, so the rules are the same.

[Open the Workspace Dashboard](https://ondemand.rcc.mcw.edu/pun/sys/workspace-dashboard){ .md-button .md-button--primary target="_blank" rel="noopener" }

To find it yourself, log in to [Open OnDemand](https://ondemand.rcc.mcw.edu){:target="_blank"} with your MCW username and password, then select **Workspaces > Workspace Dashboard** in the top menu, or click the **Workspace Dashboard** tile on the front page.

![Workspace Dashboard, My workspaces tab](../_static/img/wsd-overview.png){ width="640" }

What you can do with it:

- **See everything at a glance.** Each workspace is a card with its path, expiry date, and the days left.
- **Create, extend, share, release, and restore** workspaces with a few clicks.
- **Turn reminder emails on or off** for each workspace.
- **Extend with confidence.** The **Extend** button shows the date you can extend, so you never waste a try.
- **Open a workspace** in the OnDemand file browser or a terminal with one click.

!!! tip "Learn the command line as you go"
    As you fill in a form, the dashboard shows the matching command, such as `ws_allocate -F lab_jsmith -d 30 -n rnaseq`, and it updates as you type. Every action also shows its **Command line equivalent**. Copy these commands into your job scripts, or run them in a terminal next time.

If you belong to more than one lab, buttons with your labs' names appear above the tabs. Click a lab to switch to it. Everything on the page applies to the lab that is highlighted. If one of your labs does not use workspaces yet, the dashboard says so. Open that lab's `/scratch/g/pi_netid` folder from the **Files** menu instead.

The dashboard has four tabs. The number on each tab is how many items it has.

| Tab              | What it shows                                                                                                                  |
|------------------|--------------------------------------------------------------------------------------------------------------------------------|
| My workspaces    | Your own workspaces in this lab. The ones that expire first are at the top.                                                    |
| Lab workspaces   | Workspaces of other members of your lab that you can see.                                                                      |
| Shared with me   | Workspaces that people outside your lab shared with you, or with a group you are in. See [Shared With Me](#shared-with-me).    |
| Recently expired | Your expired or released workspaces that you can still restore, and the last day you can. See [Restore](#restore-a-workspace). |

### Read a Workspace Card

- **Days left** is the badge in the top right corner. It is green with more than 14 days left, yellow with 7 to 14 days, and red with less than 7 days. On the last day it counts hours instead. Hover over it to see the exact expiry time.
- **The path**, such as `/scratch/g/jsmith/netid-rnaseq`, is the folder to use in your job scripts. Click **Copy** to copy it.
- **Expires**, **Created**, and **Extensions left** are the same values `ws_list` shows.
- **Lab access** shows what your lab can do: *Read and write* (the default), *Read only*, or *No access* (private to you and anyone listed under **Shared with**).
- **Shared with** lists the people and groups outside your lab that you shared it with, and their access. It is not shown when the workspace is not shared.
- **Reminder emails**, on your own workspaces, shows whether you get reminders, with a **Turn off** or **Turn on** link. See [Get an Expiration Reminder](#get-an-expiration-reminder).
- The buttons **Open in Files**, **Open in Terminal**, **Extend...**, **Share...**, and **Release...** do what they say. Each is described in its section below.

## How Workspaces Work

- A workspace lasts 60 days by default. 60 days is also the maximum.
- You can extend each workspace once, for up to 60 days, counted from the day you extend.
- {{ ws_extend_rule }} See [When You Can Extend](#when-you-can-extend).
- Asking for fewer days than the workspace has left shortens it. A shorter request does not use up your extension.
- Your lab group can read and write your workspace by default. You can make it private instead.
- Reminder emails are on by default. Starting 7 days before a workspace expires, you get one at your MCW email address every night. See [Get an Expiration Reminder](#get-an-expiration-reminder).
- After a workspace expires or is released, it is kept for a 14-day grace period, and you can restore it yourself. After that it is permanently deleted.
- During the grace period the data still counts against your lab's scratch quota.

!!! warning "Scratch is not long-term storage"
    Workspaces are for jobs. Copy results you want to keep to your [group storage](rcc-storage.md#group) before the workspace expires. Group storage is protected by snapshots and replication. Scratch is not.

## Create a Workspace

=== "Dashboard"

    1. Click **+ New workspace**.
    2. Type a **Name**, such as `rnaseq-run2`. Use letters, numbers, dots, dashes, and underscores. The full path is shown to the left of the box.
    3. Choose **How many days**, up to 60. The date the workspace ends is shown under the box.
    4. Leave **Let my lab read and write it** ticked to share it with your lab, which is the usual choice. Untick it to keep the workspace private.
    5. Leave **Email me before it expires** ticked to get reminder emails, or untick it.
    6. Optional: add a **Note** to remind you what the workspace is for. It is shown on the card.
    7. Click **Create workspace**.

    ![New workspace form](../_static/img/wsd-new.png){ width="560" }

=== "Command line"

    Run `ws_allocate` with a name for the workspace:

    ```bash
    ws_allocate myproject
    ```

    If you belong to more than one lab, add your lab. See [Which Command Do I Use?](#which-command-do-i-use):

    ```bash
    ws_allocate -F lab_pi_netid myproject
    ```

    It prints the path of your new workspace, for example `/scratch/g/pi_netid/netid-myproject`, where `netid` is your MCW username. It also shows the extensions you have left (1) and the days remaining (60). Use this path in your job scripts.

    To choose a shorter lifetime, add the number of days after the name. If you ask for more than 60, you get a warning and the workspace gets 60 days:

    ```bash
    ws_allocate myproject 30
    ```

    To keep a workspace private (owner only) instead of shared with your lab, add `--private`:

    ```bash
    ws_allocate --private myproject
    ```

## Get an Expiration Reminder

Reminder emails are on by default for every new workspace. Starting 7 days before a workspace expires, a reminder is sent to your MCW email address every night until the workspace expires or you extend it. Turning reminders on or off, or changing them, works at any time, does not use your extension, and does not change the expiration date.

The reminder email says when the workspace expires and what you can do:

- **Extend it**, if it has an extension left. The email has a link that opens the workspace in the Workspace Dashboard, and the `ws_extend` command to run on a login node.
- **Stop the reminders** for that workspace, with the same link, or with the `ws_allocate -x --no-reminder` command shown in the email.

=== "Dashboard"

    When you create a workspace, untick **Email me before it expires** if you don't want reminders.

    For an existing workspace, use the **Reminder emails** line on its card:

    - **On, from Dec 7** means the emails start on that date. **On, every night now** means they have started.
    - **Off** means you don't get them for this workspace.

    Click **Turn off** or **Turn on** to change it. It saves right away. You can only change reminders on your own workspaces.

    ![A workspace card with the Reminder emails line](../_static/img/wsd-reminder.png){ width="480" }

    The link in the reminder email opens the dashboard with that workspace highlighted. Log in to OnDemand if asked.

=== "Command line"

    To create a workspace without reminders, use `--no-reminder`:

    ```bash
    ws_allocate --no-reminder myproject
    ```

    To start the reminders a different number of days before expiration, add `-r`. To send them to another address, add `-m`:

    ```bash
    ws_allocate -r 3 -m username@mcw.edu myproject
    ```

    To change an existing workspace, add `-x` and leave out the number of days:

    ```bash
    ws_allocate -x --no-reminder myproject    # turn reminders off
    ws_allocate -x -r 7 myproject             # turn them back on, 7 days before expiration
    ```

    `ws_list -v myproject` shows `reminder: off`, or the date the reminders start.

## Extend a Workspace

Each workspace can be extended once. {{ ws_extend_rule }} The new expiration date is the number of days you ask for, up to 60, counted from today. Check **Extensions left** on the card, or `available extensions` in `ws_list`. When it shows 0, the workspace cannot be extended again. Copy what you need to [group storage](rcc-storage.md#group) before it expires, or create a new workspace.

Anyone in your lab can extend a workspace that is shared with the lab read and write, which helps when the owner is away. The same rules apply, and it uses the workspace's one extension.

=== "Dashboard"

    The **Extend** button on the card tells you where you stand:

    - A green **Extend...** button means you can extend now.
    - A grey **Extend from Jan 9** button means it is too early. Come back on that date.
    - A grey **No extensions left** button means the workspace was already extended.

    To extend:

    1. Click **Extend...** on the card.
    2. Choose the new time left, counted from today. 60 days is the most. The new end date is shown under the box.
    3. Click **Extend**.

    ![Extend form](../_static/img/wsd-extend.png){ width="420" }

    To extend a lab member's workspace, find it on the **Lab workspaces** tab.

=== "Command line"

    Give the workspace name and the number of days:

    ```bash
    ws_extend myproject 60
    ```

    In more than one lab? Add your lab:

    ```bash
    ws_extend -F lab_pi_netid myproject 60
    ```

    - If you ask for fewer days than remain, you are asked to confirm, and the workspace is shortened. Your extension is not used.
    - If you ask for more than 60 days, you are asked whether to continue with 60. In a script or batch job there is no question, and 60 is used with a warning.

    To extend a lab member's workspace, use `ws_allocate -x` with the owner's username, because `ws_extend` only works on your own. For example, for `myproject` owned by `jdoe`:

    ```bash
    ws_allocate -x -F lab_pi_netid -u jdoe myproject 60
    ```

### When You Can Extend

{{ ws_extend_rule }} The lifetime counts from when you created the workspace to its expiration date.

| Workspace lifetime | You can extend from |
|--------------------|---------------------|
| 60 days            | day 45              |
| 30 days            | day 23              |
| 20 days            | day 13              |
| 7 days or less     | right away          |

If you try earlier, nothing changes and your extension is not used. The dashboard shows the first date you can extend on the **Extend** button. On the command line, the message tells you:

```text
error: workspace can not be extended yet, 75% of its current duration has to be elapsed first, or less than 7 days must remain.
error: you can extend it on or after Thu Jan  7 20:01:38 2027 (in 42 days).
error: workspace was not extended and no extension was used.
```

Run the same `ws_extend` command again on or after that date.

## Share a Workspace

Your lab group can already read and write your workspace, unless you made it private. To give people or groups **outside your lab** access, share it. Only the owner of a workspace can share it.

- **Read only** lets them open, list, and copy your files. **Read and write** also lets them create, change, and delete files.
- You can only share with people who have an [RCC account](../cluster/accounts.md). An MCW username alone is not enough.
- Files and folders you add later are shared automatically. Changing permissions with `chmod` does not remove the sharing.
- Sharing ends when the workspace expires or is released.

=== "Dashboard"

    1. Click **Share...** on the workspace card.
    2. Under **Add someone**, choose **A person** or **A group**.
    3. Type their MCW username, such as `rkumar`, or a group name, such as `sg-mlee`.
    4. Choose **Read only** or **Read and write**.
    5. Click **Share**.
    6. Send them the path from the **Send this path** box. Click **Copy** next to the path, or next to the link that opens the workspace in OnDemand Files.

    ![Share page after sharing with rkumar](../_static/img/wsd-share.png){ width="640" }

=== "Command line"

    `jdoe` is the other person's MCW username. Use the workspace name you chose (`myproject`), not the Id from `ws_list`. If you belong to more than one lab, add `-F lab_pi_netid`.

    | Task                                   | Command                                       |
    |----------------------------------------|-----------------------------------------------|
    | Share read only with a user            | `ws_share share myproject jdoe`               |
    | Share read and write with a user       | `ws_share --readwrite share myproject jdoe`   |
    | Share with a group                     | `ws_share sharegroup myproject sg-otherlab`   |
    | See who you shared with                | `ws_share list myproject`                     |
    | Stop sharing with a user               | `ws_share unshare myproject jdoe`             |
    | Stop sharing with a group              | `ws_share unsharegroup myproject sg-otherlab` |
    | Stop sharing with everyone             | `ws_share unshare-all myproject`              |
    | Check that sharing is set up correctly | `ws_share check myproject`                    |

    Then send them the full path from `ws_list`, for example `/scratch/g/pi_netid/netid-myproject`.

!!! warning "Always send the full path"
    People outside your lab cannot list your lab's `/scratch/g/pi_netid` folder, so they will not find your workspace by browsing. They need the exact path. They can `cd` straight into it, or open it in Files.

### Share With Another Lab

To share with everyone in another lab, share with that lab's group. A lab's group is `sg-` followed by the PI's MCW username. For example, Dr. Lee's lab is `sg-mlee`. Groups with more than 100 members cannot be used. Sharing read and write with a group asks you to confirm first.

### Change or Remove Access

To switch someone between read only and read and write, share with them again and choose the other access. It replaces their old access.

=== "Dashboard"

    **Share...** opens the **Who has access** list, with everyone you shared the workspace with and their access.

    - **Remove one:** click **Remove** next to the person or group.
    - **Remove everyone:** click **Remove everyone**, check the list of who will lose access, and confirm. Your lab keeps its access.

=== "Command line"

    Use `ws_share unshare`, `unsharegroup`, or `unshare-all` from the table above. Your lab keeps its access.

!!! note "Files written by others count against your lab's quota"
    Files that people you shared with create in your workspace are stored in your lab's scratch space and count against your lab's scratch quota. They own those files. If you stop sharing and see `Operation not permitted` for some files, those files belong to someone else. Contact <help-rcc@mcw.edu> if you need them changed.

### Shared With Me

The **Shared with me** tab in the dashboard lists workspaces that people outside your lab shared with you, or with a group you are in. It shows the owner and your access. Click **Open in Files** to open one.

The list is updated every 10 minutes. You do not have to wait: open the path the owner sent you in **Files**, or `cd` to it in a terminal.

![Shared with me tab](../_static/img/wsd-shared-with-me.png){ width="640" }

## Release a Workspace

Release a workspace when you are done with it. This keeps scratch space free for your lab. The data is kept for the 14-day grace period in case you need it back, then it is permanently deleted. The 14 days start when you release it, so releasing early deletes the data sooner than letting the workspace expire on its own. During the grace period the data still counts against your lab's scratch quota.

=== "Dashboard"

    1. Click **Release...** on the card.
    2. Type the workspace name to confirm.
    3. Click **Release**.

    The workspace disappears from its path right away. You can restore it from the **Recently expired** tab.

    ![Release form with Also delete all files now ticked](../_static/img/wsd-release.png){ width="420" }

=== "Command line"

    ```bash
    ws_release myproject
    ```

    In more than one lab? Add your lab:

    ```bash
    ws_release -F lab_pi_netid myproject
    ```

!!! danger "Need the space back right now?"
    You can delete the files at the same time, to free your lab's quota right away. They **cannot be restored**, not by you and not by RCC staff. Copy anything you need to [group storage](rcc-storage.md#group) first.

    - **Dashboard:** tick **Also delete all files now**, then **I understand the files can not be recovered**.
    - **Command line:** `ws_release --delete-data myproject`. You get 5 seconds to press Ctrl-C to cancel.

## Restore a Workspace

If you released a workspace by mistake, or one expired and you still need the data, you can restore it yourself during the 14-day grace period. After that the data is permanently deleted, so restore it as soon as you can.

The files are put in a folder inside a workspace you choose. The folder has the old workspace's name with a number added, for example `/scratch/g/pi_netid/netid-restored/netid-myproject-1795570887`. Move or copy the files from there.

=== "Dashboard"

    1. Open the **Recently expired** tab. The **Restorable until** column shows the last day and time you can restore each one. If two entries have the same name, the **Expired or released** time tells them apart.
    2. Click **Restore...** next to the workspace.
    3. Choose where to put the files:
        - **Into a new workspace named**: type a name. The dashboard creates the workspace for you, with reminder emails on. Untick the email box if you don't want them.
        - **Into my existing workspace**: pick one of your workspaces.
    4. Click **Restore**.

    ![Restore form](../_static/img/wsd-restore.png){ width="420" }

=== "Command line"

    Restoring puts the old data into a workspace that already exists, so you create a new one first.

    1. List the workspaces you can restore:

        ```bash
        ws_restore -l
        ```

        Example entry:

        ```text
        netid-myproject-1795570887
                unavailable since : Tue Nov 24 19:41:27 2026
                restorable until  : Tue Dec  8 19:41:27 2026 (13 days, 23 hours)
                in filesystem     : lab_pi_netid
        ```

        The first line is the name to use: your workspace name with a number added. `restorable until` is the end of the grace period. If the list is long, narrow it down with `ws_restore -l | grep myproject`.

    2. Create a new workspace to receive the data. If you belong to more than one lab, add `-F lab_pi_netid`:

        ```bash
        ws_allocate restored
        ```

    3. Restore the old workspace into it. Replace the first name with the one from step 1:

        ```bash
        ws_restore netid-myproject-1795570887 restored
        ```

        You are asked a quick question to check you are a person, such as whether a word is an animal, a fruit or vegetable, an object, or a person. Type the number of the right answer and press Enter. When it finishes, you see `restore successful`.

    Restoring moves the data, so the old name no longer appears in `ws_restore -l`. If the new workspace is empty and the old name is still listed, the restore did not finish. Run the restore command again and answer the question.

    !!! note "Use the name from ws_restore -l"
        When a workspace is released or expires, its name changes. Copy the name exactly as `ws_restore -l` shows it. Do not use the name from `ws_list`.

## List Your Workspaces

The dashboard shows your workspaces as cards. On the command line, run `ws_list`:

```bash
ws_list
```

Example output:

```text
Id: netid-myproject
    workspace directory  : /scratch/g/pi_netid/netid-myproject
    remaining time       : 29 days, 5 hours
    creation time        : Mon Nov 23 20:40:48 2026
    expiration time      : Wed Dec 23 20:40:48 2026
    filesystem name      : lab_pi_netid
    available extensions : 1
```

| Field                               | Meaning                                    |
|-------------------------------------|--------------------------------------------|
| `Id`                                | Your username and the workspace name       |
| `workspace directory`               | The path to use in your jobs               |
| `remaining time`                    | Time left before the workspace expires     |
| `creation time` / `expiration time` | When it was created and when it expires    |
| `filesystem name`                   | Your lab, shown as `lab_pi_netid`          |
| `available extensions`              | How many extensions you have left (1 or 0) |

In more than one lab? To show one lab only, add `-F lab_pi_netid`. To see workspaces you can restore, use `ws_restore -l`. See [Restore a Workspace](#restore-a-workspace).

!!! note "Id versus name"
    `ws_list` shows an Id that begins with your username, such as `netid-myproject`. When you extend, share, or release a workspace, use the name you chose when you created it, which is `myproject`. Do not paste the Id into those commands.

### Which Command Do I Use?

- **You belong to one lab:** use the plain commands.
- **You belong to more than one lab:** add `-F lab_pi_netid` to say which lab you mean. For example, if your PI's username is `jsmith`, use `-F lab_jsmith`.
- With `ws_allocate`, the lab is required. If you leave it out, the command lists your labs and shows an example command with `-F` that you can copy.
- With the other commands, it is the safe choice when you are unsure.
- Not sure which labs you belong to? Run `ws_list -l`. It shows your labs as `lab_pi_netid`. Ignore the `lab_donotuse` entry. It is not a lab.

### Quick Reference

| Task                     | Command                         | If you are in more than one lab                 |
|--------------------------|---------------------------------|-------------------------------------------------|
| Create a workspace       | `ws_allocate myproject`         | `ws_allocate -F lab_pi_netid myproject`         |
| List your workspaces     | `ws_list`                       | `ws_list -F lab_pi_netid`                       |
| Extend a workspace       | `ws_extend myproject 60`        | `ws_extend -F lab_pi_netid myproject 60`        |
| Share a workspace        | `ws_share share myproject jdoe` | `ws_share share -F lab_pi_netid myproject jdoe` |
| Release a workspace      | `ws_release myproject`          | `ws_release -F lab_pi_netid myproject`          |
| See what can be restored | `ws_restore -l`                 | `ws_restore -l` (shows all your labs)           |
| Restore a workspace      | `ws_restore old_name new_name`  | Same command. Create the new one with `-F`      |

## When a Lab's Account Is Disabled

When a PI leaves MCW or a lab's RCC account is closed, RCC disables the lab's group. The lab's workspaces are not deleted right away. The lab is retired in steps, so nobody loses data by surprise:

1. **No new workspaces.** Nobody can create a new workspace in the lab. `ws_allocate` says the lab `is being retired`, and the Workspace Dashboard shows a banner instead of the **New workspace** button.
2. **Existing workspaces keep working.** The PI and lab members can still use, extend, share, release and restore their workspaces, even though the lab group is disabled. The usual limits apply: {{ ws_extend_rule }}
3. **An email from RCC.** The PI gets a list of all the lab's workspaces. Each lab member gets a list of their own. The list gives each workspace's expiration date, the date it will be deleted, and the date by which all of the lab's scratch data will be gone if nothing is extended. Reply to the email to open a ticket with RCC.
4. **Deletion.** Each workspace expires on its own date and is kept for the 14-day grace period, like any other workspace. After the last one is gone, RCC removes the lab from workspaces and makes `/scratch/g/pi_netid` read-only.

!!! tip "Copy what you need to keep"
    Scratch is not long-term storage. Before the dates in the email, copy any results you need to your own lab's [group storage](rcc-storage.md#group), or ask the PI or RCC where the data should go.

If the PI comes back, or the lab's account is turned on again, the lab's scratch space is set up again. Contact RCC if a lab was disabled by mistake.

## Using Workspaces in Jobs

Create the workspace before you submit a job, in the dashboard or on a login node, and copy your input data into it. `ws_find` prints the path of a workspace, so you do not need to type it:

```bash
ws_allocate myproject
cp -r /group/pi_netid/work/inputs "$(ws_find myproject)"/
```

In your job script, change to the workspace before the job's commands:

```bash
cd "$(ws_find -F lab_pi_netid myproject)"
```

Then submit the job from the login node as usual with `sbatch job.slurm`.

!!! warning "Your job must finish before the workspace expires"
    When your job uses a workspace, its `--time` limit must end before the workspace expires. If it does not, `sbatch` rejects the job and tells you how to fix it: extend the workspace, ask for less time, or move to a new workspace. If the workspace expires within 7 days, the job is accepted with a reminder. See [Job Time Limits and Workspace Expiration](../cluster/jobs/running-jobs.md#job-time-limits-and-workspace-expiration).

Tips for planning:

- Give a new workspace enough days for all the jobs you plan to run in it, including time waiting in the queue. The maximum, and the default, is 60 days.
- Before a long job, check the days left on the card or `remaining time` in `ws_list`.
- In job scripts, use `ws_find -F lab_pi_netid myproject` or the full `/scratch/g/...` path. The check can see those, but not a path built from a variable or `ws_find` without `-F`.

See [Using Data in a Job](../cluster/jobs/storage-job.md) for more.

## Troubleshooting

| Where        | Message or problem                                         | What to do                                                                                                                                                                                                                   |
|--------------|------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Dashboard    | The **Workspaces** menu or tile is missing                 | Reload the OnDemand page. If it is still missing, log out of OnDemand and log back in.                                                                                                                                       |
| Dashboard    | "None of your labs use workspaces yet"                     | Your lab does not use workspaces yet. Use `/scratch/g/pi_netid` from **Files** until it moves on April 13, 2027.                                                                                                             |
| Dashboard    | "This page had expired, so nothing was changed"            | The page was open for a long time. Nothing was changed. Try again.                                                                                                                                                           |
| Dashboard    | A workspace shared with you is not under Shared with me    | The list is updated every 10 minutes. Open the path the owner sent you in **Files** in the meantime.                                                                                                                         |
| Dashboard    | Something else went wrong                                  | The red message box shows the error and the command line equivalent. Email <help-rcc@mcw.edu> with both.                                                                                                                     |
| Both         | "not currently a member of lab ..."                        | You were added to the lab recently. Log out and log back in (of OnDemand, or of your terminal session), then try again.                                                                                                      |
| Both         | "can not be extended yet"                                  | It is too early: less than {{ ws_extend_pct }}% of its lifetime has passed and more than {{ ws_extend_window }} days remain. Try again on or after the date shown. Your extension was not used.                              |
| Both         | No extensions left (`available extensions : 0`)            | The workspace was already extended and cannot be extended again. Copy your data to group storage, or create a new workspace.                                                                                                 |
| Both         | "No RCC account named ... was found", or sharing fails     | Check the spelling of the username. The person needs an [RCC account](../cluster/accounts.md) before you can share with them.                                                                                                |
| Both         | Someone you shared with cannot find your workspace         | Send them the full path. They cannot browse your lab folder. Check that they are listed under **Who has access** or in `ws_share list myproject`.                                                                            |
| Both         | You get reminder emails you don't want                     | Click the link in the email and choose **Turn off**, or run `ws_allocate -x --no-reminder myproject`. It does not use your extension.                                                                                        |
| Both         | You did not get an expiration email                        | Check the card's **Reminder emails** line, or the `reminder` line in `ws_list -v`: `off` means reminders were turned off. Also check your spam folder.                                                                       |
| Both         | A workspace expired or was released and you need the data  | Restore it within 14 days. See [Restore a Workspace](#restore-a-workspace).                                                                                                                                                  |
| Both         | `lab ... is being retired`                                 | The lab's account was disabled, so new workspaces can't be created there. You can still extend your existing ones. See [When a Lab's Account Is Disabled](#when-a-labs-account-is-disabled).                                 |
| Command line | Non-existent workspace given                               | Use the name you chose when you created it (`myproject`), not the Id from `ws_list` (`netid-myproject`).                                                                                                                     |
| Command line | `ws_allocate` lists your labs and asks you to try again    | You belong to more than one lab. Add `-F lab_pi_netid`.                                                                                                                                                                      |
| Command line | Extension did not give you more time                       | An extension counts from today. If you asked for fewer days than remained, the workspace was shortened.                                                                                                                      |
| Command line | Cannot create files in `/scratch/g/pi_netid`               | Create a workspace with `ws_allocate`, and save files there.                                                                                                                                                                 |
| Command line | `ws_restore` does not work                                 | Create the new workspace first. Then copy the old name exactly as `ws_restore -l` shows it. Do not use the name from `ws_list`. Answer the quick question that appears.                                                      |
| Command line | `JOB REJECTED: workspace ... expires on ...` from `sbatch` | The job would still be running when the workspace expires. Follow one of the fixes in the message. See [Job Time Limits and Workspace Expiration](../cluster/jobs/running-jobs.md#job-time-limits-and-workspace-expiration). |
| Command line | `JOB REJECTED: ... workspace that expired or was released` | Restore the workspace with the steps in the message, then submit from the restored workspace.                                                                                                                                |
| Command line | `WORKSPACE NOTICE: ... expires in N days`                  | Your job was accepted. Extend the workspace when you can, or copy what you need to group storage.                                                                                                                            |
| Command line | `WORKSPACE WARNING: ... is not a workspace`                | Your job was accepted, but it runs outside a workspace. Create a workspace and run your jobs from there.                                                                                                                     |

--8<-- "includes/abbreviations.md"
