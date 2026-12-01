# Publishing a New Version

This repository uses [UV](https://docs.astral.sh/uv/guides/publish/) for building the package and [PyPI Trusted Publishing](https://docs.pypi.org/trusted-publishers/) for publishing it to PyPI. The GitHub Actions workflows defined in [`.github/workflows/main.yaml`](.github/workflows/main.yaml) and [`.github/workflows/release.yaml`](.github/workflows/release.yaml) automate the following steps:

1. **Linting and Type Checking:**
   The workflow runs linting, formatting, type-checking, and unit tests on every commit and pull request.

2. **Building and Publishing:**
   When a GitHub release is published with a new `vX.Y.Z` tag, the workflow:
   - Checks out the source code.
   - Sets up Python and installs UV.
   - Builds the package using `uv build`.
   - Waits for a reviewer to approve the release in the `pypi` environment.
   - Publishes the package to PyPI using Trusted Publishing.

## Steps to Publish a New Version

1. **Update the Version in `pyproject.toml`:**
   In the `[project]` section of `pyproject.toml`, update the `version` field:

   ```toml
   [project]
   name = "weaviate-agents"
   version = "X.Y.Z"  # Update this to your new version
   # ... other metadata ...
   ```

2. **Merge the Change:**
   Open a pull request with the updated `pyproject.toml` and merge it into `main`.

3. **Publish a GitHub Release:**
   On the repository's [Releases](https://github.com/weaviate/weaviate-agents-python-client/releases) page, draft a new release:

   - Create a new tag of the form `vX.Y.Z`, matching the version in `pyproject.toml`.
   - Keep `main` as the target.
   - Generate the release notes and publish the release.

   Publishing the release creates the tag, which starts the workflows.

4. **Automatic Build and Publish:**
   Once the release is published, GitHub Actions will run the tests and then trigger the `publish` job:

   - **Build:** The tests workflow runs `uv build` to create the package distributions.
   - **Approve:** The `publish` job waits in the `pypi` environment until a reviewer, other than the person who published the release, approves it.
   - **Publish:** The job then publishes those distributions to PyPI using Trusted Publishing.

5. **Verify the Release:**
   - Check the workflow run in GitHub Actions for any errors.
   - Confirm that the new version is available on [PyPI](https://pypi.org/).

## Additional Notes

- **Version Management:** The version published to PyPI is read from the `pyproject.toml` file. It is your responsibility to update it for each release. If it does not match the tag, the `publish` job fails. Re-running it will not help: delete the GitHub release and its tag, fix the version, and publish the release again.
- **Secrets:** No PyPI token is needed. PyPI accepts the upload because it comes from `release.yaml` running in the `pypi` environment.
- **Workflow Dependencies:** The publishing step depends on successful completion of linting, type-checking, and unit tests. A `vX.Y.Z` tag must also point at a commit on `main`.

Happy releasing!
