# Cheat sheet

## Upon the EC2 instance successful setup:

- Attach the 'S3-Admin-Access' IAM role (Instance Profile) to it.

## `tmux` and `tmuxinator` usage

### 1. Open a terminal and navigate to where the `.tmuxinator.yml` file is located
### 2. Run the command:

```shell
tmuxinator start .
```

### 3. This will start a new tmux session with the specified windows and panes

## On the EC2 instance

### 1. Creating the EC2 job branch

Note: The `env/.tmuxinator.yml` file automates this process.

```shell
git switch main
git pull
```

```shell
conda env list
```

```shell
conda activate my_env
```

```shell
git switch -c feature/ec2_job_1
git push -u origin feature/ec2_job_1
```

### 2. Pushing the results

Check for large files

```shell
find . -type f -size +100M
```

---

How to:

- compress `.tar.xz` large files
- add them to `.gitignore`
- stop tracking them in Git

```shell
ubuntu@ip-172-31-14-194:~/cl_st3_arianne$ find . -type f -size +100M
./cl_st3_ph1_arianne/corpus/00_sources/now/03_now_screened/llm_screening_v2_gpt-6-luna/climate_now_screened.ndjson
./.git/objects/pack/pack-1a98084f32d8eac18840d5e2345c0370eb384254.pack
ubuntu@ip-172-31-14-194:~/cl_st3_arianne$ cd ./cl_st3_ph1_arianne/corpus/00_sources/now/03_now_screened/llm_screening_v2_gpt-6-luna
ubuntu@ip-172-31-14-194:~/cl_st3_arianne/cl_st3_ph1_arianne/corpus/00_sources/now/03_now_screened/llm_screening_v2_gpt-6-luna$ tar -cJf climate_now_screened.tar.xz climate_now_screened.ndjson
ubuntu@ip-172-31-14-194:~/cl_st3_arianne/cl_st3_ph1_arianne/corpus/00_sources/now/03_now_screened/llm_screening_v2_gpt-6-luna$ ll
total 425032
drwxrwxr-x  3 ubuntu ubuntu      4096 Nov 25 09:49 ./
drwxrwxr-x  4 ubuntu ubuntu      4096 Nov 24 21:22 ../
-rw-------  1 ubuntu ubuntu 318975051 Nov 25 03:09 climate_now_screened.ndjson
-rw-rw-r--  1 ubuntu ubuntu  27319208 Nov 25 09:50 climate_now_screened.tar.xz
-rw-rw-r--  1 ubuntu ubuntu  15892945 Nov 25 03:10 llm_screening.log
-rw-------  1 ubuntu ubuntu         0 Nov 25 03:10 llm_screening_failures.ndjson
-rw-------  1 ubuntu ubuntu     31133 Nov 25 03:10 llm_screening_invalid_responses.ndjson
-rw-------  1 ubuntu ubuntu  36455835 Nov 25 03:10 llm_screening_manifest.json
-rw-rw-r--  1 ubuntu ubuntu      4831 Nov 24 21:22 llm_screening_manifest_20261124T210132Z_876f0616.json
-rw-------  1 ubuntu ubuntu      4820 Nov 24 21:30 llm_screening_manifest_20261124T213015Z_c4a6a374.json
-rw-------  1 ubuntu ubuntu     49420 Nov 24 21:32 llm_screening_manifest_20261124T213151Z_e23ba845.json
-rw-------  1 ubuntu ubuntu  36455835 Nov 25 03:10 llm_screening_manifest_20261124T214247Z_4657683d.json
-rw-------  1 ubuntu ubuntu       778 Nov 25 03:10 llm_screening_summary.json
drwxrwxr-x 63 ubuntu ubuntu      4096 Nov 25 03:07 screening_json/
ubuntu@ip-172-31-14-194:~/cl_st3_arianne/cl_st3_ph1_arianne/corpus/00_sources/now/03_now_screened/llm_screening_v2_gpt-6-luna$ cd ~/cl_st3_arianne
ubuntu@ip-172-31-14-194:~/cl_st3_arianne$ nano .gitignore
ubuntu@ip-172-31-14-194:~/cl_st3_arianne$ git status | grep climate_now_screened.ndjson
	modified:   cl_st3_ph1_arianne/corpus/00_sources/now/03_now_screened/llm_screening_v2_gpt-6-luna/climate_now_screened.ndjson
ubuntu@ip-172-31-14-194:~/cl_st3_arianne$ git rm --cached -- cl_st3_ph1_arianne/corpus/00_sources/now/03_now_screened/llm_screening_v2_gpt-6-luna/climate_now_screened.ndjson
rm 'cl_st3_ph1_arianne/corpus/00_sources/now/03_now_screened/llm_screening_v2_gpt-6-luna/climate_now_screened.ndjson'
ubuntu@ip-172-31-14-194:~/cl_st3_arianne$ git status | grep climate_now_screened.ndjson
	deleted:    cl_st3_ph1_arianne/corpus/00_sources/now/03_now_screened/llm_screening_v2_gpt-6-luna/climate_now_screened.ndjson
ubuntu@ip-172-31-14-194:~/cl_st3_arianne$ 
```

Since the large file is now marked as `deleted`, it will be **deleted** in the local machine when the branch is merged to `main`. Uncompress the `.tar.xz` file to recover it the local machine.

```shell
tar -xJf climate_now_screened.tar.xz
```

---

Push the results

```shell
git add -A
git commit -m 'ec2_job_1'
git push
```

In case of issues, undo the commit but keep the changes

```shell
git reset --soft HEAD~1
```

## On the local machine

### 1. Merging `EC2_job_1`'s results to the main branch

```shell
git switch main
git pull
```

```shell
git merge origin/feature/ec2_job_1
```

```shell
git push
```

### 2. Safely delete the `feature/ec2_job_1` branch

Only if the branch exists on the local machine:

```shell
git branch -d feature/ec2_job_1
```

If the merge was successful:

```shell
git push origin --delete feature/ec2_job_1
```

## On the EC2 instance

### 1. Update and clean up

```shell
git switch main
git pull --prune
```

```shell
git branch -d feature/ec2_job_1
```

# Git Workflow Guide: Multi-EC2 Processing

This guide ensures you can develop continuously on your local machine while multiple EC2 instances process massive datasets in the background without any Git conflicts.

## Phase 1: Immediate Actions (While EC2 #1 is running on `main`)

Since your first EC2 instance is currently running on the `main` branch and expects to push there, you must "freeze" your local `main` branch to avoid blocking it.

1. **Move your current work to a new branch:**
   On your local machine, immediately create and switch to a new branch for your next source.
```shell script
git switch -c feature/the_jerusalem_post
```

2. **Develop and commit safely:**
   You can now create the new directory (`cl_st1_ph1_melina/the_jerusalem_post`), write your scripts, and commit your changes. 
3. **Push the new branch:**
   Push your work to the remote repository. Because it's on a separate branch, it is completely invisible to EC2 #1.
```shell script
git push -u origin feature/the_jerusalem_post
```

## Phase 2: When EC2 #1 Finishes

Once the first EC2 instance completes its job, commits the data, and successfully pushes to the remote `main` branch:

1. **Update your local `main`:**
```shell script
git switch main
git pull
```

*(Your local `main` now has all the data and logs generated by EC2 #1).*

2. **Return to your development branch:**
```shell script
git switch feature/the_jerusalem_post
```

   *(Optional)* If you want to bring the new data from `main` into your current branch:
```shell script
git merge main
```

---

## Phase 3: The New Standard Workflow (For EC2 #2 and beyond)

From now on, no EC2 instance should run directly on `main`. You will use the **Branch-per-Source** method. Follow these steps for `the_jerusalem_post` (and eventually `al_jazeera`, etc.).

### Step 1: Local Development
Whenever you start a new source, branch off `main`:
```shell script
git switch main
git pull
git switch -c feature/new_source_name
```

Note:

- `git switch -c feature/new_source_name` creates a new branch named feature/new_feature and switches you to that new branch immediately.

Check the branch where you are:

```shell script
git status
git branch
```

Write your code, commit, and push the branch to the remote repository:
```shell script
git add .
git commit -m "Add code for new_source_name"
git push -u origin feature/new_source_name
```


### Step 2: EC2 Execution
When you log into your new EC2 instance to process this source, tell it to use the dedicated branch:
```shell script
# Clone the repository
git clone <your-repo-url>
cd <your-repo>

# Switch to the specific feature branch
git switch feature/new_source_name

# Run your processing script (e.g., using run_python_ec2.sh)
nohup bash run_python_ec2.sh ...
```


When the script finishes, the EC2 instance should commit the generated files and push them back to **its specific branch**:
```shell script
git add data/ logs/
git commit -m "Add processed data for new_source_name"
# Push to the branch it is currently on
git push

# or more explicitly
git push origin HEAD
```

Notes:

- HEAD is a pointer that means "where I am right now."
- HEAD~1 means "exactly one commit before where I am right now."

### Step 3: Merge and Clean Up
Once the EC2 instance has pushed the processed data, merge it into your main project on your local machine:
```shell script
git switch main
git pull

# Merge the completed job
git merge origin/feature/new_source_name

# Push the merged data to main
git push
```

You can now safely delete the feature branch, as the data and code are safely in `main`:
```shell script
git branch -d feature/new_source_name
git push origin --delete feature/new_source_name
```

### Summary of the New Standard:
* **Local Machine:** Creates branches, writes code, merges completed data.
* **EC2 Instances:** Check out specific branches, run jobs, push data back to those branches.
* **Result:** You can run as many EC2 instances simultaneously as you want, and you can keep coding locally all day without ever seeing a Git conflict.

## List branches

**List local branches only:**
```shell script
git branch
```

*(The branch you are currently on will be highlighted with an asterisk `*`)*

**List remote branches only (branches that exist on GitHub/remote repository):**
```shell script
git branch -r
```

**List all branches (both local and remote):**
```shell script
git branch -a
```

**List branches with extra details (shows the last commit message on each branch):**
```shell script
git branch -v
```

## Remove a previously committed file that has become too big for GitHub to accept

**Stop tracking the file while keeping it on your machine**

Example:

```shell script
git rm --cached corpus/00_sources/ao3_works_metadata/ao3_works_metadata.ndjson
```

## Gracefully interrupting a programme

### Programme running through `run_python_ec2.sh via `tmux` with no IAM role attached to the EC2 instance

The absence of an IAM role will prevent the EC2 instance from automatically stopping allowing the user to see Python error messages on the still-running EC2 instance.

The best graceful stop is to send **SIGINT** — the same signal as pressing **Ctrl+C**. Your programme catches `KeyboardInterrupt`, closes Selenium, and writes a **partial manifest** before exiting with code `130`.

#### If running in the foreground

If you started it directly in your SSH terminal:

```shell script
bash run_python_ec2.sh \
    capture_ao3_lists.py \
    --no-test-mode \
    --request-delay 6 \
    --request-jitter 4 \
    --max-retries 4 \
    --retry-delay 20 \
    --timeout 45
```


press:

```plain text
Ctrl+C
```


That is the cleanest option.

Expected result:

- current operation is interrupted;
- Selenium browser is closed;
- partial manifest is written;
- `run_python_ec2.sh` then attempts EC2 shutdown because of its `EXIT` trap.

#### If running with `nohup` in the background

If you started it like this:

```shell script
nohup bash run_python_ec2.sh \
    capture_ao3_lists.py \
    --no-test-mode \
    --request-delay 6 \
    --request-jitter 4 \
    --max-retries 4 \
    --retry-delay 20 \
    --timeout 45 \
> process_output.log 2>&1 &
```


first find the process:

```shell script
ps -ef | grep -E 'run_python_ec2|capture_ao3_lists' | grep -v grep
```


You will likely see both a `bash run_python_ec2.sh ...` process and a `python -u capture_ao3_lists.py ...` process.

For graceful shutdown, send **SIGINT to the Python process**:

```shell script
kill -INT <python_pid>
```


Example:

```shell script
kill -INT 12345
```


Then watch the logs:

```shell script
tail -f process_output.log
```


and/or:

```shell script
tail -f corpus/01_ao3_list_pages/capture_ao3_lists.log
```


You should see something like:

```plain text
WARNING Run interrupted by user
INFO Wrote partial latest manifest: ...
INFO Wrote partial per-run manifest: ...
```
