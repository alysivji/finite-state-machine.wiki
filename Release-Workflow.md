This page contains information about how to cut a new release and upload to PyPI.

### Versioning Strategy

[Semantic Versioning](https://semver.org/)

### Instructions

1. Grab last version, `X.Y.Z`
1. Generate changelog: `python tools/generate_changelog.py -v X.Y.Z`
1. Cut a release on GitHub
1. Upload to PyPI with [flit](https://github.com/takluyver/flit)

### Flit Workflow

[Flit](https://github.com/takluyver/flit) simplifies the workflow of
packaging and releasing Python libraries.

```console
pip install flit
flit build --format sdist
flit publish --repository testpypi
```
