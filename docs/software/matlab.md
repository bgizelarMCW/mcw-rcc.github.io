---
version: R2026b
versions:
  - version: R2026b
    url: https://mcw0.sharepoint.com/:u:/s/RCCAdminSite/IQBG9664I_O8RK_LpPoB-pKvAexgOMWun7cVYlJ9THacdLA?e=HjvoiD
  - version: R2025b
    url: https://mcw0.sharepoint.com/:u:/s/RCCAdminSite/IQCpNW_PRzCCRrlmNLdL-BfuAW1UXsrWcR41msHxg8O9I-k?e=TCVj8p
---
# MATLAB Parallel Server

The MATLAB Parallel Server software is an extension of the Parallel Computing Toolbox. The software runs on the HPC Cluster and can be used to run MATLAB jobs that are too large to run on your personal desktop/laptop computer. MCW has a license for 256 workers.

## Requirements

- RCC user account
- MATLAB {{ version }} (purchased from MCW)

## Setup

MATLAB requires that your client version must match a Parallel Server version on the cluster. We do not support A versions, including anything newer than {{ version }}. The versions below are supported, but we strongly suggest using {{ version }}.

!!! warning "Using MATLAB R2025b?"
    R2025b is supported, but the {{ version }} plugin will not import into it. Download the [R2025b plugin files](https://mcw0.sharepoint.com/:u:/s/RCCAdminSite/IQCpNW_PRzCCRrlmNLdL-BfuAW1UXsrWcR41msHxg8O9I-k?e=PBHduw){:target="_blank"} instead, and use the `matlab-parallel-slurm-plugin-R2025b` folder in the steps below.

### Download Plugin Files

Download the scheduler plugin files that match your MATLAB client version. These help connect your MATLAB client to the HPC cluster.

<!-- markdownlint-disable MD055 MD056 MD060 -->
| MATLAB Version | Plugin Files |
|----------------|--------------|
{% for v in versions -%}
| {{ v.version }}{% if v.version == version %} {% endif %} | [matlab-parallel-slurm-plugin-{{ v.version }}]({{ v.url }}){:target="_blank"} |
{% endfor %}
<!-- markdownlint-enable MD055 MD056 MD060 -->

Unzip and save the `matlab-parallel-slurm-plugin-<version>` folder to a location of your choice, where `<version>` is your MATLAB version (for example, `{{ version }}`). Please note, this folder should be saved in a location that will not be moved or erased.

### Add Startup Script

Select your OS version of the following script and save it as `startup.m` in a location on the MATLAB path that will not be deleted.

=== "MacOS"
    ```matlab
    % startup.m  —  macOS
    pctCluster = '';
    try
        pctDef = parallel.defaultProfile;
        pctProfiles = [{pctDef}, setdiff(parallel.clusterProfiles, {pctDef}, 'stable')];
        for pctP = pctProfiles
            try
                pctC = parcluster(pctP{1});
                pctH = pctC.AdditionalProperties.ClusterHost;
                if (ischar(pctH) || isstring(pctH)) && strlength(pctH) > 0
                    pctCluster = char(pctH);
                    break
                end
            catch
                % profile has no ClusterHost (e.g. the local 'Processes' profile)
            end
        end
    catch
    end
    if ~isempty(pctCluster)
        try
            [~, pctIf] = system(['/sbin/route -n get ' pctCluster ...
                ' 2>/dev/null | /usr/bin/awk ''/interface:/{print $2}''']);
            pctIf = strtrim(pctIf);
            pctIP = '';
            if ~isempty(pctIf)
                [~, pctIP] = system(['/sbin/ifconfig ' pctIf ...
                ' 2>/dev/null | /usr/bin/awk ''/inet /{print $2; exit}''']);
                pctIP = strtrim(pctIP);
            end
            if ~isempty(regexp(pctIP, '^\d{1,3}(\.\d{1,3}){3}$', 'once'))
                pctconfig('hostname', pctIP);
            else
                warning('startup:pctHostname', ...
                    'Could not find the address used to reach %s (interface "%s").', pctCluster, pctIf);
            end
        catch err
            warning('startup:pctHostname', 'Could not get client address: %s', err.message);
        end
    end
    clear pctDef pctProfiles pctP pctC pctH pctCluster pctIf pctIP err
    ```

=== "Linux"
    ```matlab
    % startup.m  —  Linux
    pctCluster = '';
    try
        pctDef = parallel.defaultProfile;
        pctProfiles = [{pctDef}, setdiff(parallel.clusterProfiles, {pctDef}, 'stable')];
        for pctP = pctProfiles
            try
                pctC = parcluster(pctP{1});
                pctH = pctC.AdditionalProperties.ClusterHost;
                if (ischar(pctH) || isstring(pctH)) && strlength(pctH) > 0
                    pctCluster = char(pctH);
                    break
                end
            catch
                % profile has no ClusterHost (e.g. the local 'Processes' profile)
            end
        end
    catch
    end
    if ~isempty(pctCluster)
        try
            % - unset LD_LIBRARY_PATH: MATLAB sets it for its own libraries, which
            %   can break system tools started with system()
            % - "ip" lives in /usr/sbin or /sbin, which aren't always on a user's PATH
            % - getent resolves the name the same way the rest of the system does
            pctCmd = ['unset LD_LIBRARY_PATH; ' ...
                    'IPCMD=$(command -v ip || ls /usr/sbin/ip /sbin/ip /usr/bin/ip /bin/ip 2>/dev/null | head -n1); ' ...
                    'T=$(getent ahostsv4 ''' pctCluster ''' | awk ''NR==1{print $1}''); ' ...
                    'echo "target=$T"; ' ...
                    '[ -n "$IPCMD" ] && [ -n "$T" ] && "$IPCMD" -4 route get "$T" 2>&1'];
            [~, pctOut] = system(pctCmd);
            pctTok = regexp(pctOut, 'src (\d{1,3}(?:\.\d{1,3}){3})', 'tokens', 'once');
            if ~isempty(pctTok)
                pctconfig('hostname', pctTok{1});
            else
                warning('startup:pctHostname', ...
                    'Could not find the address used to reach %s. Lookup output: %s', ...
                    pctCluster, strtrim(pctOut));
            end
        catch err
            warning('startup:pctHostname', 'Could not get client address: %s', err.message);
        end
    end
    clear pctDef pctProfiles pctP pctC pctH pctCluster pctCmd pctOut pctTok err
    ```

=== "Win11"
    ```matlab
    % startup.m  —  Win11
    pctCluster = '';
    try
        pctDef = parallel.defaultProfile;
        pctProfiles = [{pctDef}, setdiff(parallel.clusterProfiles, {pctDef}, 'stable')];
        for pctP = pctProfiles
            try
                pctC = parcluster(pctP{1});
                pctH = pctC.AdditionalProperties.ClusterHost;
                if (ischar(pctH) || isstring(pctH)) && strlength(pctH) > 0
                    pctCluster = char(pctH);
                    break
                end
            catch
                % profile has no ClusterHost (e.g. the local 'Processes' profile)
            end
        end
    catch
    end
    if ~isempty(pctCluster)
        pctSock = [];
        try
            if ~NET.isNETSupported
                error('.NET is not available to MATLAB on this computer.');
            end
            pctIP = '';
            pctAddrs = System.Net.Dns.GetHostAddresses(pctCluster);
            for pctN = 1:pctAddrs.Length
                if strcmp(char(pctAddrs(pctN).AddressFamily.ToString()), 'InterNetwork')   % IPv4
                    pctSock = System.Net.Sockets.Socket( ...
                        System.Net.Sockets.AddressFamily.InterNetwork, ...
                        System.Net.Sockets.SocketType.Dgram, ...
                        System.Net.Sockets.ProtocolType.Udp);
                    pctSock.Connect(pctAddrs(pctN), int32(9));
                    pctEP = char(pctSock.LocalEndPoint.ToString());     % "a.b.c.d:port"
                    pctSock.Close();
                    pctSock = [];
                    pctIP = extractBefore(pctEP, ':');
                    break
                end
            end
            if ~isempty(regexp(pctIP, '^\d{1,3}(\.\d{1,3}){3}$', 'once')) && ~strcmp(pctIP, '0.0.0.0')
                pctconfig('hostname', pctIP);
            elseif pctAddrs.Length == 0 || isempty(pctIP)
                warning('startup:pctHostname', 'No IPv4 address found for %s.', pctCluster);
            else
                warning('startup:pctHostname', ...
                    'Could not find the address used to reach %s (got "%s").', pctCluster, pctIP);
            end
        catch err
            if ~isempty(pctSock), try, pctSock.Close(); catch, end, end
            warning('startup:pctHostname', 'Could not get client address for %s: %s', pctCluster, err.message);
        end
    end
    clear pctDef pctProfiles pctP pctC pctH pctCluster pctIP pctEP pctAddrs pctN pctSock err
    ```

### Add Cluster Profile

MATLAB stores its job files in your lab's scratch space, in a [workspace](../storage/workspaces.md). Before you start, log in to the cluster and create one, for example `ws_allocate matlab`. Its path is `/scratch/g/PI_NetID/NetID-matlab`, where `PI_NetID` is your PI's username and `NetID` is yours. `ws_find matlab` prints it.

1. Launch the MATLAB application and select **Home > Parallel > Create and Manage Clusters** to open the **Cluster Profile Manager** window. Select **Import**, browse to the location of the `matlab-parallel-slurm-plugin-{{ version }}` folder, and select the `HPC_Cluster.mlsettings` file.
2. Locate **HPC Cluster** profile in the Cluster Profile Manager and select **Edit**.
    - Locate the **Scheduler Plugin** section of the profile. Set the **PluginScriptsLocation** property to the location of the **matlab-parallel-slurm-plugin-{{ version }}** folder.
    - Locate the **Additional Properties** table. Set the **RemoteJobStorageLocation** property to your workspace path, for example `/scratch/g/PI_NetID/NetID-matlab`. Set the **Username** property to your MCW username.
3. Select **Done** editing and set the new profile as default.

!!! note "Workspaces expire"
    A workspace lasts up to {{ ws_max_days }} days and can be extended once. When it is close to expiring, create a new workspace and update **RemoteJobStorageLocation** to the new path. Jobs submitted to a workspace that expires before the job's time limit ends are rejected.

### Validation

Select the **Validation** tab. Change the **Number of workers to use** to **1**. Select **Validate** and enter your MCW password when prompted. All tests should pass. If the parpool test fails, restart MATLAB and rerun the tests.

## Upgrading

RCC will periodically update the MATLAB Parallel Server software to the latest B version. After you upgrade your client to match, follow the steps above to configure the new version.

## Using the Cluster

There are several ways to interact with the cluster using the Parallel Computing Toolbox. The **parpool** and **batch** commands can be used to create jobs to run your code on the cluster. Examples are provided below. More information is available on the MathWorks website for [Batch Processing](https://www.mathworks.com/help/distcomp/batch.html){:target="_blank"} and [Parpool](https://www.mathworks.com/help/distcomp/parpool.html){:target="_blank"}.

### Batch

The **batch** command also creates a pool of workers in a job on the cluster. It creates a remote pool of workers on the cluster that can run your script when workers are available. In comparison to the [parpool option](#parpool) option, the **batch** command does not require that you wait for a pool of workers. Instead, your script is submitted to the cluster to be run in a batch pool when workers are available.

The **batch** command can be submitted as a pool job, where **N** is the number of workers.

```matlab
>> job = batch('mytest','Pool',N)
```

Your batch jobs are submitted to the HPC cluster with **default max walltime of 8 hours**. There are times (near maintenance windows) that this may not work for every job. You can add a unique time limit to your job by using **AdditionalSubmitArgs**.

```matlab
>> % Select cluster
>> c = parcluster("HPC Cluster");
>> % Set time
>> c.AdditionalProperties.AdditionalSubmitArgs = '--time=DD-HH:MM:SS';
>> % Start batch job
>> job = batch(c,"mytest");
```

A specific time limit can be added to any job. Max time is **7 days**. For example, a job with a 10 hour time limit would set **c.AdditionalProperties.AdditionalSubmitArgs = '--time=10:00:00';**.

!!! info "Additional Information"
    Please review the MathWorks [tutorial](https://www.mathworks.com/help/distcomp/run-a-batch-job.html){:target="_blank"} explaining batch parallel jobs.

### Parpool

The **parpool** command creates a pool of workers in a job on the cluster. It creates an interactive session using remote cluster nodes to run the pool of workers. The **parpool** command does require that enough workers are available on the cluster before the pool will start. If you do not need to run commands interactively, and/or have your code in a script, please try the [batch](#batch) example.

The **parpool** command can be submitted with variable pool size, where **N** is the number of workers. Please try to use **parpool** sizes that are multiples of 12.

```matlab
>> parpool(N)
```

Each parpool job is submitted to the HPC cluster with **default max walltime of 7 days** There are times (near maintenance windows) that this may not work for every job. You can add a unique time limit to your job by using **AdditionalSubmitArgs**.

```matlab
>> % Select cluster
>> c = parcluster("HPC Cluster");
>> % Set time
>> c.AdditionalProperties.AdditionalSubmitArgs = '--time=DD-HH:MM:SS';
>> % Open a pool of 12 workers on the cluster
>> p = c.parpool(12);
```

A specific time limit can be added to any job. Max time is **7 days** For example, a job with a 10 hour time limit would set `c.AdditionalProperties.AdditionalSubmitArgs = '--time=10:00:00';`.

To start **parpool** on **HPC Cluster** with **N** workers:

```matlab
>> parpool('HPC Cluster',N);
```

Start a **parpool** object on a cluster with **N** workers and attach a file `myfile.m`:

```matlab
>> poolobj = parpool('HPC Cluster',N);
>> addAttachedFiles(poolobj,{'mytest.m'});
```

Now that the **parpool** is started, you can run your code. The code can be run interactively or using a script.

To run code interactively:

```matlab
>> parfor i = 1:1024
>>   A(i) = sin(i*2*pi/1024);
>> end
```

Plot output:

```matlab
>> plot(A);
```

To run code with a script, create a new script:

=== "mytest.m"
    ```matlab
    parfor i = 1:1024
        A(i) = sin(i*2*pi/1024);
    end
    ```

Execute script:

```matlab
>> mytest
```

Plot output:

```matlab
>> plot(A)
```

Please make sure to shutdown your parpool when you're done:

```matlab
>> delete(gcp(poolobj))
```

## File Transfer and Management

The Matlab Parallel Computing Toolbox has multiple ways to handle file transfer and access. For small files, the files can be auto-attached and transfer to the remote cluster at job submission. However, if your workflow requires large files, the transfer at job time becomes inconvenient. In this case, it is better to transfer files to the cluster before job submission, see [File Transfer](../storage/file-transfer.md). For more information about using data in Batch jobs, please see [Share Code with the Workers](https://www.mathworks.com/help/distcomp/share-code-with-the-workers.html){:target="_blank"}.

## Cluster Usage Policy

The HPC Cluster is a shared resource. Please only use whatever resources are needed for your computation. When you're done, please make sure to stop your processes and close any batch or parpool jobs. This is especially important to ensure that fair access is maintained.

## Getting Help

Review Mathwork's [Batch Processing](https://www.mathworks.com/help/distcomp/batch-processing.html){:target="_blank"} and [Parpool](https://www.mathworks.com/help/distcomp/parpool.html){:target="_blank"} documentation.

If you have questions/concerns please contact {{ support_email }}

--8<-- "includes/abbreviations.md"
