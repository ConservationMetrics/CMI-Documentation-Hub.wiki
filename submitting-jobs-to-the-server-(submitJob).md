This page describes how to submit jobs to the server, monitor them, etc. 

Currently the system has a couple of limitations. They are not fundamental limitations, and they can be lifted with further effort:
* No push notifications. Jobs status can be queried, but you will not be notified when jobs complete.
* No outputs returned. The current system assumes that the outputs of the jobs are written to disk, and are not returned to the matlab workspace. 

At a high level, the system works as follows.

##Client side (submitting jobs)##

###submitJob###
Users submit jobs via the `submitJob` function. `submitJob` is given the function name to be executed as a string, and the input arguments to that function as a cell array, and the optionally the job priority and the location of the queue.

By default, the priority is 0. Lower numbers indicate higher priority, as is the convention. By default, the queue location is in `\\NAS1\Public\jobs` (from a Windows machine on the local network). It contains subdirectories that reflect the job state: `queue`, `processing`, `finished`, and `error`. It also contains a `logs` subdirectory that keeps text logs of the progress of the jobs. 

By way of example, suppose that you would normally be launching the following job:

    convertAudioDirs(4, '/mnt/NAS3_2Mar15/Sounds/SanVincente_MAMU_2015_R01_WAV_BACKUP', '/mnt/NAS3_2Mar15/Sounds/SanVincente_MAMU_2015_R01_FLAC_BACKUP', 'wav', 'flac', false)

Through `submitJob`, you would submit this job as follows:

     job_id{1} = submitJob('convertAudioDirs', {4, '/mnt/NAS3_2Mar15/Sounds/SanVincente_MAMU_2015_R01_WAV', '/mnt/NAS3_2Mar15/Sounds/SanVincente_MAMU_2015_R01_FLAC', 'wav', 'flac', false}, 0, '\\NAS1\Public\jobs')

Note:
* Paths to data are specified as Linux paths. This won't always be necessary because functions will be increasingly intelligent about interpreting paths, but it's a good idea at this point to do.
* The last two inputs of `0` and `\\NAS1\Public\jobs` are the defaults and can be omitted.
* The output of `submitJob` is a string containing the job id, which is identical to the job filename. I am putting this into a cell array, because often you'll may be launching multiple jobs, and want to keep track of all of their ids in a single data structure (`job_id{1}`, `job_id{2}`, etc.). 

`submitJob` creates a job file with a unique id (e.g., `11589_736153985413_0.mat`). This id has three parts separated by underscores: 1) a string of numbers, 2) an numerical encoding of the current time obtained via `datenum(now)`, and 3) the priority.

###jobStatus###

The status of a job can be queried with `jobStatus`. For example, `jobStatus(job_id{1})` or `jobStatus('11589_736153985413_0.mat')`. An optional second argument would be the queue location. The returned status is one of the following:
* **In queue** -- if the job has not yet been picked up by a worker. 
* **Processing** -- if the job is being worked on. You are also told how long the processing has been going on.
* **Finished** -- if the job is finished. You are also told how long the job took to process.
* **Error** -- if the system experienced an error. You are also given a stack trace of the error.

The status and output of jobs can also be checked by looking at the output text logs in the `logs/` subdirectory (of `\\NAS1\Public\jobs` by default). The following logs will be available: 
* **manager.log** -- shows the exact commands used by the job manager to launch the jobs.
* Also the command-window output of the job will be kept in a `.log` file reflecting the job id, for example `11589_736153985413_0.log`. Any information about the job that you would normally find in the command window, will be found in that file.

##Server side##

This section provides details about how jobs are handled on the server side. Normally, users will have no direct usage of these functions.

###jobManager###
A background process on the server runs the `jobManager` function. This looks for new jobs in the queue, and it sorts them first by priority, and then by submission date. If there are free workers, it assigns the job to a worker. The number of workers to use can be set when `jobManager` is launched. By default it is set to `1`.

`jobManager` can be launched by executing `scripts/start_job_manager.sh` on the server. Normally, it should be running and should launched automatically when the server is rebooted.

###doJob###
When `jobManager` assigns a job to a worker, it does so through the `doJob` function. 

`doJob` operates as follows.
* It adds the start time and process id (pid) to the job file, and moves it from `queue/` to `processing/`
* It executes the specified matlab function with the specified input arguments
* If the job completes with no error, it adds the total elapsed time to the job file, and moves it from `processing/` to `finished/`
* If the job experiences an error, it saves the stack trace in the job file, and moves it from `processing/` to `error/`
