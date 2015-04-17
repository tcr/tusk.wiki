Welcome to the tusk wiki~~

Tusk goal is to create an Ansible configuration to a) build or b) test a build plan.

Build plan: a set of source, tasks, dependencies, and roles to build a project. The only input to the source is what ref is being built.

* Create an Ansible plan that runs the full build.
* Create a Vagrant configuration to run the build from the host server.
* Process results.

Targets

* Build
* Merging in other branches
* Testing
* Deploy git
* Deploy a binary blob

Output

Build reference:

```
{
  "id": <what>,
  "plan": <hash of plan>,
  "ref": <sha of ref>,
  "dependencies": [{
    "id": "openwrt",
    "plan": <hash of plan>,
    "ref": <sha of ref>,
    "dependencies": [],
  }]
}
```

Job:

Take a build reference and create an output. Id'd by order.