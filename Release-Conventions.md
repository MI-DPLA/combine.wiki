## Release Conventions

### Creating tagged release

1. Work in `dev`, merge to `master`
2. Create tag with version number, e.g. `git tag -a v#.# -m "v#.#"`
3. Push tag to GitHub, `git push v#.#`
4. Navigate to [Releases](https://github.com/WSULib/combine/releases) and "Draft a new release" from this newly created tag
5. Include tag as build for Read the Docs: [https://readthedocs.org/dashboard/combine/versions/](https://readthedocs.org/dashboard/combine/versions/)

Encouraged to include notes to explain the version, and how it differentiates from previous versions, or if includes breaking changes.


### Combine-Playbook

This repository represents the primary Combine Django app, but this still relies on a handful of interconnected applications and a configured server to operate.  As such, the convention has been setup to release versions of the provisioning repository, [Combine-playbook](https://github.com/WSULib/combine-playbook), that correspond to releases here.

This is done by creating tags an releases on the [Combine-playbook repo](https://github.com/WSULib/combine-playbook), making sure that `combine_git_branch` in `groups_vars/all.yml` is pointing to the appropriate tagged released from this repository.