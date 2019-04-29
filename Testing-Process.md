As of Apr-12018, I (M. Mulich) use these instructions to test this project. They aren't the instructions to fully test the code, but they work quickly and effectively for developer testing purposes.

As of Apr-12019, I (M. Mulich) use these instructions to test this project. This can be used to test the project. However, it lacks the ability to test the virtualenv parts at this time. Otherwise, the tests works just as they would on a host system.

- Assumes Docker.app is installed

### Environment setup

1. Build the Docker container: ``make build`` or ``docker-compose build``
1. Run the container with the local code mounted (see ``docker-compose.yml``): ``docker-compose up -d db``
1. If you'd like to see the output run: ``docker-compose logs -f db``
1. Reassign permissions for ``rhaptos``: ``docker-compose exec db psql -h db -U postgres -c "ALTER USER rhaptos WITH SUPERUSER;"`` (unfortunately the tests require superuser to function correctly. I'll try to correct this in the future.)

### Run the tests

Run the tests within the container:
```sh
docker-compose exec db /bin/bash
```

Install some extra bits and set things up:
```sh
apt-get install python-virtualenv -y
rm -rf .state
# Use these lines to setup the testing environment
# We don't testing the virtualenv support within the container
export AS_VENV_IMPORTABLE=0
# Setup the environment to python2, because that's what is in production
make pyenv PYTHON_VERSION=2
make lint PYTHON_VERSION=2
source .state/env/bin/activate
```

Repeatably run the tests using:
```sh
# Then use the follow line repeatedly to run the tests
python -m pytest -vv tests --pdb
```
