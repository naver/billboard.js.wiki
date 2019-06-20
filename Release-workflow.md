Describe branches' role & workflows for releases by types.


## Branches

- **master:** latest tag
- **next:** next tag
- **dev:** primary branch
  > Will takeover previous master branch's role.<br>
  > In order to have control over the timing of releases, added `dev` branch.
  > - [Triggering a release](https://semantic-release.gitbook.io/semantic-release/#triggering-a-release)

## Workflow

All devs will be done on `dev`.
> `nightly` will merge changes from `dev` and build `nightly dist` every day.

- #### RC release: `dev` &rarr; `next` 

	`dev` will be merged into `next` branch.<br>	
	Every updates before the latest, should flows from `dev` to `next`.

	> Will publish @next by semantic-release

- #### Patch release: `dev` &rarr; `master` 
	
	`dev` will be merged into `master` branch.

- #### latest(stable) release: `next` &rarr; `master`

	`next` will be merged into `master` branch.
	> Will publish @latest by semantic-release
