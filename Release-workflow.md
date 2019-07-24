Describe branches' role & workflows for releases by types.


## Branches

- **latest:** latest tag
- **next:** next tag
- **master:** primary branch
  > In order to have control over the timing of releases,<br>
  > "release" will be triggered from the `latest` or `next` branches only.
  > - [Triggering a release](https://semantic-release.gitbook.io/semantic-release/#triggering-a-release)

## Workflow

All devs will be done on `master`.
> `nightly` will merge changes from `master` and build `nightly dist` at the day when found changes on master.

- #### RC release: `master` &rarr; `next` 

	`master` will be merged into `next` branch.<br>	
	Every updates before the latest, should flows from `master` to `next`.

	> Will publish @next by semantic-release

- #### Patch release: `master` &rarr; `latest` 
	
	`master` will be merged into `latest` branch.

- #### latest(stable) release: `next` &rarr; `latest`

	`next` will be merged into `latest` branch.
	> Will publish @latest by semantic-release
