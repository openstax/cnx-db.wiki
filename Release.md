## Instructions

Requirements:
 - Python 2.7
 - Python 3.x
 - Docker

Please do not do a partial release. This includes releasing: the Python package, the documentation and the Docker image at the same time. If you are not able to do all of this, please contact someone that can.

### The Python package

Firstly, follow the [Tagging and Release Workflow](https://github.com/Connexions/devops/wiki/Tagging-and-Release-Workflow) in the DevOps wiki. The end result of that process should be the release of [a Python package to pypi.python.org named cnx-db](.

### The Docker container

Release the Docker container image. This will provide a database container with the python code and dependencies within it. The end result of this process should be a container image available at [hub.docker.com/r/openstax/cnx-db](https://hub.docker.com/r/openstax/cnx-db).

```sh
docker build -t openstax/cnx-db:X.X.X -t openstax/cnx-db:latest .
docker push openstax/cnx-db:X.X.X
docker push openstax/cnx-db:latest
```

Where `X.X.X` is the version you tagged the repository at.

### The documentation

Render the documentation on readthedocs.org. This will provide documentation that is publicly viewable. The end result of this process should render the latest documentation to (cnx-db.readthedocs.io)[https://cnx-db.readthedocs.io/en/latest/].

At this time, the build trigger for this, which would normally automatically build the docs for us, appears to not function. Please do the following until we or they have been able to fix this.

1) Login to readthedocs.org
2) Surf to https://readthedocs.org/projects/cnx-db/builds/
3) Click the "Build Version:" button with the pulldown next to it focused on "latest"
4) Done