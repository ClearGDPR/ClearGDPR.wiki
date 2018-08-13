## General
**Main Actors of the ClearGDPR**

Only 3 main actors:
- Subject = any user/person sharing private data
- Manager = manage the CG Controller directly
- Processor = Third party having access to the data shared by the CG controller

**Why Quorum/Blockchain?**

Blockchain allows to have an immutable audit log of all the actions done (give consent, erase data, ask update, approve update etc.) required by the GDPR law.

**What is a smart contract?**

A smart contract is between a controller/processor and a subject. A contract (in the context of ClearGDPR) contains a list of subjects, each subject has a state (consent, unconsent, erased). Right now all the subject shares the same restrictions (direct marketing, email communication, etc.)

**Why the controller and each processor have a copy of the quorum node?**

The controller and the processors belong to the same quorum network. Each of them can be a block maker, a voter or/and a leader (only one by cluster). All the nodes contain the same exact copy of the quorum data and the idea behind is to ensure that no one is "cheating" by having a "custom" copy. Remember, we need to have an immutable audit log.

**What is the full process of making a new block to the cluster?**

There is 4 main steps:
1. Elect a node leader
2. The node leader will choose a node to make the block (in our case all nodes are block maker)
3. The nodes will vote if the block is valid
4. Each quorum node will add the new block

**What happens to the data backed up when a subject ask for erasure?**

The data should be erase in the main database but also in the backup.

**Can we keep forever personal data from a subject?**

No, there is a maximum period (duration to verify) and the data should be removed after the expiration date.

**Once a subject ask for erasure, can he give consent again?**
No, he will have to sign up again.

**What are the integration currently possible with ClearGDPR?**
- front-end
    + Element SDK
    + JS SDK
- back-end
    + CG API

**What are the articles of the GDPR law that ClearGDPR is implementing?**
There articles implemented:
- Article 25: Data protection by default and by default.
- Article 15: Right of access by the data subject.
- Article 16: Right to rectification.
- Article 17: Right to erasure ("right to be forgotten").
- Article 18: Right to restrict of processing.
    + Data subjects have the right to restrict the processing of their personal data. The data may only be held by the controller and may only be used for limited purposes.
- Article 20: Right to data portability.
    + Data subjects have the right to receive their own data in a commonly used and "machine-readable" format, and the right to transfer their personal data between controllers where feasible.
- Article 21: Right to object.
    + Data subjects have the right to restrict the processing of personal data.

## Element SDK
Coming soon...

## JS API
Coming soon...

## CG API
Coming soon...

## Troubleshooting
**ERROR: Bad response from Docker engine**

If when trying to execute `docker/run` you get `ERROR: Bad response from Docker engine`
Try resetting to factory defaults in the Docker menu (settings).

**ERROR: No such file or directory**

Don't try to run the command `docker-compose up`, instead always run: `docker/run` from the project root directory.

**Docker-compose not working properly**

If your Docker-compose is not finding a running service or not executing a command properly, then try prepending the following into your Docker-compose command:
```
COMPOSE_PROJECT_NAME=cleargdpr
```
Example Docker-compose command with the above prepended:
```
COMPOSE_PROJECT_NAME=cleargdpr docker-compose ps
```
This specifies the current target project for Docker-compose.
If the error persists, try changing the version of your Docker-compose. 

**Problems with dependencies**

If one or more dependencies are not found, try running `yarn install` in the root directory. 
If the issue persists, start the servers with `docker/run`, open another terminal tab/window and try running ```docker exec $CONTAINER_NAME yarn install```
inside the container that is showing the issue.

**ERROR: gyp ERR!**

Try running `yarn install` in the root directory. This is a dependecy issue.

**ERROR: Couldn't find env file**

Copy the .env.example files into .env files in the following drectories: /api, /og, /quorum/node_1, /quorum/node_2. 
Note that there are 3 .env.example files in /og, copy all of them with the same name, removing the .example in the end.

**ERROR: An HTTP request took too long to complete**

Simply try tunning `docker-run` again. This error means building the system took too long.

### If nothing works
Feel free to open an issue and reach out to us, we will try our best to help you :)