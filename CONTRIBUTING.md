# Contributing

Help is greatly appreciated, just please remember to clone the **develop**
branch and to run `tox` before creating pull requests.

<!-- ppt-begin: reporting -->
## Reporting bugs

Search the [existing issues](https://github.com/wolph/django-admin-generator/issues) first, then open
a [new issue](https://github.com/wolph/django-admin-generator/issues/new/choose) with the bug report
form. It asks for a reproduction, the real output and your versions, because
those are needed to find the cause.

Report a vulnerability privately instead, as described in
[SECURITY.md](https://github.com/wolph/django-admin-generator/blob/develop/SECURITY.md).
<!-- ppt-end: reporting -->

## Setting up

This project uses [uv](https://docs.astral.sh/uv/) and
[tox](https://tox.wiki/). Fork
[django-admin-generator](https://github.com/wolph/django-admin-generator) on
GitHub, then clone your fork and create the environment:

```bash
git clone git@github.com:<YOU>/django-admin-generator.git
cd django-admin-generator
uv sync --extra dev
```

## Running the tests

```bash
uv run pytest            # run the tests (100% coverage)
uv run ruff check .      # lint
uv run --extra tox tox   # full matrix: tests, lint, types, docs
```

tox skips a Python version that isn't available on your machine, and CI runs
all of them.

CI tests for `ruff` support and test coverage so it's always good to
check those before creating a pull request.

<!-- ppt-begin: formatting -->
## Automatic formatting

You don't have to spend time on formatting. On a pull request the autofix.ci
app applies the fixes Ruff can make and commits them to your branch, also when
you work from a fork. What Ruff can't fix still fails the lint check and needs
your attention.

Apply the same fixes locally with:

```console
uvx --with tox-uv tox -e ruff-fix
```
<!-- ppt-end: formatting -->

<!-- ppt-begin: ai-use -->
## AI use

You can use AI tools, as long as you have read and understood every change you
submit and answer review questions yourself. Say in one sentence which tool you
used, what it did and what you checked. Pull requests and issues that an agent
submits on its own aren't accepted.

The full text is in
[AI_POLICY.md](https://github.com/wolph/django-admin-generator/blob/develop/AI_POLICY.md).
<!-- ppt-end: ai-use -->

<!-- ppt-begin: pull-requests -->
## Pull requests

1. Create your branch from `develop` and open the pull request against
   `develop`.
2. Keep it to one change. For a new feature or a change in behaviour, open an
   issue first so the design can be discussed before you write the code.
3. Add tests, and update the documentation if the behaviour changes. A bug fix
   comes with a test that fails without the fix.
4. Run the tests locally and list the commands in the pull request.

If a question about your pull request stays open for 14 days, it closes
automatically. Leave a comment when you have time to continue, and it can be
reopened.
<!-- ppt-end: pull-requests -->
