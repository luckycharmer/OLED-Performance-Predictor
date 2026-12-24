# Contributing

Issues and pull requests are welcome. Describe the problem or proposed change,
and keep pull requests focused. Follow the [quick start](README.md#quick-start)
to set up the application.

Add or update tests for behavioral changes. When a `tests/` directory exists,
install pytest with `python -m pip install pytest` and run
`python -m pytest tests/` from the repository root. If there are no tests yet,
describe how you verified your change in the pull request.

Do not commit secrets or unrelated changes to datasets or model files. The
app's training action overwrites saved models, so avoid running it in a working
tree containing model files you want to preserve.
