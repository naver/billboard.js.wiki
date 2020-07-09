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

- #### latest(stable) release: `master` &rarr; `latest`
  - If all issue resolved or no issue found from the `next` release, will proceed the `latest` release.
    > The period between 'next' to 'latest', not precisely defined, but roughly in a period of 1w ~ 3weeks.
  - `master` will be merged into `latest` branch.
    > Will publish @latest by semantic-release

## Schedule

### Regular release
The tentative release schedule is on every 3 months.
> Note: The period is not an exact & definitive.

| Nov/2019 | Mar/2020 | Jul/2020 | Sep/2020 | Dec/2020 |
| --- | --- | --- | --- | --- |
| 1.11.0 | 1.12.0 | `2.0` | 2.1 | 2.2 |

### Patch
Whenever and according the importance, the patch will be released when is necessary.

