```
starting build "28163545-cc26-44da-b200-260ab3ce38f5"

FETCHSOURCE
Fetching storage object: gs://664093467089.cloudbuild-source.googleusercontent.com/95b03832e9204f635324f5affc92535f1459515c-8c5984b8-a1a5-4c7e-bb1b-f564f3ed78a8.tar.gz#1580261990980332
Copying gs://664093467089.cloudbuild-source.googleusercontent.com/95b03832e9204f635324f5affc92535f1459515c-8c5984b8-a1a5-4c7e-bb1b-f564f3ed78a8.tar.gz#1580261990980332...
/ [0 files][    0.0 B/  6.7 KiB]                                                
/ [1 files][  6.7 KiB/  6.7 KiB]                                                

Operation completed over 1 objects/6.7 KiB.                                      
BUILD
Already have image (with digest): gcr.io/cloud-builders/gcloud
WARNING: The public SSH key file for gcloud does not exist.
WARNING: The private SSH key file for gcloud does not exist.
WARNING: You do not have an SSH key for gcloud.
WARNING: SSH keygen will be executed to generate a key.
This tool needs to create the directory [/builder/home/.ssh] before 
being able to generate SSH keys.

Do you want to continue (Y/n)?  
Generating public/private rsa key pair.
Your identification has been saved in /builder/home/.ssh/google_compute_engine.
Your public key has been saved in /builder/home/.ssh/google_compute_engine.pub.
The key fingerprint is:
SHA256:kB1EQgkyJs9BCvdzFE+d3SLHQn3dPRGfIUPsAEjljVE root@39ee1ff07d7b
The key's randomart image is:
+---[RSA 2048]----+
|o.B .o**B*+Eo= ==|
|.B = ..B..O.*.=.B|
|. o o + oo =oo .o|
|     o .     .   |
|        S        |
|                 |
|                 |
|                 |
|                 |
+----[SHA256]-----+
Updating project ssh metadata...
.......................................................................................Updated [https://www.googleapis.com/compute/v1/projects/axpress].
.done.
Waiting for SSH key to propagate.
Warning: Permanently added 'compute.8679172285012999965' (ECDSA) to the list of known hosts.

Pseudo-terminal will not be allocated because stdin is not a terminal.

+ docker-credential-gcr configure-docker
+ docker pull gcr.io/axpress/github.com/gabrielpsilva/intersectbot
/root/.docker/config.json configured to use this credential helper for GCR registries
Using default tag: latest
latest: Pulling from axpress/github.com/gabrielpsilva/intersectbot
89d9c30c1d48: Already exists
efe9d54b348a: Pulling fs layer
1a73b2935b69: Pulling fs layer
efe9d54b348a: Verifying Checksum
efe9d54b348a: Download complete
efe9d54b348a: Pull complete
1a73b2935b69: Verifying Checksum
1a73b2935b69: Download complete
1a73b2935b69: Pull complete
Digest: sha256:a88d9bef6c7720b7fc840560da39ff6793ba500978bc152d7ffdf10fe10956d2
Status: Downloaded newer image for gcr.io/axpress/github.com/gabrielpsilva/intersectbot:latest
gcr.io/axpress/github.com/gabrielpsilva/intersectbot:latest
+ docker service update --image gcr.io/axpress/github.com/gabrielpsilva/intersectbot le-bot
le-bot
image gcr.io/axpress/github.com/gabrielpsilva/intersectbot:latest could not be accessed on a registry to record
its digest. Each node will access gcr.io/axpress/github.com/gabrielpsilva/intersectbot:latest independently,
possibly leading to different nodes running different
versions of the image.

overall progress: 0 out of 3 tasks
1/3:  
2/3:  
3/3:  
overall progress: 3 out of 3 tasks
verify: Waiting 5 seconds to verify that tasks are stable...
verify: Waiting 5 seconds to verify that tasks are stable...
verify: Waiting 5 seconds to verify that tasks are stable...
verify: Waiting 5 seconds to verify that tasks are stable...
verify: Waiting 5 seconds to verify that tasks are stable...
verify: Waiting 4 seconds to verify that tasks are stable...
verify: Waiting 4 seconds to verify that tasks are stable...
verify: Waiting 4 seconds to verify that tasks are stable...
verify: Waiting 4 seconds to verify that tasks are stable...
verify: Waiting 4 seconds to verify that tasks are stable...
verify: Waiting 3 seconds to verify that tasks are stable...
verify: Waiting 3 seconds to verify that tasks are stable...
verify: Waiting 3 seconds to verify that tasks are stable...
verify: Waiting 3 seconds to verify that tasks are stable...
verify: Waiting 3 seconds to verify that tasks are stable...
verify: Waiting 2 seconds to verify that tasks are stable...
verify: Waiting 2 seconds to verify that tasks are stable...
verify: Waiting 2 seconds to verify that tasks are stable...
verify: Waiting 2 seconds to verify that tasks are stable...
verify: Waiting 2 seconds to verify that tasks are stable...
verify: Waiting 1 seconds to verify that tasks are stable...
verify: Waiting 1 seconds to verify that tasks are stable...
verify: Waiting 1 seconds to verify that tasks are stable...
verify: Waiting 1 seconds to verify that tasks are stable...
verify: Waiting 1 seconds to verify that tasks are stable...
verify: Service converged
+ docker service ps le-bot
ID                  NAME                IMAGE                                                         NODE                DESIRED STATE       CURRENT STATE                ERROR                              PORTS
ultn1y26i39r        le-bot.1            gcr.io/axpress/github.com/gabrielpsilva/intersectbot:latest   node1               Running             Running about an hour ago                                       
z25db232pa1w         \_ le-bot.1        gcr.io/axpress/github.com/gabrielpsilva/intersectbot:latest   node1               Shutdown            Shutdown about an hour ago                                      
xfss4e698677         \_ le-bot.1        gcr.io/axpress/github.com/gabrielpsilva/intersectbot:latest   node1               Shutdown            Failed about an hour ago     "starting container failed: fa…"   
mqeheq3thtkz        le-bot.2            gcr.io/axpress/github.com/gabrielpsilva/intersectbot:latest   node2               Running             Running about an hour ago                                       
6j71zm25ae47         \_ le-bot.2        gcr.io/axpress/github.com/gabrielpsilva/intersectbot:latest   node2               Shutdown            Shutdown about an hour ago                                      
hsmsvfpkyzzq        le-bot.3            gcr.io/axpress/github.com/gabrielpsilva/intersectbot:latest   master1-2           Running             Running about an hour ago                                       
b2x8get6rzdg         \_ le-bot.3        gcr.io/axpress/github.com/gabrielpsilva/intersectbot:latest   master1-2           Shutdown            Shutdown about an hour ago                                      
PUSH
DONE


```