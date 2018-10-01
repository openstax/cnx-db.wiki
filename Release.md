
Much of this information is now deprecated. See the automation of these steps in [Build the Docker image and Python distribution](https://github.com/Connexions/cnx-db/pull/160)

## Instructions

Requirements:
 - Python 2.7
 - Python 3.x
 - Docker


Note that various parts of the OpenStax development and deployment systems depend on all three components: the Python packages (both 2.7 and 3.X), the documentation and the Docker image. Do not do a partial release. If these instructions are not sufficient, any of the senior devs should be able to help.

### The Python package

Firstly, follow the [Tagging and Release Workflow](https://github.com/Connexions/devops/wiki/Tagging-and-Release-Workflow) in the DevOps wiki. The end result of that process should be the release of [a Python package to pypi.org named cnx-db](https://pypi.org/project/cnx-db/).

One difference will be the distribution creation. Run `python setup.py bdist_wheel --universal`. The `--universal` option makes the distribution both py2 and py3 compatible. We don't have source that is version specific, so the resulting distribution will work as expected in either version.

### The Docker container

Release the Docker container image. This will provide a database container with the python code and dependencies within it. The end result of this process should be a container image available at [hub.docker.com/r/openstax/cnx-db](https://hub.docker.com/r/openstax/cnx-db).

The base postgres container occasionally becomes outdated, so we roll our own before doing a release. (One or more of the apt repo packages can get upgraded during our build, which causes the container to not run properly. To prevent this we simply roll our own version of the postgres container, which is most of the time going to be the same.)

Release openstax/postgres container:
```sh
git clone git@github.com:docker-library/postgres.git
cd 9.4
docker build -t openstax/postgres:9.4 -t openstax/postgres:latest .
docker push openstax/postgres:9.4
docker push openstax/postgres:latest
```

Release openstax/cnx-db container:
```sh
export VER=$(python setup.py --version)
docker build -t openstax/cnx-db:${VER} -t openstax/cnx-db:latest .
docker push openstax/cnx-db:${VER}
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